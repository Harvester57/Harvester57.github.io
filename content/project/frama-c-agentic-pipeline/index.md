---
title: "Frama-C Agentic Pipeline"
summary: "Container-isolated multi-agent verification and hybrid fuzzing pipeline combining bear build capture, ASan/UBSan + E-ACSL triage, Eva sharding, WP prover swarms, Dual-Oracle guardrails, and MetAcsl."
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
  - icon: hero/document-text
    name: Governance
    url: /post/governing-autonomous-verification-agents/
---

![Frama-C Agentic Pipeline architecture](architecture.svg)

**Frama-C Agentic Verification & Hybrid Fuzzing Pipeline** orchestrates Frama-C `34.0 (Selenium)` (`RTE`, `Eva`, `WP`, `E-ACSL`, `MetAcsl`), `Alt-Ergo`/`Z3`/`CVC5`, and Clang LibFuzzer across Phases `0` to `4` inside hardened, network-isolated x86-64 Linux containers (`--network none`, `--cap-drop ALL`, read-only `/target`, inner `sandbox_exec.py` `rlimits`).

### Key Engineering Mechanisms

- **Zero-ACSL Explore/Judge fuzzing & Eva pruning:** Captures real builds under `bear`, quarantines broken harness cases via a standalone smoke gate, explores with ASan/UBSan LibFuzzer, judges corpora with E-ACSL, and prunes alarms with sharded Eva.
- **Independent Crash Verification Gate & Circuit Breaker:** Fresh Crash Verifier subagents triage every candidate before WP runs; modules dominated by `harness_induced` faults trip a Verifier Circuit Breaker directly into harness repair.
- **Dual-Oracle WP Prover Swarm & 6 Security Layers:** Dependency-ordered Function Provers and Header Architects must satisfy both dynamic E-ACSL corpus replay and deductive WP + smoke tests (`Typed`/`Bytes` only, pure-ACSL token immutability), backed by Adversarial Breakers, mediated caller-callee contract negotiation, and six MetAcsl security layers (AoRTE, termination, framing/isolation, auth gates, output sanitization, secret wiping/no-leak).
- **Measured status:** Confirmed `20` bugs across `minmea` (`4`), `QCBOR` (`9`), NASA `CryptoLib` (`2`), and `libmnl` (`5`), plus `39+` upstream Frama-C bug reports; recent supervised runs on larger codebases (`5` to `23` hours) ended `incomplete`, documented transparently under `docs/runs/`.
