---
title: "Frama-C Verified Fork"
summary: "Directly compilable Frama-C 35.0~~dev fork wiring 52 Rocq-extracted OCaml modules, 8 opt-in verified-* Eva domains, and the fc-certc CompCert 3.18 validator with GHCR Docker images."
tags:
  - Formal Verification
  - Frama-C
  - OCaml
  - CompCert
  - Docker
date: 2026-12-19T12:00:00Z
featured: true
links:
  - icon: brands/github
    name: Code
    url: https://github.com/Harvester57/Frama-C-verified-fork
  - icon: hero/document-text
    name: Write-up
    url: /post/verifying-the-verifier-and-agentic-c-assurance/
---

![Frama-C Verified Fork architecture](architecture.svg)

**Frama-C Verified Fork (`verified-main`)** is a directly compilable fork of [Frama-C](https://frama-c.com/) (`VERSION` `35~dev`, upstream base commit `861727a356`) synchronized one-way from [Frama-C-verification](https://github.com/Harvester57/Frama-C-verification).

### Architecture and Manifest (`verified/VERIFIED_MANIFEST.json`)

- **52 extracted OCaml modules** across `14` directories, checksummed in `VERIFIED_MANIFEST.json` (`142` tracked files: `104` extracted, `17` shims, `14` adapters, `7` `fc-certc` files), with `23` patch layers modifying `392` upstream files (`0` unapplied patches).
- **8 opt-in Eva domains** selectable via `-eva-domains`: `verified-sign`, `verified-equality`, `verified-symbolic-locs`, `verified-taint`, `verified-octagon`, `verified-gauges`, `verified-bitwise`, and `verified-multidim`.
- **Automated manifest and extraction hygiene CI:** Verifies SHA-256 provenance, rejects `Obj.magic`, `assert false`, `==`, and mutable references in extracted OCaml, runs `72` upstream `ptests` suites alongside fork assessments (`351` classified oracle deltas: `133` `soundness_fix`, `149` `precision`, `69` `unattributed`), and publishes matching `:latest` (verified) and `:official` (upstream baseline) containers to GHCR.
- **Residual TCB:** The `392` patched upstream files, `14` adapters, `17` shims, remaining upstream Frama-C code, and external SMT provers remain unverified.
