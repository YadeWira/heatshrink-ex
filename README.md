# heatshrink-ex

**A maintained line of heatshrink**: the LZSS compression library for embedded and real-time
systems, with a portable build, a command-line tool and the upstream bitstream kept intact.

| Component | Status |
|---|---|
| CI | [![CI][ciBadge]][ciLink] |
| Latest release | [![Release][relBadge]][relLink] |

```sh
heatshrink -e data.bin data.hs         # compress (raw stream, -w 11 -l 4 by default)
heatshrink -d -w 11 -l 4 data.hs out   # decompress
```

heatshrink compresses byte streams with LZSS using tens to hundreds of bytes of state, so it runs
on devices that cannot afford a general-purpose codec. The bit stream is identical to upstream
heatshrink 0.4.1 for `-w 4..14`; `-w 15` works here and is fixed from the upstream bug.

## What this line adds

- **Encoder 1.7x-4.7x faster, same bytes.** The search index chains by two bytes
  (`HEATSHRINK_HASH_BITS=9`, the default): on the 9.8 MB mixed corpus, encoding goes from 17.6 to
  30.2 MB/s at `w11l4`, and from 2.1 to 9.9 MB/s at `w15l6`. The output is byte-identical in 240
  data/parameter combinations; `HEATSHRINK_HASH_BITS=0` restores the old path.
