# DJLab

A C++11 simulator of a DJ's track library, a two-deck mixer and the cache between them. It's an SPL
assignment from BGU. The point of the exercise was memory: who owns each track, when it gets copied,
and making sure nothing leaks or dangles when the cache throws something out.

To be clear, there's no audio. It doesn't decode MP3 or WAV, play anything or detect beats. The tracks
are metadata, the waveforms are random numbers, and the "quality" scores are just formulas.

On top of the assignment I added **Set Journey**: give it a playlist, and it suggests an order with
smaller tempo jumps between songs, replays both orders through the real cache, and writes an HTML
report comparing them.

## Build and run

Linux or macOS with g++ and make. On Windows, use WSL (Ubuntu) rather than PowerShell.

```bash
make            # builds bin/dj_manager
make test       # 21 test scenarios
make demo       # writes report.html from examples/night_drive.txt
```

Open `report.html` in a browser. If you don't want to compile anything, `demo-preview/set-journey.html`
is a report I generated earlier.

Other commands:

```bash
./bin/dj_manager journey <config> <playlist> <out.html>   # Set Journey for one playlist
./bin/dj_manager demo                                     # run every playlist in bin/dj_config.txt
./bin/dj_manager interactive                              # pick a playlist from a menu
make sanitize                                             # build and test with ASan + UBSan
```

Exit codes: 2 for a wrong command line, 1 for a bad config or a runtime error.

## Set Journey

The example playlist has 8 requests and a cache with room for 2 tracks:

| | Original order | Suggested order |
|---|---:|---:|
| Total BPM jumps between songs | 98 | 22 |
| Cache hits | 0 | 3 |
| Cache misses | 8 | 5 |
| Evictions | 6 | 3 |

The suggestion is greedy. It keeps the first song, and then keeps picking the remaining song whose
BPM is closest to the current one (ties keep the original order). If the result has bigger total
jumps than the original, it gives back the original. It's O(n²) and it's not optimal. It also doesn't
know anything about key, mood or artist, so a lower number doesn't always mean a better set.

The cache numbers in the report aren't estimated. Both orders are actually replayed through
`DJControllerService`, each starting with an empty cache.

## Who owns what

This table is basically the assignment:

| Class | Owns | Hands out without giving ownership |
|---|---|---|
| `DJLibraryService` | all library tracks, the current playlist | `findTrack()` |
| `Playlist` | its linked-list nodes and their tracks | `getTracks()`, `find_track()` |
| `LRUCache` | slots holding `PointerWrapper<AudioTrack>` | `get()`, valid until the track is evicted |
| `MixingEngineService` | its own clone of the track on each deck | borrows the input only while loading |
| `PointerWrapper` | exactly one object | `get()` borrows, `release()` gives it away |

`AudioTrack` follows the Rule of Five for its waveform buffer. Copying a playlist clones every
track, and moving one just moves the nodes. `PointerWrapper` is the assignment's hand-written
`unique_ptr` and can only be moved. In real code you'd use `std::unique_ptr`.

The cache and the playlist use simple linear scans (O(capacity) lookup, O(n) append). That's fine
for these sizes, and it keeps the original structure easy to follow.

## Config file

See `examples/night_drive.txt` for the format. A few rules:

- Library IDs start at 1 and have no gaps, but the lines can be in any order.
- Titles have to be unique, because the cache uses the title as its key.
- A playlist can repeat a track.
- If any line is invalid, the whole file is rejected and the previous config stays.
- No commas inside fields and no quoted CSV.

## What I fixed

The version I submitted had a few real bugs, and fixing them is most of the work in this repo:

- A cache hit fell through and cloned the track anyway, so it was reported as a miss. On the sample
  config, the old build reported 0 hits and 10 misses. It reports 7 hits and 3 misses now.
- Playlists were built in reverse order, and a failed deep copy leaked the nodes it had already copied.
- Shrinking the cache dropped entries by their position in the vector, not by how recently they were used.
- Mixer BPM sync moved halfway toward the other deck instead of all the way.
- The library service could be copied by accident, which meant two owners for the same raw pointers.
- Bad config values were silently skipped, which shifted every track index after them.

Each of these has a test in `tests/tests.cpp`. `make sanitize` runs the same tests with
AddressSanitizer and UBSan and comes up clean. I couldn't get a full LeakSanitizer run on my test
machine (it couldn't read `/proc` there), so I can't say for sure there are no leaks.

## Limits

- Single-threaded. There's no locking around the cache.
- Nothing is saved between runs.
- No native Windows build, use WSL.
- Some parts of the code were improved with help from AI tools.
