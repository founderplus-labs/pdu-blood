# Verification against the official binary

The references are the official pdu 0.24.1 release binaries for macOS (`x86_64-apple-darwin`,
under Rosetta) and Linux on x86-64 (both `x86_64-unknown-linux-gnu` and
`x86_64-unknown-linux-musl`). Their SHA-256 sums were checked against the release. Every
comparison covers stdout, stderr and exit code.

`pkg/pdu-fuzz/fuzz.blood` builds a random case from a seed, runs both programs on it and compares them:

```sh
blood build --release pdu.fuzz.main -o pdu-fuzz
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
