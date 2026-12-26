# Speed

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
