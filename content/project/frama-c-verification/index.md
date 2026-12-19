---
title: "Frama-C-Verification"
summary: "Rocq 9.2 formal verification of Frama-C across 51 staged theories (16,826 proved statements, 0 Admitted/Axiom), CompCert 3.18 bridges, fc-certc translation validator, and wp-why3-proofcheck."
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
  - icon: hero/document-text
    name: Write-up
    url: /post/verifying-the-verifier-and-agentic-c-assurance/
---

![Frama-C-Verification four-layer Rocq 9.2 and CompCert 3.18 architecture](architecture.svg)

**Frama-C-Verification** formalizes core components of [Frama-C](https://frama-c.com/) (`34.0` / `35.0~~dev`) in **Rocq `9.2`**, links abstract soundness proofs directly to upstream **CompCert `3.18`** C99 semantics, extracts pure OCaml `5.5` cores, and checks them against stock Frama-C and four-way `gcc`/`clang` C99 oracles.

### Ledger-Verified Scope (`ledger/summary.json`, `2026-12-19`)

- **51 verified stages** across four pillars (`51/51` proof scripts and `51/51` differential scripts passed offline replay).
- **16,826 proved statements** (`9,432` Theorems, `7,361` Lemmas, `33` Corollaries/Examples/Remarks) in `414,595` lines of `.v` with **`0` `Admitted`** and **`0` `Axiom`/`Parameter`/`Conjecture`** commands (`9,626` relayed `Print Assumptions` audits with `0` unexpected axioms; `21` `Hypothesis`, `69` `Variable`, and `7` `Context` section-scoped premises unreviewed).
- **2,875 extraction roots** (`2,393` stage operations + `482` upstream/buggy models); **`649` Class A** (`440` `A1` + `209` `A2`) live operations measured in the verified fork against ratchet watermark `403` (`1` active waiver).
- **Defect ledger:** `463` catalog rows citing `460` distinct GitHub issues (`456` open, `179` labelled `soundness`); `406` of `491` ledger rows are tier `cli` (reproducer and control verified on stock Frama-C `35.0~~dev`).
- **Companions:** `fc-certc` CompCert `3.18` 3-arch translation validator (`CilClightBridge_core`, `59/59` adversarial cases rejected; `10/13` CompCert-compilable real-world targets, `46/645` raw corpus), `wp-why3-proofcheck` (`12/12` canonical `.mlw` theories, `1,102` Why3 obligations, `108/108` Tier-1 Rocq benchmark VCs, `8/8` negative cases rejected), and a `19`-target real-world C benchmark (`0.9595x` median wall-time ratio on `core-eva-rte`).
