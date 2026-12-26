# pdu-fuzz

Differential fuzzer for the pdu port. It builds random argument sets, damaged JSON input, charts
and real folders from a seed, runs the official pdu and this port, and compares stdout, stderr
and exit code. Entry `pdu.fuzz.main`.

```sh
blood build --release pdu.fuzz.main -o pdu-fuzz
./pdu-fuzz MODE OFFICIAL_PDU THIS_PDU WORKDIR FIRST_SEED COUNT
```

`MODE` is `chart`, `damaged`, `args` or `files`. Results are in
[docs/verification.md](../../docs/verification.md).
