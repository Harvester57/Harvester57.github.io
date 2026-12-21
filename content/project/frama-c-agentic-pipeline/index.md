---
title: "Frama-C Agentic Pipeline"
summary: "Container-isolated multi-agent verification and hybrid fuzzing pipeline combining bear build capture, ASan/UBSan and E-ACSL triage, Eva sharding, WP prover swarms, Dual-Oracle guardrails, and MetAcsl."
tags:
  - Agentic Security
  - Frama-C
  - Fuzzing
  - Static Analysis
  - Formal Verification
date: 2026-12-18
featured: true
links:
  - icon: brands/github
    name: Code
    url: https://github.com/Harvester57/Frama-C-agentic-pipeline
---

![Frama-C Agentic Pipeline architecture](architecture.svg)

**Frama-C Agentic Verification & Hybrid Fuzzing Pipeline** orchestrates Frama-C 34.0 (RTE, Eva, WP, E-ACSL, and MetAcsl), SMT solvers (Alt-Ergo, Z3, CVC5), and Clang LibFuzzer across Phases 0 to 4 inside hardened, network-isolated x86-64 Linux containers.

Given a C project that builds, the pipeline hunts bugs without hand-written annotations, discharges what it can with abstract interpretation and LLM-synthesized ACSL contracts, independently verifies every crash before reporting it, and separates unconditional proofs from open assumptions.

### Pipeline Architecture

- **Containment and build capture (Phase 0):** Captures the target's real build under `bear` inside a dedicated build container, mounts the target repository read-only, disables container networking (`--network none`, `--cap-drop ALL`), and enforces inner resource limits via `sandbox_exec.py`.
- **Zero-ACSL fuzzing and abstract interpretation (Phases 1–2):** A standalone smoke gate quarantines broken harness cases before LibFuzzer explores under ASan/UBSan and an E-ACSL judge replays corpora to catch intra-struct overflows, uninitialized reads, and security-property violations. Sharded Eva then discharges the bulk of runtime-error checks.
- **Crash Verification Gate and Circuit Breaker:** Fresh Crash Verifier subagents triage every candidate in the sandbox before WP runs so provers never waste budget on broken code. Modules dominated by harness-induced crashes trip a circuit breaker directly into harness repair.
- **Dual-Oracle prover swarm and six security layers (Phases 3–4):** Dependency-ordered Function Provers and Header Architects must pass both dynamic E-ACSL corpus replay and deductive WP plus smoke tests (accepting only sound Typed/Bytes models and pure-ACSL patches). Stalled proofs spawn non-blocking Adversarial Breakers, callers negotiate postconditions through a bounded parent ledger, and MetAcsl checks six security layers: memory safety, termination, memory isolation, authentication gates, output sanitization, and secret wiping/no-leak.

### Status and Operational Limits

- **Confirmed findings:** 20 bugs confirmed across evaluated open-source C libraries — minmea (4), QCBOR (9), NASA CryptoLib (2), and Netfilter libmnl (5) — alongside 0 bugs and 11 proven units on picohttpparser, plus 39+ upstream Frama-C bug reports.
- **Current limits:** Supervised runs on medium-to-large C codebases currently take 5 to 23 hours, and recent runs on targets such as QCBOR, sudo, nanopb, nginx, libmodbus, and c-ares ended incomplete. Deliberately hostile target repositories are out of scope because target binaries share the writable run directory inside the outer container.
