<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-vopr — Reusable deterministic simulation testing (DST) & fault-injection framework" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Reusable deterministic simulation testing (DST) &amp; fault-injection framework.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-96.02%25-238636?style=flat-square" alt="Mutation kill rate 96.02%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#worked-demo-single-seed-chaos-to-heal-simulation-with-disk-fsync--invariants">Demo</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#architecture--modules-v010">Architecture</a> ·
  <a href="https://github.com/jackrdye?tab=repositories">All Blood Tools</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Worked Demo: Single-Seed Chaos-to-Heal Simulation with Disk Fsync & Invariants

Drive a 3-node cluster through 40 chaotic ticks (drops, duplicates, partitions, crashes, disk gremlins) and 15 heal ticks from one `seed: u64`; any invariant break fails with `InvariantViolation { seed, tick, name, detail }` and replays bit-for-bit identically:

```blood
namespace demo

pub fn run_simulated_check(seed: u64) -> blood_vopr.SimReport fails { blood_vopr.Error } {
    let profile: blood_vopr.FaultProfile = blood_vopr.FaultProfile.chaotic()
    profile.chaos_ticks = 40
    profile.heal_ticks = 15

    let swarm: blood_vopr.SwarmContext = blood_vopr.SwarmContext.new(seed, 3, profile)?
    let _ = swarm.schedule_timer(0, profile.tick_ns * 5, 1)?

    while !swarm.is_done() {
        let ev: blood_vopr.TickEvents = swarm.step_tick()?
        if swarm.is_node_running(0)? {
            let framed: Vec<u8> = blood_vopr.frame_with_checksum([1u8, 2u8, 3u8, 4u8])
            swarm.write_sector(0, ev.tick % 8, framed)?
            let _ = swarm.fsync_node(0)?
            let _ = swarm.send(0, 1, [ev.tick.to_u8()])?
        }
        swarm.assert_invariant(ev.now_ns > 0, "monotonic_clock", "simulated clock must advance")?
    }

    swarm.report()
}
```

## Install

```sh
blood pkg add github:jackrdye/blood-vopr@v0.1.0 --name blood_vopr
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_vopr"
        source: .Git {
            url: "https://github.com/jackrdye/blood-vopr"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_vopr
```

> Star `blood-vopr` if you build deterministic simulation tests for consensus, storage, or distributed state machines in Blood.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple Silicon `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · zero floats (`f32`/`f64`) |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`{"lexicon": true}`) · 17/17 VM & `-O3` · `--guard=underflow` · `--asan` |
| **Seeded DST Sweeps** | `blood test --seeds 0:100 --release --engine native` — **100/100** 3-node WAL DST runs across `chaotic`, `partition_storm`, and `disk_gremlins` profiles (plus deterministic bug-catching replay tests) |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**12,221 cases**, 97 corpus, 582 edges observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **96.02%** (193/201 killed, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_network_1000_packets`: **54.6 µs** (~55 ns/packet, ~18.3M pkts/s) · `bench_swarm_500_ticks`: **46.2 µs** (~92 ns/tick, 1.8 MiB RSS) |

## Why Blood `caps: []` for Deterministic Simulation?

In most languages, *"this simulator never touches wall-clock time, OS entropy, sockets, or disk"* is a convention enforced only by code review. In Blood, ambient host capabilities are declared in `package.blood`:

```blood
Package {
    name: "blood_vopr"
    version: "0.1.0"
    caps: []
}
```

With `caps: []` and zero `needs { ... }` clauses across all production modules, `blood check` rejects accidental host I/O or capability-bearing dependencies at compile time. Given the same `u64` seed, two runs of `SwarmContext` produce **100% bit-for-bit identical** packet orders, timer firings, disk crash states, `SimReport` summaries, and `trace_hash` digests.

## Architecture & Modules (`v0.1.0`)

- **Deterministic PRNG (`rng.blood`):** `Rng` (SplitMix64 seeding + Xoshiro256** generator) with explicit non-mutating stream forking (`fork(label_hash: u64)`) so network, disk, clock, fault-injector, and workload streams never perturb each other; unbiased rejection sampling (`next_below`, `next_range`), exact basis-point probability (`chance_bps(bps: u32)` over `0..=10_000`), `pick_index`, and Fisher-Yates `shuffle_u64`.
- **Simulated Clock & Timers (`clock.blood`):** `SimClock` managing monotonic global nanoseconds (`now_ns`), bounded per-node signed clock skew/drift (`[-max_skew_ns, +max_skew_ns]`), saturating `node_time_ns`, and `TimerQueue` (`schedule_at`, `schedule_after`, `cancel`, `cancel_node`, `poll_due`) with deterministic `(fire_at_ns, id)` ordering.
- **Fault-Injecting Simulated Network (`network.blood`):** `NetworkConfig` (`min_latency_ns`, `max_latency_ns`, `drop_bps`, `dup_bps`, `reorder_bps`, `max_in_flight` backpressure cap), `SimNetwork` with asymmetric/symmetric partition controls (`partition_link`, `partition_pair`, `heal_link`, `heal_pair`, `isolate_node`, `heal_node`, `heal_all`, `is_partitioned`), `deliver_due(now_ns)` sorted strictly by `(deliver_at_ns, id)`, and `NetworkStats` counters.
- **Fault-Injecting Simulated Disk (`disk.blood`):** `DiskConfig` (`bitflip_bps`, `torn_write_bps`, `drop_unfsynced_on_crash`, `max_sectors`), `SimDisk` separating buffered writes from `fsync`ed durability, power-loss `crash(mut rng)` modeling unfsynced drops and deterministic torn prefix writes, `inject_bitflip(sector, byte_idx, bit)`, and 64-bit FNV-1a checksum framing (`checksum_fnv1a`, `verify_checksum`, `frame_with_checksum`, `verify_framed`).
- **Node Lifecycle, Fault Profiles & Swarm Harness (`swarm.blood`, `types.blood`):** `NodeStatus` (`Running`, `Crashed`, `Recovering`), `FaultPhase` (`Chaos`, `Heal`), preset `FaultProfile` schedules (`calm`, `chaotic`, `partition_storm`, `disk_gremlins`), `SwarmContext` uniting forked streams + automatic chaos-to-heal phase transitions + `check_invariant`/`assert_invariant` with exact `InvariantViolation { seed, tick, name, detail }` diagnostics, `SimReport`, and generic typed `Envelope<M>`.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; pure in-memory simulation — timings vary with CPU model and machine load):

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
```

| Benchmark | Sampled Median (`-O3`, 10 samples) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_vopr.bench_network_1000_packets` | **54,598 ns/iter** | 55,736 ns/iter | 1.8 MiB | 1,000 packets through 5-node `SimNetwork` with latency, drops, dups, reordering & sorted delivery (~55 ns/pkt) |
| `blood_vopr.bench_swarm_500_ticks` | **46,227 ns/iter** | 46,491 ns/iter | 1.8 MiB | 400 chaos ticks + 100 heal ticks across 3 nodes with partitions, crashes, disk fsyncs & invariant checks (~92 ns/tick) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
