# pdu in Blood

[![ci](https://github.com/founderplus-labs/pdu-blood/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/founderplus-labs/pdu-blood/actions/workflows/ci.yml)

A full rewrite of [`KSXGitHub/parallel-disk-usage`](https://github.com/KSXGitHub/parallel-disk-usage)
(`pdu` 0.24.1) in the [Blood](https://blood-lang.org/) programming language.
Open source, maintained by [Founderplus Labs](https://github.com/founderplus-labs).

`pdu` renders a directory tree with size bars, a percentage column, optional hardlink
deduplication, JSON output and JSON input. This port keeps the same CLI, the same chart
format, the same JSON schema (`2026-04-02`) and the same exit codes. It builds and runs on macOS
and Linux; Windows is not supported.

## Install

Prebuilt binaries are attached to [release v0.24.1](https://github.com/founderplus-labs/pdu-blood/releases/tag/v0.24.1):

| Binary | Runs on |
| --- | --- |
| `pdu-aarch64-macos` | macOS on Apple Silicon |
| `pdu-x86_64-linux-static` | any x86-64 Linux, no extra libraries |
| `pdu-x86_64-linux-gnu` | x86-64 Linux with glibc 2.34 or newer |

Check them with `sha256sum -c SHA256SUMS` (Linux) or `shasum -a 256 -c SHA256SUMS` (macOS).

## Build and test

`workspace.blood` pins Blood 0.0.22; a `blood` that is already installed switches to that
version. Running from the repository root covers every package.

```sh
blood check
blood lint
blood test                 # native (uses clang on the host)
blood test --engine vm     # pure tests only (no host effects)
blood test --seeds 300 -k fuzz_tests   # sweep the properties over more seeds
blood build --release pdu.main -o pdu-bin
blood build --release pdu.fuzz.main -o pdu-fuzz
# a Linux binary without any library to install (needs musl-dev)
blood build --release --target x86_64-unknown-linux-musl pdu.main -o pdu-static
./pdu-bin --quantity=apparent-size --bytes-format=binary --total-width=90 .
```

## Repository layout

A Blood workspace with two packages:

```text
workspace.blood        the workspace: members pkg/*, compiler 0.0.22
pkg/pdu/               the pdu program, entry pdu.main
  exports/             shell completions and manual page
pkg/pdu-fuzz/          the differential fuzzer, entry pdu.fuzz.main
docs/                  port map, verification report, speed measurements
```

Sources and their tests sit side by side in `pkg/pdu/` (`*_tests.blood`, Blood convention).
[docs/port-map.md](docs/port-map.md) maps every Blood file to the Rust module it replaces.

## What is implemented

- all flags: `--json-input`, `--json-output`, `-b/--bytes-format`, `-H/--deduplicate-hardlinks`
  (aliases `--detect-links`, `--dedupe-links`), `-x/--one-file-system`, `--top-down`,
  `--align-right`, `-q/--quantity` (aliases `len`, `blksize`, `blocks`), `-d/--max-depth`
  (alias `--depth`, `inf` allowed), `-w/--total-width` (alias `--width`),
  `--column-width TREE BAR`, `-m/--min-ratio`, `--no-sort`, `-s/--silent-errors`
  (alias `--no-errors`), `-p/--progress`, `--threads`, `--omit-json-shared-details`,
  `--omit-json-shared-summary`, `-h/--help`, `-V/--version`
- same conflict rules, same value aliases, same exit codes
  (2 serialization/CLI, 3 deserialization, 4 json-input conflict, 5 invalid reflection, 6 unsupported)
- apparent size, block size (blocks * 512) and block count via `lstat`
- one-file-system boundary per root device
- hardlink detection, dedup subtraction at every ancestor, summary report, JSON `shared.details`
  and `shared.summary` (including the omit flags and the "skip empty/default" rules)
- multi-argument mode with the `(total)` fake root and overlapping-argument removal
- JSON input: schema check, reflection validation (child larger than parent), depth/ratio/sort
  shaping, optional summary appended after the chart, blocks vs bytes units
- terminal width from `TIOCGWINSZ` (fallback 150) through `std.os.term_winsize`
- live progress meter (`--progress`): 100 ms throttled `\r` status line on stderr with the same
  counters and wording as pdu (`scanned`, `total`, `linked`, `shared`, `erred`), cleared before
  each error line and cleared again when the scan ends
- parallel scanning: workers take folders from one queue and split their work when another worker
  is idle; `--threads=N` caps the workers at N, `--threads=max` uses the full Blood task pool,
  `--threads=auto` runs the HDD check first (an HDD prints pdu's warning and limits to 1)

## Verification

Every run compares stdout, stderr and exit code against the official pdu 0.24.1 binaries. The
differential fuzzer in `pkg/pdu-fuzz` found no difference on 3,000 argument sets, 1,996 damaged
JSON inputs, 1,942 random trees and 1,430 real folders on macOS; on Linux the four runs matched
7,998, 5,996, 5,805 and 2,188 cases. Where pdu itself crashes, this port answers instead.

[docs/verification.md](docs/verification.md) has the full table, the fuzzer usage and the fixed
cases.

## Speed

With `--threads=max` and a warm cache, scanning 300,000 files on Linux takes 0.275 s against
0.457 s for the fastest official x86-64 Linux binary. On an M4, `/usr` and the frameworks take
0.245 s against 0.354 s for pdu built from source.

[docs/performance.md](docs/performance.md) has the full tables and the explanation.

## Known differences

- **Where pdu crashes, this port answers.** pdu 0.24.1 panics (exit 101) when it cuts a name in
  the middle of a multi-byte character (`String::truncate`), and when `--column-width` is given
  twice. This port cuts at the previous character, and reports the repeated option.
- **JSON output of names that are not UTF-8**: pdu panics, or stops in the middle of the JSON and
  still exits with 0. This port prints an error, no JSON, and exits with 2. The chart shows such
  names the same way pdu does.
- **`shared.details[].paths` order**: pdu serializes a `HashSet`, so the order changes from run
  to run (the official binary differs from itself). This port sorts the paths.
- **`/dev/fd` and `/proc/self`** describe the program that reads them, so they never match.
- **`--progress`** has the same wording and clearing, but the numbers are timing snapshots, so it
  is not part of the byte-for-byte comparison.

Not tested: a physical spinning disk, network file systems and Windows.

## License

Apache-2.0, like pdu. The original work is © 2021 Hoàng Văn Khải; this port and its changes are
© 2026 Founderplus Labs. The chart, the texts, the shell completions and the manual page in
`pkg/pdu/exports/` come from [KSXGitHub/parallel-disk-usage](https://github.com/KSXGitHub/parallel-disk-usage).
See [NOTICE](NOTICE).
