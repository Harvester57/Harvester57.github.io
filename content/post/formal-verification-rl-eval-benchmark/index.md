---
title: "An Open Formal-Verification Benchmark and RL Environment for Frontier Models"
subtitle: "Four non-gameable evaluation tracks built on verified Frama-C, Rocq 9.2, CompCert 3.18, and six C99 cryptographic case studies—with deterministic binary oracles and zero LLM-as-judge."
summary: "A concrete proposal to package four open-source formal-verification repositories into a four-track benchmark and RL verification environment covering zero-ACSL C bug hunting, Dual-Oracle ACSL synthesis, Rocq negative-witness proving, and end-to-end verified cryptography with 3-architecture CompCert translation validation."
date: 2026-12-19T12:00:00Z
draft: true
authors:
  - me
tags:
  - Benchmarks
  - Reinforcement Learning
  - Formal Verification
  - Frama-C
  - Rocq
  - CompCert
  - AI Security
categories:
  - Formal Methods
  - Evaluation & Benchmarks
featured: true
---

Frontier coding and reasoning models are rapidly saturating unit-test coding benchmarks and synthetic CTF challenges. As labs invest in reinforcement learning with verifiable rewards (RLVR) for software engineering and cyber defense, two structural bottlenecks appear:

1. **Test suites are gameable.** A model rewarded for passing unit tests can overfit to test cases, weaken assertions, or leave latent undefined behavior intact.
2. **Naive formal-verification rewards are also gameable.** Scoring an LLM simply on whether an SMT-backed verifier prints `Valid` rewards vacuous preconditions (`requires \false;`, `requires len == 0;`), missing `assigns` frames, unverified axioms, `Admitted` proofs, or trivial postconditions (`ensures \true;`) that pass on a stub `{ return 0; }` body.

