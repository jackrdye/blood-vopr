# Contributing to `blood-vopr`

`blood-vopr` is a pure, deterministic, zero-capability (`caps: []`) Deterministic Simulation Testing (DST) and fault-injection framework written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floats:** All timing, skew, basis-point probabilities (`0..=10_000`), and fault decisions use exact integer arithmetic (`u64`, `u32`, `i64`, `u8`).
- **Bit-reproducible determinism:** Identical `u64` seeds must produce byte-identical packet delivery orders, timer firings, disk crash states, `SimReport` outputs, and `trace_hash` values across runs.
- **Stream isolation:** Network, disk, clock, fault-injector, and workload PRNG streams must remain forked via `Rng.fork(label_hash)` so changing one subsystem does not perturb unrelated fault streams.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --seeds 0:100 --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers pass `blood check` cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
