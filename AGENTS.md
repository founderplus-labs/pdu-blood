# AGENTS.md

This is a Blood workspace (`workspace.blood` lists its member packages and pins Blood 0.0.22).

- `pkg/pdu` (entry `pdu.main`) is the pdu 0.24.1 port. Each module's tests sit beside it as `*_tests.blood`.
- `pkg/pdu-fuzz` (entry `pdu.fuzz.main`) is the differential fuzzer against the official pdu binary.

Run from the repository root:

```sh
blood check
blood lint
blood test
blood build --release pdu.main -o pdu-bin
```

`blood guide`, `blood guide std` and `blood guide list` explain syntax, stdlib signatures and topics.

The reference is KSXGitHub/parallel-disk-usage 0.24.1. Output changes must keep stdout, stderr and
exit codes matching the official binary. See README.md and docs/.
