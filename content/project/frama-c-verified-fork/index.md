---
title: "Frama-C Verified Fork"
summary: "Directly compilable Frama-C 35.0 fork integrating 52 Rocq-extracted OCaml modules, 8 opt-in verified Eva domains, and the fc-certc CompCert 3.18 validator with GHCR Docker images."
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
---

![Frama-C Verified Fork architecture](architecture.svg)

**Frama-C Verified Fork** (`verified-main`) is a directly compilable fork of [Frama-C](https://frama-c.com/) (35~dev, upstream base commit `861727a356`) synchronized one-way from [Frama-C-verification](https://github.com/Harvester57/Frama-C-verification). It packages the Rocq-extracted OCaml cores, verified Eva domains, and the `fc-certc` translation validator into a ready-to-run build and Docker container.

### Key Features

- **Integrated verified cores:** Bundles 52 Rocq-extracted OCaml modules across 14 directories via 23 patch layers touching 392 upstream files (0 unapplied patches). All 142 tracked manifest files (104 extracted files, 17 shims, 14 adapters, and 7 `fc-certc` files) are SHA-256 verified on every commit.
- **Eight opt-in Eva domains:** Selectable side by side with native domains through `-eva-domains`: sign, equality, symbolic locations, taint, octagons, gauges, bitwise, and multidimensional arrays (`verified-*`).
- **Side-by-side Docker images:** CI publishes matching verified (`:latest`) and official upstream baseline (`:official`) images to GHCR built on the same OCaml 5.5, Why3, Alt-Ergo, Z3, and CVC5 stack.
- **Continuous hygiene and regression checks:** Automated CI enforces extraction hygiene (banning `Obj.magic`, `assert false`, physical equality, and mutable references) and runs 72 upstream `ptests` suites alongside fork assessments (351 classified oracle deltas: 133 soundness fixes, 149 precision deltas, and 69 unattributed).

### Residual Trusted Computing Base

The 392 patched upstream files, 14 hand-written OCaml domain adapters, 17 shims, the remaining upstream Frama-C code, and external SMT provers are outside Rocq's proof boundary. Actual live execution of each extracted operation is measured in the companion [Frama-C-verification](https://github.com/Harvester57/Frama-C-verification) ledger.