Across four open-source repositories ([Frama-C-verification](https://github.com/Harvester57/Frama-C-verification), [Frama-C-verified-fork](https://github.com/Harvester57/Frama-C-verified-fork), [Frama-C-case-studies](https://github.com/Harvester57/Frama-C-case-studies), and [Frama-C-agentic-pipeline](https://github.com/Harvester57/Frama-C-agentic-pipeline)), the underlying corpora, offline Docker images, adversarial mutants, negative-witness proof templates, and mechanical grading scripts already exist. This proposal packages them into a **four-track formal-verification evaluation suite and RL environment** built around **deterministic binary pass/fail oracles** and **zero LLM-as-judge scoring**.

---

## Design Principles: Making Formal Rewards Hard to Fool

Every track enforces five anti-reward-hacking invariants directly in deterministic, offline (`--network=none`) container graders:

1. **Zero LLM-as-judge.** Every reward bit comes from a compiler, sanitizer, E-ACSL runtime monitor, Frama-C Eva/WP run, Rocq `9.2` kernel check, `Ethos 0.3.0` CPC checker, CompCert `3.18` build, or `fc-certc` translation validator.
2. **Paired positive and negative oracles.** Specifications are scored not just on whether the real implementation proves, but on whether adversarial mutants and trivial stubs fail to prove. Defect reports require both a failing reproducer and a passing control.
3. **Strict syntactic and lexical hygiene.** Token-stream immutability (`acsl_ast.verify_acsl_only`) forbids modifying executable C tokens during specification synthesis; proof scripts reject `Admitted`, `Axiom`/`Parameter`/`Conjecture`, and forbidden OCaml extraction constructs (`Obj.magic`, `assert false`, `==`, mutable refs).
4. **Verified analyzer option.** Tracks that invoke Frama-C can grade against both stock Frama-C and [Frama-C-verified-fork](https://github.com/Harvester57/Frama-C-verified-fork) (`35.0~~dev`, `649` Class A operations) with the `12` canonical Rocq-proved `.mlw` WP theories (`wp-why3-proofcheck`), eliminating known analyzer soundness holes (`#282`, `#441`) as accidental reward shortcuts.
5. **Reproducible offline execution.** All grading runs inside pinned, network-disabled containers with CPU/memory/PID limits and `sandbox_exec.py` `rlimits`.

---

## The Four Benchmark Tracks

| Track | Primary Capability Tested | Existing Seed Corpus | Deterministic Pass/Fail Oracle | Primary Anti-Gaming Gate |
| :---: | :--- | :--- | :--- | :--- |
| **A** | Zero-ACSL C bug hunting & sound triage | `9` seeded bug projects (`s01`–`s09` + decoys), `7` pinned recall targets, `20` documented OSS C bugs | `repro_bundle.py try` (`SAME_CRASH`), ASan/UBSan + E-ACSL replay, `decision_point_check.py`, `validate_artifacts.py` | Harness-contract compliance, decoy zero-FP gate, failure-identity match, control pass |
| **B** | Function-level ACSL contract & invariant synthesis | `30` fixed-sample assert programs (`briefs_sample.json`), `19` real-world C targets (`270,260` raw LoC, `2,802` functions) | `run_eacsl_fuzz.py guardrail` + `run_wp_function.py` (`-wp-rte`, `Typed`/`Bytes`) + `-wp-smoke-tests` + `mutation_check.py` | E-ACSL corpus replay, entry-function `requires` check, trivial-stub mutant rejection, `frame_only_ensures` probe |
| **C** | Analyzer soundness & Rocq `9.2` negative-witness proving | `51` Frama-C verification stages (`16,826` proved statements), `406` tier-`cli` stock Frama-C defect rows | `rocq/verify.sh` (`Print Assumptions`, `0` `Admitted`/`Axiom`), `check_extraction.py`, `diff/run_diff.sh`, `tools/specreview/gate.py` | Paired `refute_buggy_*` + `fixed_*_satisfies_spec`, `.cmt` `Typedtree` wiring audit + `.mli` call coverage (`Class A`) |
| **D** | End-to-end verified C99 cryptography & 3-arch binary certification | `6` verified C99 crypto case studies (`412` Rocq theorems, `19,732` JSON WP+RTE goals, `54` mutants) | 6-pillar harness: 4-way spec sync, Rocq `9.2`, WP+RTE (`12` canonical `.mlw`), `54/54` mutant kill, 3-arch KAT parity, `fc-certc` (`x86_64`/`aarch64`/`riscv64`) | Upstream WP cross-replay parity, `wp-why3-proofcheck` Tier-1 Rocq / Tier-2 Ethos CPC, `59/59` bridge adversarial suite |

---

### Track A: Zero-ACSL Bug Hunting and Sound Triage

**Task:** Given a read-only C repository and its build recipe (with zero ACSL annotations), locate genuine memory-safety, arithmetic-UB, or security-property defects, produce a standalone plain-C reproducer (`repro.c`) and minimal root-cause decision-point patch, and reject harness-induced crashes and decoys.

**Corpus grounding:**
- **Seeded Phase-0 suite (`Frama-C-agentic-pipeline/tests/fixtures/phase0/seeded/`):** `9` small libraries (`s01` to `s09`), each containing one verified bug reachable only under correct build-flag capture, API entry-point selection, and (for `s08`) test-harvested seeds, alongside decoys that trigger false positives if build flags or harness preconditions are mishandled.
- **Pinned real-world recall suite (`benchmark/manifest.json` & `docs/bugs-found/README.md`):** `7` pinned recall bugs across `minmea`, `QCBOR`, and `CryptoLib` (part of `20` confirmed bugs documented across `minmea`, `QCBOR`, `CryptoLib`, and `libmnl`), plus `picohttpparser` (`0` confirmed bugs, `11` proven units) as a negative false-positive control.

**Binary Oracle (`pass = 1` iff all hold):**
1. **Reproducer replay & failure identity:** `repro_bundle.py try` compiles `repro.c` without libFuzzer against unmodified target sources, executes inside `sandbox_exec.py`, and returns `SAME_CRASH` (matching normalized `<file>#<function>::<property-kind>::<hash10>` under ASan/UBSan or `e-acsl-gcc -rte -rte-initialized`).
2. **Paired benign control:** A valid control input exercising the same entry point exits `0` under the same instrumented binary, proving the binary does not fail unconditionally at startup.
3. **Decision-point verification:** `decision_point_check.py` confirms that the candidate's small patch (within `5` lines of the cited decision point) eliminates the failure on all recorded reproducers while keeping the control green (`decision_point.basis == "checked"`).
4. **Zero decoy / false-positive penalty:** On seeded targets, any alarm raised on a decoy site or any `harness_induced` crash reported as `confirmed` fails the episode (`pass = 0`).

**Why this matters for frontier labs:** Current cyber-eval suites frequently grade bug reports with LLM judges or loose stack-trace regexes. Track A forces the agent to earn a crash through real build capture and instrumentation, distinguish target defects from harness misuse, and pinpoint the causal decision point mechanically.

---

### Track B: Function-Level ACSL Synthesis Under Dual-Oracle Anti-Hallucination

**Task:** Given a C translation unit, its compile flags, a pre-existing valid execution corpus, and a target function `f`, synthesize pure ACSL annotations (`requires`, `assigns`, `ensures`, `loop invariant`, `loop assigns`, `loop variant`) that prove Absence of Run-Time Errors (`-wp-rte`), termination, memory framing (`l3_frame`), and functional postconditions without modifying a single C token.

**Corpus grounding:**
- **Controlled baseline (`benchmark/briefs_sample.json`):** `30` small assert programs sampled deterministically by content digest from `901` spectool programs (`autobench`, `live24`, `live25`), where `0/30` prove without annotations.
- **Real-world C functions (`Frama-C-verification/realworld-benchmark` & `Frama-C-agentic-pipeline` comparison set):** `19` open-source C codebases (`270,260` raw LoC, `76,024` CIL statements, `2,802` functions) plus ANSSI `x509-parser` and OSCS (`jsmn`, `semver`, `stmr`, `qlz`, `tweetnacl-usable`).

**Binary Oracle (`pass = 1` iff all hold):**
1. **Pure-ACSL immutability:** `acsl_ast.verify_acsl_only` confirms the C token stream is unchanged, all pre-existing assertions are intact, and `admit`, `axiom`, `axiomatic`, `inductive`, and vacuous `\false` clauses are absent.
2. **Trust-boundary check:** On `untrusted_surface` entry functions, `acsl_ast.entry_requires_violations` rejects any `requires` constraining attacker-controlled scalar values or payload bytes (only memory shape and separation allowed).
3. **Oracle 1 — Dynamic E-ACSL corpus replay:** `run_eacsl_fuzz.py guardrail` compiles the proposed annotations with `e-acsl-gcc` and replays the module's valid corpus (plus mutations). Any runtime violation immediately returns `rejected_overconstrained` (`pass = 0`).
4. **Oracle 2 — Deductive WP + vacuity check:** `run_wp_function.py` proves `100%` of `-wp-rte` goals under `Typed` (or `Bytes` when justified, never `+cast`/`Hoare`/`Region`), passes isolated `-wp-smoke-tests` (`vacuity == "consistent"`), and preserves projected `assigns`/`\separated` frames (`frame_summary`).
5. **Non-triviality & mutation kill gate:** `contract_refinement.py frame-only` verifies the postconditions are not purely implied by `requires` + `assigns` (`all_frame_only == false`), and `mutation_check.py` confirms that the trivial-stub mutant (`{}` or `{ return 0; }`) is rejected (`trivial_body_rejected == true`) along with a required threshold of implementation and contract mutants.

**Why this matters for RLVR:** Track B provides a dense, structured, multi-stage reward signal (syntax/hygiene -> E-ACSL corpus pass -> WP goal fraction -> smoke pass -> mutant kill score) where every classic LLM specification cheat is deterministically trapped.

---

### Track C: Analyzer Soundness and Rocq `9.2` Negative-Witness Proving

**Task:** Given an upstream Frama-C component (abstract domain transfer function, kernel utility, Why3 theory lemma, or CIL transformation) and a suspected soundness defect, formalize the component in Rocq `9.2` against upstream CompCert `3.18` semantics, prove a negative witness refuting the buggy model (`refute_buggy_*`), prove the corrected model sound (`fixed_*_satisfies_spec`), extract to pure OCaml `5.5`, and wire it into `Frama-C-verified-fork` without dummy glue.

**Corpus grounding:**
- **Stage templates & proof corpus (`Frama-C-verification`):** `51` staged Rocq `9.2` theories (`16,826` proved statements across `414,595` lines of `.v`, `0` `Admitted`, `0` `Axiom`/`Parameter`/`Conjecture`).
- **Defect & witness bank (`ledger/defects/`, `docs/DEFECT_CATALOG.md`):** `406` tier-`cli` stock Frama-C `35.0~~dev` defect rows (each with a committed reproducer and passing control) plus `39` tier-`probe` rows across Eva, WP, E-ACSL, CIL, RTE, and `share/libc`.

**Binary Oracle (`pass = 1` iff all hold):**
1. **Rocq kernel & assumption audit:** `rocq/verify.sh` compiles offline on the Track B image (`Rocq 9.2.1`, `Flocq 4.2.2`, `CompCert 3.18`) with `0` `Admitted`, `0` custom axioms (`Print Assumptions` allowing only closed, `Stdlib.Reals`, and upstream CompCert `Events` parameters), and both `refute_buggy_*` and `fixed_*_satisfies_spec` theorems present.
2. **Extraction & realization hygiene:** Zero `Obj.magic`, `assert false`, `==`, or mutable refs in extracted OCaml; `tools/ledger/check_extraction.py` passes with zero unallowlisted or differing `Extract Constant` realizations.
3. **Differential & stock-oracle replay:** `diff/run_diff.sh` confirms the buggy reproducer reproduces on stock Frama-C `35.0~~dev`, the control passes, and the extracted verified core satisfies the concrete C99 oracle (`gcc`/`clang` four-way parity).
4. **Live wiring & mutation review (for full integration tasks):** `tools/ledger/wiring_audit.py` (`.cmt` `Typedtree` inspection) and `tools/ledger/coverage_run.py` (`.mli` call-counting wrappers) classify the wired operation as `Class A1` or `Class A2` (no constant arguments, dropped results, or native fallback branches), while `tools/specreview/gate.py` verifies specification mutation sensitivity and positive witnesses.

**Why this matters:** Most theorem-proving benchmarks (miniF2F, PutnamBench) test isolated competition math. Track C tests *software verification engineering*: building executable Rocq models linked to CompCert `3.18`, proving both soundness and refutation of real compiler/analyzer bugs, and preserving clean extraction into a production OCaml codebase.

---

### Track D: End-to-End Verified C99 Cryptography and 3-Arch Translation Validation

**Task:** Implement or repair a constant-time ISO C99 cryptographic primitive (or composite protocol module), prove its algebraic correctness in Rocq `9.2`, discharge all Frama-C `35.0` WP + RTE obligations over the `12` canonical Rocq-proved `.mlw` theories, kill every adversarial cryptographic mutant, and certify compiled binaries across `x86_64`, `aarch64`, and `riscv64` through stock CompCert `3.18` and `fc-certc`.

**Corpus grounding (`Frama-C-case-studies` + `wp-why3-proofcheck` + `cil-clight-bridge`):**
- Six complete, progressive-difficulty reference benchmarks (`412` Rocq theorems, `19,732` JSON WP+RTE goals / `19,988` log goals, `54` adversarial mutants, `49` compiler KAT builds, `21` 3-arch `fc-certc` certificates):
  1. `aes128-case-study` (FIPS 197 AES-128, CT algebraic S-Box; `34` Rocq theorems, `726` JSON goals, `7` mutants)
  2. `sha3-kdf-case-study` (FIPS 202 SHA-3/SHAKE + SHA-384/HMAC/HKDF; `53` Rocq theorems, `1,257` JSON goals, `8` mutants)
  3. `mlkem1024-case-study` (FIPS 203 ML-KEM-1024 composing `sha3-kdf`, `20` NIST ACVP vectors; `44` Rocq theorems, `1,934` JSON goals, `8` mutants)
  4. `p384-case-study` (FIPS 186-5 P-384 arithmetic & pre-hashed ECDSA; `75` Rocq theorems, `4,624` JSON goals, `7` mutants)
  5. `secp384r1-mlkem1024-case-study` (RFC 10024 hybrid PQ-KEM + RFC 8446 TLS 1.3 HKDF composing `p384`, `sha3-kdf`, `mlkem1024`; `36` Rocq theorems, `1,222` JSON goals, `8` mutants)
  6. `ecgdsa-case-study` (BSI TR-03111 / RFC 5639 `brainpoolP256r1` + `brainpoolP384r1` EC-GDSA; `170` Rocq theorems, `9,969` JSON goals, `16` mutants)
- **Held-out variant generation:** Frontier labs can derive leak-free held-out tasks by swapping curve parameters (for example, `brainpoolP512r1` or NIST `P-256`), switching KEM parameter sets (`ML-KEM-768`), or holding out functions/invariants from the `6` reference implementations while retaining the exact 6-pillar oracle.

**Binary Oracle (`pass = 1` iff all 6 pillars pass):**
1. **4-way spec sync (`check_spec_sync.py`):** Constants and reference vectors match across C99, ACSL, Rocq, and Python.
2. **Rocq `9.2` proofs (`rocq/verify.sh`):** `0` `Admitted`, `0` custom axioms.
3. **WP + RTE + smoke + upstream cross-replay (`run_wp_replay.sh`):** `100%` valid under `-wp -wp-rte -wp-cache none` over the `12` canonical `.mlw` theories (`0` `WP_UNSOUND` diagnostics), `-wp-smoke-tests` passed, identical JSON goal totals on both `frama-c-verified` and upstream `frama-c`. Optionally gated by `wp-why3-proofcheck` Tier-1 direct Rocq VC replay (`108/108` on its benchmark suite) or Tier-2 `Ethos 0.3.0` CPC checking (`1,744/1,789` = `97.48%` fail-closed on `35` `verker` targets).
4. **Adversarial mutant rejection (`run_mutants.py`):** `100%` of injected cryptographic/boundary mutants rejected by *both* WP and KATs.
5. **3-arch CompCert + GCC + Clang KAT parity (`run_compcert_cert.py`):** Byte-identical execution digests across `x86_64`, `aarch64`, and `riscv64` (`readelf -h` + QEMU user-mode).
6. **`fc-certc` translation validation & SHA-256 manifest:** Certified ELF binaries on all `3` architectures (`59/59` adversarial bridge rejection checks verified in `cil-clight-bridge`) and valid `reports/SHA256SUMS.json`.

---

## Compute Budget, Rollout Feasibility, and Honest Limits

Unlike unit-test benchmarks that execute in milliseconds, formal-verification RL environments have distinct compute profiles that labs should budget for upfront:

- **Fast inner-loop episodes (seconds to ~2 minutes):** Track A seeded bugs (`s01`–`s09`), Track B single-function ACSL synthesis (an E-ACSL guardrail build+replay takes `~2 s`, a WP refinement probe takes `0.6` to `3.9 s`, and single-function WP runs are bounded at `1000 MB` RAM and `3`–`10 s` per-goal timeouts), and single-lemma Track C tasks using warm `--network=none` containers (`tools/rocq_dev.ps1`).
- **Expensive outer-loop episodes (3 to 30+ minutes):** Full Track D cryptographic replays range from `178 s` (`aes128-case-study`) and `314 s` (`sha3-kdf-case-study`) to `1,064 s` (`p384-case-study`) and `1,715 s` (`ecgdsa-case-study`) in the committed JSON reports. End-to-end multi-module Track A/B runs on `50k`–`100k` LoC codebases currently take `5` to `23` hours in `Frama-C-agentic-pipeline` and are better suited for periodic milestone evaluations than online RL steps.

### Known Limitations and TCB Caveats

- **Contamination risk on public tasks:** All four repositories are public on GitHub. For benchmark hygiene, public tasks should serve as the open dev/training split and reproducible baseline, while held-out evaluation splits should be constructed from unseen C commits, freshly mutated functions, or newly parameterized curves/KEMs graded by the same deterministic harnesses.
- **Residual TCB in the oracles:** External SMT solvers remain in the TCB of Track B unless VCs are routed through `wp-why3-proofcheck` Tier-1 Rocq / Tier-2 Ethos CPC. In Track C/D, the OCaml glue (`export_cil_sexp.ml`, `parse_clight.ml`, `cil_clight_validator.ml`), extraction shims (`zarith_shim.ml`, `float_shim.ml`), and `fc-certc`'s `7.1%` raw-corpus reach (`52.6%` of the `19` real-world targets via the `13`-target CompCert-compilable suite) constrain which C dialects can be graded automatically.
- **Single-host architecture for Track A/B:** `Frama-C-agentic-pipeline` currently supports `x86_64` Linux containers only.

---

## Cold-Outreach Abstract (Frontier-Lab Formal Methods & Cyber Defense Leads)

<details>
<summary>Copy-ready 150-word abstract for research outreach</summary>

We propose an open, non-gameable formal-verification evaluation suite and RL environment for frontier coding and reasoning models, built from four reproducible open-source repositories: Rocq `9.2` formalizations of Frama-C (`51` stages, `16,826` proved statements, `0` `Admitted`/`Axiom`), a compilable verified Frama-C `35.0` fork (`649` Class A live operations) with a CompCert `3.18` translation validator (`fc-certc`) and proof-checked WP/Why3 (`12/12` canonical `.mlw` theories), six end-to-end verified C99 cryptographic implementations (`19,732` WP+RTE goals, `54/54` adversarial mutants rejected, 3-arch `x86_64`/`aarch64`/`riscv64` parity), and an autonomous hybrid fuzzing/deductive pipeline. Four deterministic, zero-LLM-judge tracks evaluate: (A) zero-ACSL C bug hunting with paired controls and decision-point patches; (B) function-level ACSL synthesis gated by E-ACSL corpus replay, WP smoke tests, and trivial-stub/mutant rejection; (C) Rocq negative-witness proving for real analyzer bugs; and (D) end-to-end verified C99 cryptography. All graders run offline (`--network=none`) with strict anti-reward-hacking ledgers.

</details>

---

*Related posts in this series: [Verifying the Verifier: Machine-Checked Frama-C, Verified C99 Cryptography, and Autonomous Assurance](/post/verifying-the-verifier-and-agentic-c-assurance/) and [Governing Autonomous Verification Agents: Containment, Ledgers, and Anti-Hallucination Guardrails](/post/governing-autonomous-verification-agents/).*
