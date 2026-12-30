# Security Policy (`blood-vopr`)

> **Pre-Alpha / Unaudited:** `blood-vopr` is experimental and has not undergone an independent security or formal verification audit.

## Security Scope

`blood-vopr` declares `caps: []` in `package.blood` and performs zero host I/O. High-priority issues include:
- Nondeterminism or seed-reproducibility regressions that hide failing simulation traces
- Integer underflow, overflow, out-of-bounds indexing, or panics on malformed packets, disk sectors, or clock skews
- Silent fault-budget or backpressure bypasses allowing unbounded in-flight memory growth
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
