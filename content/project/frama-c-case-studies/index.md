---
title: "Frama-C Cryptographic Case Studies"
summary: "Six end-to-end formally verified ISO C99 cryptographic implementations (AES-128, P-384, SHA-3/KDF, ML-KEM-1024, Brainpool EC-GDSA, hybrid PQ-TLS) with Rocq 9.2, WP+RTE, 54/54 mutant kills, and 3-arch CompCert."
tags:
  - Cryptography
  - Formal Verification
  - Post-Quantum
  - Frama-C
  - Rocq
  - CompCert
date: 2026-12-17
featured: true
links:
  - icon: brands/github
    name: Code
    url: https://github.com/Harvester57/Frama-C-case-studies
  - icon: hero/document-text
    name: Benchmark
    url: /post/formal-verification-rl-eval-benchmark/
---

![Frama-C Cryptographic Case Studies six-pillar architecture](architecture.svg)

**Frama-C-case-studies** provides six complete, offline-certified ISO C99 cryptographic implementations verified through a uniform **six-pillar certification architecture**: 4-way specification sync (C99/ACSL/Rocq/Python), Rocq `9.2` algebraic proofs, Frama-C `35.0` WP + RTE over all `12` canonical Rocq-proved `.mlw` theories (with upstream Frama-C cross-replay and `-wp-smoke-tests`), adversarial mutant rejection, CompCert `3.18` + GCC + Clang 3-architecture KAT parity (`x86_64`, `aarch64`, `riscv64`), and `fc-certc` translation validation.

### Verified Corpus Summary (`reports/*_case_study_report.json`)

- **AES-128 (FIPS 197):** `34` Rocq theorems (`0` `Admitted`), `726/726` JSON (`744/744` log) WP+RTE goals, `7/7` mutants killed, `7/7` KAT builds, `3/3` `fc-certc` certs.
- **P-384 & ECDSA (FIPS 186-5):** `75` Rocq theorems, `4,624/4,624` JSON (`4,668/4,668` log) goals, `7/7` mutants killed, `7/7` KAT builds, `3/3` `fc-certc` certs.
- **SHA-3 / SHAKE / SHA-384 / HMAC / HKDF (FIPS 202 & 180-4):** `53` Rocq theorems, `1,257/1,257` JSON (`1,295/1,295` log) goals, `8/8` mutants killed, `7/7` KAT builds, `3/3` `fc-certc` certs.
- **ML-KEM-1024 (FIPS 203, `20` NIST ACVP vectors):** `44` Rocq theorems, `1,934/1,934` JSON (`1,984/1,984` log) goals, `8/8` mutants killed, `7/7` KAT builds, `3/3` `fc-certc` certs.
- **Brainpool P256r1 + P384r1 EC-GDSA (BSI TR-03111 / RFC 5639):** `170` Rocq theorems, `9,969/9,969` JSON (`10,053/10,053` log) goals, `16/16` mutants killed, `14/14` KAT builds, `6/6` `fc-certc` certs.
- **SecP384r1MLKEM1024 + TLS 1.3 HKDF (RFC 10024 / RFC 8446):** `36` Rocq theorems, `1,222/1,222` JSON (`1,244/1,244` log) goals, `8/8` mutants killed, `7/7` KAT builds, `3/3` `fc-certc` certs.
- **Combined totals:** `412` Rocq theorems (`0` `Admitted`, `0` custom axioms), `19,732/19,732` JSON (`19,988/19,988` log) WP+RTE goals with identical upstream Frama-C cross-replay, `54/54` adversarial mutants rejected by both WP and KATs, `49/49` KAT builds, and `21/21` `fc-certc` 3-arch certificates.