- **`-w 15` works.** Upstream stored index positions in `int16_t`, so a 15-bit window produced only
  literals and could hang (upstream #55, #86); positions are now `uint16_t` with an explicit
  sentinel in both search paths.
- **The encoder accepts empty input** (upstream read out of bounds and underflowed, upstream #57),
  and `heatshrink_decoder_poll()` no longer reports `MORE` forever when the output buffer is
  exactly full (upstream #74). A zero-sized output buffer is a misuse error, not an infinite loop.
- **Framed streams.** `-f` writes an 8-byte header carrying `w` and `l`; `-c` adds the uncompressed
  size and a CRC32 that the decoder verifies, removing the partial output on a mismatch.
- **Portable build and CLI.** CMake for Linux, Windows (MSVC and MinGW-w64, Windows 7 SP1+) and
  macOS arm64. The CLI uses no POSIX-only headers (`getopt.h`, `err.h`, `unistd.h`), no variable
  length arrays and no flexible array members, and switches stdin/stdout to binary mode on Windows.
- **C and C++.** The library is C99 and builds with MSVC; headers carry `extern "C"` guards.

## Compatibility

The bit stream is unchanged: for `-w 4..14`, streams written by upstream heatshrink 0.4.1 decode
here and streams written here decode with upstream. The `-w 15` output is unique to this line,
because upstream's 15-bit window was broken. **Every stream heatshrink-ex has written, and every
heatshrink 0.4.1 stream, still decodes** with the settings it was written with. The frame header
(`-f`, `-c`) is an addition read only when present, so raw streams stay interchangeable.

With `-c` the decoder checks the declared size and the CRC32, and deletes a partial output if
either is wrong. Raw and `-f` streams carry no checksum, so damaged input can decode to damaged
output. There is no repair and no authentication. See [Compatibility and format][wCompat].

## Install

heatshrink-ex builds and runs on Linux (x86, x86_64, AArch64), Windows x86/x64 (Windows 7 SP1 or
newer) and macOS arm64. Each release attaches a source tarball, a vendor tarball with the six
library files, Windows x86/x64 zips, and `SHA256SUMS`.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build
cmake --install build --prefix /usr/local
```

Release archives, the Windows builds and the CMake package are described in [Installing][wInstall].

## Using heatshrink

The tool ships today with the upstream flags; a unified `a`/`x`/`t` command set with atomic writes
is planned for the next CLI release.

| Command | What it does |
|---|---|
| `heatshrink [-e] IN [OUT]` | Encode; stdout when `OUT` is omitted or `-` |
| `heatshrink -d [-w W] [-l L] IN [OUT]` | Decode; a framed stream carries its own settings |
| `-f` | Encode: write the 8-byte frame header; decode: require it |
| `-c` | Encode: frame plus size and CRC32 (implies `-f`; needs a regular input file) |
| `-r` | Decode: treat the input as a raw stream |
| `-w W`, `-l L` | Window and lookahead bits (default 11 and 4) |
| `-i N` | Decoder input buffer size (default 256 bytes) |
| `-v`, `-h`, `-V` | Report, help, version |

Options and exit codes are documented in [Using heatshrink][wUsing].

## Benchmarks

Silesia corpus as `silesia.tar` (211,957,760 bytes), single-threaded, through the CLI:

| Settings | Compressed | Ratio | Compress | Decompress |
|---|---:|---:|---:|---:|
| `-w 8 -l 4` | 119,038,128 | 56.16% | 8.9 MB/s | 16.9 MB/s |
| `-w 11 -l 4` (default) | 101,453,506 | 47.86% | 8.1 MB/s | 19.4 MB/s |
| `-w 14 -l 6` | 86,115,732 | 40.63% | 4.5 MB/s | 22.1 MB/s |

heatshrink-ex 0.7.2, Intel Xeon E5-2697A v4 @ 2.60 GHz, Linux x86_64, GCC 14.2.0, measured
2026-12-02; times include file I/O. The per-file table and the measurement method are in
[Benchmarks][wBench].

## Library

The library is the point: the encoder and the decoder are independent state machines that consume
and produce data in buffers of any size.

```c
#include "heatshrink_encoder.h"

heatshrink_encoder *hse = heatshrink_encoder_alloc(11, 4);   /* window, lookahead */
size_t consumed = 0;
heatshrink_encoder_sink(hse, in_buf, in_len, &consumed);
heatshrink_encoder_finish(hse);
size_t produced = 0;
heatshrink_encoder_poll(hse, out_buf, out_cap, &produced);
heatshrink_encoder_free(hse);
```

For static allocation, declare a `heatshrink_encoder` and call `heatshrink_encoder_reset()`
instead of `alloc`. The decoder needs the same `window_sz2` and `lookahead_sz2`, or a framed
stream (`-f`) that carries them. Memory use is documented in [Library API][wAPI].

## Safety and robustness

- Three CTest suites (dynamic, static and an end-to-end CLI round trip) run on a 12-job CI matrix
  that includes `-O0` debug builds and AddressSanitizer + UndefinedBehaviorSanitizer.
- The decoder validates its input; `-c` also checks the declared size and CRC32 and deletes the
  partial output on a mismatch. Raw and `-f` streams have no checksum.
- The CLI refuses an output that resolves to the input, through the same path, a symlink or a hard
  link, and leaves the input intact.
- It does not repair or authenticate streams, and it does not write atomically yet: an interrupted
  run can leave a truncated output under the final name.
- Report bugs with the [FAQ][wFAQ] page (what to include is listed there).

## Building

CMake 3.15 or newer, a C99 compiler, and nothing else: the library depends only on the C standard
library.

```sh
cmake -S . -B build
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

The plain `Makefile` is a convenience for POSIX hosts. Build options, cross compilation, the
CMake package and the test matrix are in [Building][wBuilding].

## License

ISC, like upstream; see [LICENSE](LICENSE).

[ciBadge]: https://github.com/YadeWira/heatshrink-ex/actions/workflows/ci.yml/badge.svg "Continuous Integration"
[ciLink]: https://github.com/YadeWira/heatshrink-ex/actions/workflows/ci.yml
[relBadge]: https://img.shields.io/github/v/release/YadeWira/heatshrink-ex "Latest release"
[relLink]: https://github.com/YadeWira/heatshrink-ex/releases/latest
[wInstall]: https://github.com/YadeWira/heatshrink-ex/wiki/Installing
[wUsing]: https://github.com/YadeWira/heatshrink-ex/wiki/Using-heatshrink
[wCompat]: https://github.com/YadeWira/heatshrink-ex/wiki/Compatibility-and-format
[wBench]: https://github.com/YadeWira/heatshrink-ex/wiki/Benchmarks
[wAPI]: https://github.com/YadeWira/heatshrink-ex/wiki/Library-API
[wFAQ]: https://github.com/YadeWira/heatshrink-ex/wiki/FAQ
[wBuilding]: https://github.com/YadeWira/heatshrink-ex/wiki/Building
