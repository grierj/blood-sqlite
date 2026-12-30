# Agent Guidelines

Follow these rules whenever working in `blood-sqlite`:

1. **Read the Blood `SKILL.md` before considering any change.**
   Read the upstream Blood skill guide at [skills/blood/SKILL.md](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) (or the matching offline copy shipped with the pinned toolchain under `~/.blood/toolchains/v<version>/share/skill/SKILL.md`) before planning or writing code. Reuse upstream `std` / built-in packages (`sql`, `verify`, etc.) and current Blood idioms rather than hand-rolling duplicates—this repository is temporary and should point back to upstream Blood as much as possible.

2. **Prefer formal proofs over unit tests unless there is no significant benefit.**
   Use Blood's `verify` package (`verify.Model` + `verify.Sut` state-machine conformance, `verify.breaks` mutation checks, `verify.property` / `verify.compare` with `verify.ReachTracker`) for stateful protocols, caches, bounds/orderings, concurrency, and invariants. Reserve plain unit tests for trivial wiring, one-off CLI/API surface checks, or exact regression fixtures where a formal model or property test adds no meaningful coverage.

3. **Benchmark before and after—and push performance forward on every major change.**
   Capture before/after benchmarks on every major change. Do not settle for merely avoiding regressions: actively look for ways to make the engine faster, unless doing so would compromise security, correctness, or functionality.
