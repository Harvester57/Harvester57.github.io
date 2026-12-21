---
title: "Frama-C-Verification"
summary: "Rocq 9.2 formal verification of Frama-C across 51 staged theories, direct CompCert 3.18 bridges, the fc-certc translation validator, and proof-checked WP/Why3 certification."
tags:
  - Formal Verification
  - Frama-C
  - Rocq
  - CompCert
  - OCaml
date: 2026-12-19T18:00:00Z
featured: true
links:
  - icon: brands/github
    name: Code
    url: https://github.com/Harvester57/Frama-C-verification
---

![Frama-C-Verification four-layer Rocq 9.2 and CompCert 3.18 architecture](architecture.svg)

**Frama-C-Verification** formally verifies core components of [Frama-C](https://frama-c.com/) (34.0 / 35.0) in **Rocq 9.2**. Each verified stage links abstract soundness proofs directly to upstream **CompCert 3.18** C99 semantics, extracts pure OCaml 5.5 code, and validates its behavior against stock Frama-C and four-way GCC/Clang C99 oracles.

All figures below are recomputed from the repository's deterministic evidence ledger (snapshot 2026-12-19) or relayed from committed JSON reports.

### Four-Layer Methodology

- **Formal domain proofs:** Concretization-based soundness proofs (`wf` invariants and `gamma` concretization) covering Eva abstract domains, WP, E-ACSL, CIL, RTE, and kernel services across 51 stages (16,826 proved statements: 9,432 theorems, 7,361 lemmas, and 33 corollaries/examples/remarks across 414,595 lines of Rocq, with 0 Admitted and 0 Axiom, Parameter, or Conjecture declarations).
- **Formal negative witnesses:** Upstream Frama-C defects are modeled in Rocq and formally refuted against the specification alongside proofs that the corrected model satisfies it. Across the 491-row defect ledger (463 catalog rows citing 460 distinct GitHub issues, 456 open, 179 labelled soundness), 406 rows are confirmed at tier CLI (reproducer and control verified on stock Frama-C 35.0), 39 rest on stage probe replays, and 46 have no tier.
- **Direct CompCert 3.18 bridges:** Proofs import upstream CompCert 3.18 C99 semantics directly rather than mirroring them by hand.
- **Audited extraction and live measurement:** Extracted OCaml forbids `Obj.magic`, `assert false`, physical equality, and mutable references. All 51 proof scripts and 51 differential scripts passed offline replay. Of 2,875 extraction roots (2,393 stage operations plus 482 upstream models), 649 operations are measured as Class A live inside the verified fork (440 default-mode A1 and 209 opt-in domain A2, passing the ratchet watermark of 403 with 1 active waiver).

### Companion Tools and Benchmarks

| Component | Scope | Verified Result |
| :--- | :--- | :--- |
| **fc-certc** | CompCert 3.18 translation validator (x86_64, aarch64, riscv64) | 59/59 adversarial cases rejected; 10/13 CompCert-compilable real-world targets certified (46/645 raw corpus) |
| **wp-why3-proofcheck** | Rocq realizations of all 12 Frama-C WP Why3 theories and VC replay | 12/12 `.mlw` theories (1,102 obligations, 1,291 audited theorems); 108/108 benchmark VCs replayed in Rocq; 8/8 negative cases rejected |
| **Real-world C benchmark** | Vanilla vs. verified Frama-C across 19 open-source C codebases (270,260 raw LoC) | 0.96x median wall-time ratio on default Eva + RTE (19/19 pairs); 1.06x median peak RSS |

### Scope and Trusted Computing Base

Section-scoped assumptions (21 Hypothesis, 69 Variable, and 7 Context declarations) have not been reviewed yet, and 1,432 Class C operations are checked by stage differential tests rather than invoked across module interfaces in the fork. Extraction directives (7,808 directives across 199 distinct realizations), hand-written OCaml/C shims, fork adapters, and external SMT solvers outside Tier-1 Rocq replay remain in the Trusted Computing Base.
