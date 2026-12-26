# pdu in Blood

A full rewrite of [`KSXGitHub/parallel-disk-usage`](https://github.com/KSXGitHub/parallel-disk-usage)
(`pdu` 0.24.1) in the [Blood](https://blood-lang.org/) programming language.
Open source, maintained by [Founderplus Labs](https://github.com/founderplus-labs).

`pdu` renders a directory tree with size bars, a percentage column, optional hardlink
deduplication, JSON output and JSON input. This port keeps the same CLI, the same chart
format, the same JSON schema (`2026-04-02`) and the same exit codes. It builds and runs on macOS
and Linux; Windows is not supported.

## Layout

| Rust source (pdu) | Blood file | What it does |
| --- | --- | --- |
| `src/args.rs`, `src/args/*` | `args.blood` | options, defaults, value validation |
| `clap_builder` 4.6.7, `strsim` | `clap.blood` | the part of clap pdu goes through: token order, pending values, conflicts, usage lines, suggestions |
| `src/bytes_format.rs`, `src/bytes_format/*` | `bytes_format.blood` | `plain` / `metric` / `binary` byte formatting, rounded division |
| `src/data_tree.rs`, `src/data_tree/*` | `tree.blood` | tree type, depth retention, culling, sorting |
| `src/tree_builder.rs`, `src/fs_tree_builder.rs` | `fs_scan.blood` | filesystem walk (stat, list, device boundary, hardlink recording), totals, depth cut-off |
| (macOS only) | `mac_list.blood` | lists and measures a folder in one call, `getattrlistbulk(2)` |
| `src/hardlink/*` | `hardlink.blood` | hardlink registry, summary, path-prefix deduplication |
| `src/visualizer/*` | `visualizer.blood` | tree drawing, truncation, proportion bars, column widths |
| `src/json_data.rs`, `src/data_tree/reflection.rs` | `json.blood` | JSON output and `--json-input` parsing/validation |
| `serde_json` 1.0.154 | `serde.blood` | streaming JSON reader with serde's error texts, positions and recursion limit |
| `unicode-width` 0.1.14, `str::trim`, `{:?}` | `rust_text.blood`, `unicode_tables.blood` | column width, white space and quoting of names |
| `core::slice::sort_unstable_by` | `rust_sort.blood` | the exact order of entries with equal size |
| `src/app/overlapping_arguments.rs` | `overlap.blood` | drop duplicate or nested directory arguments before dedup |
| `src/os_string_display.rs`, `std::path` | `os_name.blood` | names and paths as raw bytes, so names that are not UTF-8 survive |
| `src/status_board.rs`, `src/reporter/*` | `progress.blood` | stderr status line: 100 ms progress meter, error lines |
| `src/app/hdd.rs`, `src/app/mount_point.rs`, `sysinfo` 0.40.3 | `hdd.blood` | `--threads=auto` HDD detection (Linux procfs/sysfs, virtual disks taken out) |
| Rust `std::io::Error` display | `os_error.blood` | `Message (os error N)` formatting from `std.os.Errno` |
| `src/lib.rs`, `cli/main.rs`, `src/app.rs` | `main.blood` | entry point, wiring, exit codes, help/version |
| the `-h` / `--help` texts | `help.blood` | `-h` / `--help` texts |

Tests live in `*_tests.blood` (Blood convention): 23 golden chart cases ported from pdu's own
`tests/visualizer.rs`, unit and real-filesystem tests, and seeded properties in
`fuzz_tests.blood` and `os_name_tests.blood`. `fuzz.blood` is the differential fuzzer and `fuzz_gen.blood` its generators.

## Build and test

```sh
blood check
blood lint
blood test                 # native (uses clang on the host)
blood test --engine vm     # pure tests only (no host effects)
blood test --seeds 300 -k fuzz_tests   # sweep the properties over more seeds
blood build --release pdu.main -o pdu-bin
# a Linux binary without any library to install (needs musl-dev)
blood build --release --target x86_64-unknown-linux-musl pdu.main -o pdu-static
./pdu-bin --quantity=apparent-size --bytes-format=binary --total-width=90 .
```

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

## Verification against the official binary

The references are the official pdu 0.24.1 release binaries for macOS (`x86_64-apple-darwin`,
under Rosetta) and Linux on x86-64 (both `x86_64-unknown-linux-gnu` and
`x86_64-unknown-linux-musl`). Their SHA-256 sums were checked against the release. Every
comparison covers stdout, stderr and exit code.

`fuzz.blood` builds a random case from a seed, runs both programs on it and compares them:

```sh
blood build pdu.fuzz.main -o pdu-fuzz
./pdu-fuzz MODE OFFICIAL_PDU THIS_PDU WORKDIR FIRST_SEED COUNT
```

Results for this version (cases with the same output / cases that differ / cases where pdu crashed):

| Mode | macOS | Linux, against gnu | Linux, against musl |
| --- | --- | --- | --- |
| `args`: valid and invalid options | 3,000 / 0 / 0 | 7,998 / 0 / 1 | 7,998 / 0 / 1 |
| `damaged`: broken JSON input | 1,996 / 0 / 4 | 5,996 / 0 / 4 | 5,996 / 0 / 4 |
| `chart`: random trees and layouts | 1,942 / 0 / 58 | 5,805 / 0 / 195 | 5,805 / 0 / 195 |
| `files`: real folders with odd names, links and locked folders | 1,430 / 0 / 70 | 2,188 / 0 / 812 | 2,188 / 0 / 812 |

`files` ran another 2,000 cases per Linux reference as an ordinary user, because root can read
locked folders: 1,469 / 0 / 531. The static Linux build matched musl in a further 6,500 cases.

In the "pdu crashed" cases there is no usable reference output; this port only has to survive
them. `files` ignores two orders that pdu itself does not fix: hardlink `paths` and error lines
from parallel threads. One Linux case got no answer from either program:
`--total-width 18446744073709551615`, a line too long to finish drawing.

Five bugs planted on purpose in copies of the code (column width, rounding, tie order,
suggestions, error order) were each caught within 1,500 cases.

Besides the fuzzer:

- 124 fixed cases and 36 probes match, apart from the random order of hardlink `paths`
- 1,176 runs per platform on folders around the sizes where the walk splits its work (0 to 9,000
  entries), paths longer than the system accepts, 400 nested folders, locked folders and hardlinks
  across folders, with 1, 2, 7 and all threads
- 400 scans of a tree that three writers keep changing: no crash, no hang, only "No such file"
  messages
- `/usr`, `/System/Library/Fonts`, `/System/Library/Frameworks`, `/Library`, `/opt/homebrew` and
  `/private/etc` on macOS, and `/usr`, `/etc` and `/var` on Linux, in all three quantities, plain,
  with `--deduplicate-hardlinks` and with `--one-file-system`
- HDD detection matches in 123 runs on Linux with made-up disks under `/sys/block` (SATA, NVMe,
  MMC, VirtIO, Xen, device-mapper links, nested mounts); 61 of them printed the HDD warning

This is evidence, not proof: inputs outside what the generators produce may still differ.

## Speed

Median wall time with `--threads=max`, runs of all programs interleaved, files already in the
system's cache. The Linux machine (7 shared x86-64 cores) runs other work too, so read these as
ratios. The Mac is an M4; pdu has no arm64 release for it, so that column is pdu 0.24.1 built from
source.

| Folder | pdu gnu | pdu musl | this port | this port, static |
| --- | --- | --- | --- | --- |
| Linux, 300,000 files in 4,841 folders | 0.457 s | 0.889 s | 0.275 s | 0.345 s |
| Linux, 150,000 files in one folder | 0.239 s | 0.288 s | 0.214 s | 0.225 s |
| Linux, `/usr` of the machine | 0.203 s | 0.478 s | 0.179 s | 0.283 s |

| Folder | pdu arm64 | this port |
| --- | --- | --- |
| macOS, `/usr` and `/System/Library/Frameworks` | 0.354 s | 0.245 s |
| macOS, `/opt/homebrew` | 2.297 s | 1.582 s |

Most of the time goes to the operating system, which has to look up every file; no language
changes that. The gains come from asking for less: entries are looked up through their open folder,
macOS answers for a whole folder in one call, workers never wait for each other, and the tree is
built only from entries large enough to show.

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
`exports/` come from [KSXGitHub/parallel-disk-usage](https://github.com/KSXGitHub/parallel-disk-usage).
See [NOTICE](NOTICE).
