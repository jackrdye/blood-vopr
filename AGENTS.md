# `blood-vopr` — Agent & Contributor Guide

Reusable Viewstamped Operation & Deterministic Simulation Testing (DST) harness (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_vopr.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `rng.blood` — Deterministic SplitMix64 / Xoshiro PRNG
- `clock.blood` — Deterministic logical/monotonic simulation clock with drift/skew
- `network.blood` — Fault-injecting `SimNetwork` (drops, duplicates, reorders, partitions)
- `disk.blood` — Fault-injecting `SimDisk` (torn writes, fsync loss, bit-flips)
- `swarm.blood / types.blood` — Swarm fault-profile configuration and shared types
- `vopr_tests.blood / bench_tests.blood` — Determinism, fault-injection, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []`; simulation runs must be 100% deterministic from seed alone.
- Zero ambient clock, randomness, or OS I/O.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
