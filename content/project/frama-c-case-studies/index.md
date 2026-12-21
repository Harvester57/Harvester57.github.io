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
---

![Frama-C Cryptographic Case Studies six-pillar architecture](architecture.svg)

**Frama-C-case-studies** hosts six complete, offline-certified ISO C99 cryptographic implementations built and verified with a uniform **six-pillar certification pipeline**:

1. **Four-way specification sync:** Cross-checks constants and reference test vectors across C99, ACSL, Rocq, and Python.
2. **Rocq 9.2 algebraic proofs:** Proves mathematical invariants and negative witnesses with zero Admitted lemmas and zero custom axioms.
3. **Closed ACSL and Frama-C 35.0 WP + RTE replay:** Discharges all goals over all 12 canonical Rocq-proved `.mlw` theories, with smoke-test vacuity checks and identical upstream Frama-C cross-replay.
4. **Adversarial mutant rejection:** Injects targeted cryptographic and boundary bugs and requires every mutant to be rejected by both WP and Known Answer Tests (KATs).
5. **Three-architecture compiler parity:** Verifies byte-identical KAT outputs across x86_64, aarch64, and riscv64 under CompCert 3.18, GCC, and Clang.
6. **Translation validation and provenance:** Certifies compiled binaries on all three architectures with `fc-certc` and binds all sources, certificates, and reports with SHA-256 manifests.

### Verified Case Studies

All figures below are taken directly from each case study's committed JSON certification report:

| Case Study | Standard & Scope | Rocq Theorems (Admitted) | WP + RTE Goals (JSON / Log) | Mutants Killed (WP & KAT) | KAT Builds | 3-Arch Certs |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| **AES-128** | NIST FIPS 197 (encrypt, decrypt, CT algebraic S-Box) | 34 (0) | 726 / 744 | 7 / 7 | 7 / 7 | 3 / 3 |
| **P-384 & ECDSA** | NIST FIPS 186-5 field/curve arithmetic & pre-hashed ECDSA | 75 (0) | 4,624 / 4,668 | 7 / 7 | 7 / 7 | 3 / 3 |
| **SHA-3 & KDF** | NIST FIPS 202 SHA-3/SHAKE, FIPS 180-4 SHA-384, HMAC, HKDF | 53 (0) | 1,257 / 1,295 | 8 / 8 | 7 / 7 | 3 / 3 |
| **ML-KEM-1024** | NIST FIPS 203 (composing SHA-3 Keccak sponge; 20 ACVP vectors) | 44 (0) | 1,934 / 1,984 | 8 / 8 | 7 / 7 | 3 / 3 |
| **Brainpool EC-GDSA** | BSI TR-03111 / RFC 5639 brainpoolP256r1 & brainpoolP384r1 | 170 (0) | 9,969 / 10,053 | 16 / 16 | 14 / 14 | 6 / 6 |
| **Hybrid PQ-TLS** | RFC 10024 SecP384r1MLKEM1024 + RFC 8446 TLS 1.3 HKDF-SHA-384 | 36 (0) | 1,222 / 1,244 | 8 / 8 | 7 / 7 | 3 / 3 |
| **Total** | **6 end-to-end verified C99 case studies** | **412 (0)** | **19,732 / 19,988** | **54 / 54** | **49 / 49** | **21 / 21** |

Every case study matches its exact JSON goal total across both `frama-c-verified` and upstream Frama-C, passes its isolated smoke-test vacuity check, and rejects 100% of adversarial mutants in both WP and KAT execution.
