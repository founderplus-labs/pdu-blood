# Port map

Every Blood file replaces the Rust source beside it in pdu 0.24.1. The program files live in
`pkg/pdu/`; the differential fuzzer and its generators live in `pkg/pdu-fuzz/`.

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

Tests live in `*_tests.blood` next to their module: 23 golden chart cases ported from pdu's own
`tests/visualizer.rs`, unit and real-filesystem tests, and seeded properties in `fuzz_tests.blood`
and `os_name_tests.blood`. `pkg/pdu-fuzz/fuzz.blood` is the differential fuzzer and `fuzz_gen.blood`
its generators.
