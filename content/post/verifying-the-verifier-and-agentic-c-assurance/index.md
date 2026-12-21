---
title: "Verifying the Verifier: Machine-Checked Frama-C, Verified C99 Cryptography, and Autonomous Assurance"
subtitle: "From Rocq 9.2 models and a CompCert 3.18 translation validator to six formally verified C99 cryptographic case studies and an isolated multi-agent verification pipeline."
summary: "A technical overview of a four-repository 2026 effort spanning formal verification of Frama-C in Rocq 9.2, a directly compilable verified Frama-C 35.0 fork, six end-to-end verified C99 cryptographic implementations, and an autonomous hybrid fuzzing and deductive verification pipeline—reported strictly from committed ledgers and JSON reports."
date: 2026-12-19T18:00:00Z
draft: true
authors:
  - me
tags:
  - Formal Verification
  - Frama-C
  - Rocq
  - CompCert
  - Cryptography
  - Agentic Security
  - Static Analysis
categories:
  - Formal Methods
  - Security Engineering
featured: true
---

Autonomous coding and vulnerability-discovery agents are changing the economics of auditing C codebases. An agent can already scan a repository, synthesize a crash harness, and propose a patch in minutes. What remains brittle is the verification oracle sitting behind the agent. Heuristic scanners miss subtle undefined behavior, compiler sanitizers only check executed paths, and an LLM asked to "prove" or "patch" a C function without a rigorous verifier can trivially satisfy weak checks through over-constrained preconditions, silent dead-code assumptions, or plausible-looking prose.

Static analyzers and deductive verifiers like [Frama-C](https://frama-c.com/) (Eva, WP, RTE, E-ACSL, MetAcsl) are the natural oracles for high-assurance C engineering. Yet when an autonomous loop treats an analyzer's `Valid` verdict as ground truth—both to certify production code and to score agent trajectories—a defect inside the analyzer itself becomes a silent soundness hole across every downstream proof.

Over 2026, I built four interlocking open-source repositories to attack this problem from both ends:

1. **[Frama-C-verification](https://github.com/Harvester57/Frama-C-verification)**: Rocq `9.2` formal models of Frama-C components (`51` stages), negative witnesses, direct upstream CompCert `3.18` bridges, the `fc-certc` translation validator, `wp-why3-proofcheck`, and a `19`-target real-world C benchmark.
2. **[Frama-C-verified-fork](https://github.com/Harvester57/Frama-C-verified-fork)**: A directly compilable fork of Frama-C `35.0~~dev` (`verified-main`, upstream base `861727a356`) wiring `52` extracted OCaml modules, `8` opt-in `verified-*` Eva domains, and `fc-certc` into reproducible Docker images.
3. **[Frama-C-case-studies](https://github.com/Harvester57/Frama-C-case-studies)**: Six end-to-end formally verified ISO C99 cryptographic implementations proved with closed, zero-axiom ACSL, Rocq `9.2`, Frama-C WP + RTE over `12` canonical Rocq-proved `.mlw` theories, adversarial mutant suites, CompCert `3.18` 3-architecture parity, and `fc-certc`.
4. **[Frama-C-agentic-pipeline](https://github.com/Harvester57/Frama-C-agentic-pipeline)**: A container-isolated multi-agent verification and hybrid fuzzing pipeline combining `bear` build capture, ASan/UBSan + E-ACSL dynamic triage, Eva abstract interpretation, a dependency-driven WP prover swarm, Dual-Oracle anti-hallucination guardrails, adversarial breakers, and six MetAcsl security layers.

Every quantitative claim in this post is taken directly from committed ledgers and JSON certification reports across these four repositories as of `2026-12-19`. Earlier prose counts withdrawn at tag `baseline-2026-12` in `Frama-C-verification` are intentionally excluded, and every section states what is mechanically established versus what remains inside the Trusted Computing Base (TCB).

---

## 1. The Problem: Unverified Oracles Under AI-Accelerated Auditing

When human auditors use a static analyzer, they implicitly act as a secondary sanity check: they notice when an analyzer unexpectedly drops an alarm or when a proof discharges suspiciously fast. Autonomous verification loops remove that friction. Three failure modes appear immediately in practice:

- **Vacuous satisfaction in deductive verification.** In classical logic, `False ==> P` is valid. An LLM tasked with discharging Frama-C WP proof obligations will routinely invent overly restrictive `requires` clauses (`requires len == 0;`) or exploit unmodeled callee contracts to reach `100% Valid` while leaving real buffer overflows untouched.
- **Silent analyzer unsoundness.** Even with perfect contracts, Frama-C's own abstract domains, kernel utilities, CIL transformations, libc specifications, and Why3 background theories are large hand-written OCaml and WhyML codebases. While exercising Frama-C through both autonomous verification runs and formalization work, we encountered concrete soundness bugs across integer intervals, floating-point bounds, offsetmaps, Why3 theories (`membytes_{le,be}.mlw`, `cfloat.mlw`), RTE alarm generation, and `share/libc` contracts.
- **Semantic gap between analyzer and binary.** Proving a C source file free of undefined behavior under Frama-C's CIL AST does not guarantee that the downstream compiler interprets the same preprocessed source identically or preserves that UB-freedom through code generation.

Addressing these gaps requires three layers: formally verifying the analyzer and its compiler bridge (Layer 1), demonstrating end-to-end certification on non-trivial C99 cryptography (Layer 2), and building an autonomous verification harness around strict mechanical oracles rather than LLM self-grading (Layer 3).

---

## 2. Layer 1: Formally Verifying Frama-C (`Frama-C-verification` and `Frama-C-verified-fork`)

### Four-Layer Verification Architecture

Every stage in [Harvester57/Frama-C-verification](https://github.com/Harvester57/Frama-C-verification) follows a four-layer methodology on a unified Track B stack (`Rocq 9.2.1`, `rocq-stdlib 9.2.0`, `Flocq 4.2.2`, upstream `coq-compcert 3.18`, `OCaml 5.5.2`, `Zarith 1.14`, `GCC 14.2.0`, `Clang 19.1.7`):

```text
  [1. Formal Domain Proofs]      wf (invariants) + gamma (concretization soundness)
              |                  proved offline in Rocq 9.2
              v
  [2. Negative Witnesses]        Model upstream Frama-C bug in Rocq and prove
              |                  refute_buggy_* alongside fixed_*_satisfies_spec
              v
  [3. CompCert 3.18 C99 Bridge]  Link abstract theorems directly to upstream CompCert 3.18
              |                  Integers / Floats / Values / Memory / Cop / ClightBigstep
              v
  [4. Extraction + Live Diff     Extract to pure OCaml 5.5 + audited shims ->
      + C99 gcc/clang Oracle]    compare against stock Frama-C and 4-way gcc/clang C99 runs
```

1. **Concretization-based soundness (`wf` + `gamma`).** Each stage defines well-formedness invariants and concretization relations over abstract states and proves its operations sound against them. Stage `Ival_core` was initially proved twice—in Cameleer/Why3 (Track A) and Rocq (Track B)—before the repository standardized on Rocq Track B.
2. **Formal negative witnesses.** Wherever a stage documents an upstream Frama-C defect, it encodes the reported upstream behavior in Rocq and proves that the buggy model cannot satisfy the specification (`refute_buggy_*`), paired with a theorem that the corrected model satisfies it (`fixed_*_satisfies_spec`). This guards against vacuous specifications that would accept broken implementations.
3. **Direct upstream CompCert `3.18` bridges.** Rather than maintaining hand-written mirrors of C99 semantics, proofs import upstream `coq-compcert.3.18` modules (`Integers`, `Floats`, `Values`, `Memdata`, `Memory`, `Cop`, `Clight`, `ClightBigstep`) directly.
4. **Pure OCaml `5.5` extraction and differential oracles.** Each stage's offline `verify.sh` and host test suite reject `Obj.magic`, `assert false`, physical equality (`==`), and mutable references in extracted OCaml. Differential harnesses then compare extracted behavior against stock Frama-C `35.0~~dev (Bromine)` and four-way `gcc`/`clang` C99 executions.

### Ledger-Verified Metrics

After a December 2026 audit (`baseline-2026-12`) exposed divergence between hand-written README totals and what committed artifacts actually proved, `Frama-C-verification` adopted a deterministic evidence ledger (`tools/ledger/build_ledger.py`, `tools/ledger/render_docs.py`). No headline figure enters the repository's documentation unless recomputed from committed files or relayed from a named JSON report.

| Metric | Verified Value | Scope and Source |
| :--- | :--- | :--- |
| **Verified stages** | `51` stages (`4` pillars) | `ledger/stages.toml`; `51/51` proof scripts and `51/51` differential scripts passed offline replay (`ledger/replay.json`) |
| **Proved statements** | `16,826` (`9,432` Theorems, `7,361` Lemmas, `33` Corollaries/Examples/Remarks) | Computed across `532` `.v` files (`414,595` lines) in `ledger/summary.json`; `1,834` (`10.9%`) have no quantifier/binder heuristic |
| **Proof hygiene** | `0` `Admitted`, `0` `Axiom`/`Parameter`/`Conjecture` | Stage `.v` sources (`ledger/summary.json`). Relayed `Print Assumptions`: `9,626` audited (`8,106` closed, `1,317` `Stdlib.Reals`-only, `203` `Stdlib.Reals` + CompCert `Events`, `0` unexpected) |
| **Exported extraction roots** | `2,875` (`2,393` stage operations + `482` upstream/buggy models) | Parsed from `Extraction` commands in `rocq/Extract.v` (`ledger/summary.json`) |
| **Live use inside verified fork** | `649` Class A (`440` `A1` + `209` `A2`), `171` Class B, `1,432` Class C, `0` Class D, `141` unclassified constants | Measured `2026-12-19` via `.mli` call-counting wrappers (`ledger/live_coverage.json`) and OCaml `.cmt` `Typedtree` audit (`ledger/wiring_audit.json`); ratchet `passing` against watermark `403` (`1` active waiver) |
| **Tracked defects & ledger grading** | `463` catalog rows citing `460` distinct GitHub issues (`456` open, `179` labelled `soundness`, snapshot `2026-12-18`) | Across `491` defect-ledger rows: `406` tier `cli` (ledger ran reproducer + control on stock Frama-C `35.0~~dev` and met committed checks — the only tier counted as confirmed), `39` tier `probe`, `46` no tier (`docs/DEFECT_CATALOG.md`) |
| **Verified fork footprint** | `52` extracted OCaml modules in `14` directories; `23` patch layers (`97` patch files) modifying `392` upstream files; `8` opt-in `verified-*` Eva domains | `verified/VERIFIED_MANIFEST.json` (`142` manifest files: `104` extracted, `17` shims, `14` adapters, `7` `fc-certc` files; `0` unapplied layer patches) |

The Class `A1`/`A2`/`B`/`C`/`D` taxonomy is worth highlighting because it prevents a common formal-verification failure mode: extracting code into a repository without proving that the host application actually executes it on live data. Using OCaml `compiler-libs` (`Cmt_format.read_cmt` over `1,033` typed trees) paired with generated `.mli` call-counting wrappers exercised by the fork's assessment and upstream test suites, the ledger distinguishes:

- **Class A1 (`440` ops):** Called by default-configuration analyses on live data, with zero flagged call sites and no native fallback branch bypassing the extracted result.
- **Class A2 (`209` ops):** Same bar inside opt-in `-eva-domains verified-*` domains (`verified-sign`, `verified-equality`, `verified-symbolic-locs`, `verified-taint`, `verified-octagon`, `verified-gauges`, `verified-bitwise`, `verified-multidim`).
- **Class B (`171` ops):** Called by analyses alongside hand-written logic or fallback branches.
- **Class C (`1,432` ops):** Not invoked across the module interface in the measured suites (or belonging to stages not linked into the fork), backed by stage differential tests only.

### Bridging Frama-C to Stock CompCert `3.18` (`fc-certc`) and Proof-Checked WP (`wp-why3-proofcheck`)

Two companion components close the remaining gaps at the back end of the verification stack:

- **CompCert `3.18` Translation Validator (`fc-certc`, `cil-clight-bridge/`):** Connects `frama-c-verified` to stock CompCert `3.18` (`x86_64`, `aarch64`, `riscv64`, zero CompCert forks) via `CilClightBridge_core` (`473` theorems and `1,299` lemmas, `0` `Admitted`, `0` custom axioms). It combines a Rocq-proved `Clight -> CFG` lowering (`CertifiedEvaLower*.v`) with `CertifiedEvaRelChecker`, cross-TU identifier bijection checks, a `54`-entry typed extern-spec table, and fail-closed OCaml glue (`export_cil_sexp.ml`, `parse_clight.ml`, `cil_clight_validator.ml`). In `cil-clight-bridge/reports/certc_report.json`: `5/5` showcase modules (`30/30` functions), `3/3` real-world modules (`29/29` functions), `2/2` multi-TU modules (`25/25` functions), `12/12` cross-architecture matrix builds, and `59/59` adversarial rejection cases passed. Honest corpus reach (`certc_corpus_rate.json`) is much narrower than curated suites: `46/645` (`7.1%`, `34` `CertifiedEva`) overall across upstream `ptests` and `realworld-benchmark`, `46/626` (`7.3%`, or `15.4%` of `299` preprocess-clean files) on `ptests`, `0/19` raw `realworld-benchmark` targets (`147` TUs, `2` timeouts), `10/13` on the CompCert-compilable real-world subset (`52.6%` of `19`), and `49/98` CompCert-eligible TUs in `--compile-only` mode (`48/81` upstream library TUs).
- **Proof-Checked WP / Why3 Certification (`wp-why3-proofcheck/`):** Standard Frama-C WP trusts `12` Why3 background theory files (`frama_c_wp/*.mlw`, `1,102` obligations: `170` axioms, `930` lemmas, `2` goals) and black-box SMT solver `Valid` verdicts. `wp-why3-proofcheck` realizes all `12/12` `.mlw` theories in Rocq `9.2` (`1,291` `Print Assumptions`-audited statements: `1,229` closed, `62` `Stdlib.Reals`-only, `0` `Admitted`, catching soundness bugs `#282` in `membytes_{le,be}.mlw` and `#441` in `cfloat.mlw`), enforces a SHA-256 and AST drift gate, and replays WP VCs either directly in the Rocq `9.2.1` kernel (Tier 1, zero SMT trust) or via `CVC5 1.5.0` CPC proofs checked by `Ethos 0.3.0` (Tier 2, rejecting `:rule trust` fail-closed). On its `19`-benchmark suite (`wp_proofcheck_report.json`): `19/19` certified, `108/108` emitted VCs replayed directly in Rocq (`0` SMT fallbacks, `0` uncertified), and `8/8` adversarial negative cases rejected. On the external `35`-target Linux `verker` stress suite (`verker_stress_report.json`): `1,744/1,789` (`97.48%`) emitted VCs certified fail-closed (`202` Tier-1 Rocq + `1,542` Tier-2 Ethos CPC, `45` uncertified).

### Real-World C Benchmark (19 Codebases, 270,260 Raw LoC)

To measure whether verified extracted cores remain practical on real C code, `realworld-benchmark` compares vanilla Frama-C `35.0~~dev` (`e9c3c961da`) against `frama-c-verified` (`3239f88e20`, Unified v5 + Stage B/C `Hptmap_core`) across `19` open-source targets spanning `440` to `52,650` LoC (`oscs_*`, `musl`, `tweetnacl`, `mbedtls_core`, `freertos_kernel`, `sqlite_core_50k`) in `68` paired runs (`8` skipped; `realworld_bench_v5_stagec_report.json`):

| Profile | Completed Pairs | Median Wall Ratio (Verified / Vanilla) | Median Peak RSS Ratio | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `core-eva-rte` | `19 / 19` | `0.9595x` (`~0.96x`) | `1.0638x` | `0` new failures; deterministic memory overhead flat across LoC buckets |
| `wp-and-slicing` | `8 / 11` (`3` both failed identically) | `0.9682x` | `1.0627x` | Identical WP/PDG outcomes on all `8` valid targets |
| `full-domains-eva-no-multidim` | `17 / 19` (`2` verified timeouts) | `1.3471x` | `1.1392x` | Migrating domains onto `Hptmap_core` eliminated the v4 `32,789 MiB` OOM on `oscs_microstrain` (`53.9s`, `569 MiB`) |
| `full-domains-eva` | `13 / 19` (`6` verified timeouts) | `1.9549x` | `1.1183x` | `sqlite_core_50k` (`52,650` LoC) dropped from `179.3s` / `5,103 MiB` in v4 to `11.5s` / `303 MiB` |

Across the `68` paired runs, `34` pairs show flips in the soundness direction (`919` flips) and `19` show reverse-direction flips (`632` flips); `8` runs failed on verified where vanilla succeeded (all `8` are timeouts in multi-domain Eva profiles, `0` OOMs). Note that the ledger relays the raw flip counts without mechanically classifying every flip; per-pair manual triage lives in `realworld-benchmark/SOUNDNESS_TRIAGE.md`.

---

## 3. Layer 2: End-to-End Verified C99 Cryptography (`Frama-C-case-studies`)

A verified analyzer and translation validator should prove something harder than synthetic unit tests. [Harvester57/Frama-C-case-studies](https://github.com/Harvester57/Frama-C-case-studies) applies the stack to **six complete ISO C99 cryptographic implementations** under a uniform **six-pillar offline certification pipeline**:

1. **Specification Traceability & 4-Way Sync:** Pins upstream reference specifications and test vectors (NSA Foundation Cryptol, NIST ACVP, BSI TR-03111 / RFC 5639, RFC 10024 / RFC 8446) in `reference/*_MANIFEST.json` and checks constants and reference evaluators across C99, ACSL, Rocq, and Python.
2. **Rocq `9.2` Mathematical Proofs:** Proves algebraic properties (finite fields, elliptic curve group laws, Keccak sponge, lattice arithmetic, cipher round structure) and negative witnesses with `0` `Admitted` and `0` custom axioms.
3. **Closed ACSL + Frama-C `35.0` WP + RTE Replay:** Verifies all C translation units under `-wp -wp-rte -wp-cache none` with all `12` canonical Rocq-proved `.mlw` theories overlaid, fail-closed `WP_UNSOUND` diagnostic gating, an isolated `-wp-smoke-tests` vacuity pass, and exact goal-count parity across both `frama-c-verified` and upstream `frama-c`.
4. **Adversarial Mutant Rejection:** Injects targeted cryptographic and boundary bugs (dropped reductions, wrong round constants, off-by-one bounds, broken implicit rejection) and requires every mutant to be rejected by both WP and the Known Answer Test (KAT) suite.
5. **CompCert `3.18` + GCC + Clang 3-Architecture Parity:** Compiles and executes KAT harnesses across `x86_64`, `aarch64`, and `riscv64` (`ccomp`, `ccomp-aarch64`, `ccomp-riscv64`, `gcc`, `clang` + QEMU user-mode + `readelf -h`) and asserts byte-identical output digests.
6. **`fc-certc` Translation Validation & SHA-256 Binding:** Certifies compiled binaries through `CilClightBridge_core` across all three architectures and binds every source, script, certificate, and JSON report in `reports/SHA256SUMS.json`.

Every count below comes directly from the committed `reports/*_case_study_report.json` and `reports/wp_upstream_cross_replay_report.json` files:

| Case Study | Standard & Cryptographic Scope | Rocq Theorems (`Admitted`) | WP + RTE Goals (JSON / Log) | Upstream WP Cross-Replay | Mutants Rejected (WP / KAT) | KAT Builds (`ccomp`/`gcc`/`clang`) | `fc-certc` 3-Arch Certs |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`aes128-case-study`** | NIST FIPS 197 AES-128 (encrypt, decrypt, CT algebraic S-Box; NSA Foundation `spark-v1.0`) | `34` (`0`) | `726 / 726` (`744 / 744`) | `726 / 726` | `7 / 7` (`7 / 7`) | `7 / 7` | `3 / 3` |
| **`p384-case-study`** | NIST FIPS 186-5 P-384 arithmetic & pre-hashed ECDSA | `75` (`0`) | `4,624 / 4,624` (`4,668 / 4,668`) | `4,624 / 4,624` | `7 / 7` (`7 / 7`) | `7 / 7` | `3 / 3` |
| **`sha3-kdf-case-study`** | NIST FIPS 202 SHA-3/SHAKE, FIPS 180-4 SHA-384, HMAC-SHA-384 & HKDF-SHA-384 | `53` (`0`) | `1,257 / 1,257` (`1,295 / 1,295`) | `1,257 / 1,257` | `8 / 8` (`8 / 8`) | `7 / 7` | `3 / 3` |
| **`mlkem1024-case-study`** | NIST FIPS 203 ML-KEM-1024 (composing `sha3-kdf` Keccak sponge; `20` NIST ACVP vectors) | `44` (`0`) | `1,934 / 1,934` (`1,984 / 1,984`) | `1,934 / 1,934` | `8 / 8` (`8 / 8`) | `7 / 7` | `3 / 3` |
| **`ecgdsa-case-study`** | BSI TR-03111 / RFC 5639 `brainpoolP256r1` + `brainpoolP384r1` EC-GDSA (general-`a` Jacobian/RCB CT curves) | `170` (`0`) | `9,969 / 9,969` (`10,053 / 10,053`) | `9,969 / 9,969` | `16 / 16` (`16 / 16`) | `14 / 14` | `6 / 6` |
| **`secp384r1-mlkem1024-case-study`** | RFC 10024 `SecP384r1MLKEM1024` (`0x11ED`) + RFC 8446 TLS 1.3 HKDF-SHA-384 (`0x1302`), composing `p384`, `sha3-kdf`, `mlkem1024` | `36` (`0`) | `1,222 / 1,222` (`1,244 / 1,244`) | `1,222 / 1,222` | `8 / 8` (`8 / 8`) | `7 / 7` | `3 / 3` |
| **Total (6 case studies)** | **Symmetric, ECC, Hash/KDF, Post-Quantum KEM, Hybrid PQ-TLS** | **`412` (`0`)** | **`19,732 / 19,732` (`19,988 / 19,988`)** | **`19,732 / 19,732`** | **`54 / 54` (`54 / 54`)** | **`49 / 49`** | **`21 / 21`** |

Two details matter for practitioners reviewing these numbers. First, `secp384r1-mlkem1024-case-study` is compositional: it links the verified `p384`, `sha3-kdf`, and `mlkem1024` C99 implementations into a post-quantum hybrid key exchange plus TLS 1.3 key schedule rather than starting from an isolated toy stub. Second, all `54/54` adversarial mutants fail both WP and KATs, and all `6/6` isolated `-wp-smoke-tests` passes succeed, directly demonstrating that the ACSL contracts are neither vacuous nor trivially satisfiable.

---

## 4. Layer 3: Autonomous Verification & Hybrid Fuzzing (`Frama-C-agentic-pipeline`)

Formal case studies prove what is possible on clean, newly written C99. Auditing legacy open-source C repositories—with messy build systems, incomplete headers, and zero existing annotations—requires automation. [Harvester57/Frama-C-agentic-pipeline](https://github.com/Harvester57/Frama-C-agentic-pipeline) orchestrates Frama-C `34.0 (Selenium)` (`RTE`, `Eva`, `WP`, `E-ACSL`, `MetAcsl`), `Alt-Ergo`/`Z3`/`CVC5`, and Clang LibFuzzer across five deterministic phases (Phases `0` to `4`) inside hardened, network-isolated containers (`--network none`, `--cap-drop ALL`, target mounted read-only at `/target`, inner resource caps via `scripts/sandbox_exec.py`).

### Pipeline Architecture (Phases 0 to 4)

- **Phase 0 (`/framac-slice`):** Captures the target's real build under `bear` inside a separate build image (`framac-build`), parses each link unit into a Frama-C call graph (falling back to GCC `-fcallgraph-info` on unparseable units), maps trust boundaries from exports, `THREAT_MODEL.md`, and optional CodeQL taint, harvests API seeds from the target's own test suite, generates MetAcsl security properties and dual Eva/LibFuzzer harnesses, and seeds `coverage-ledger.json` (`function x obligation class`).
- **Phase 1 (`/framac-fuzz` — Explore/Judge split):** Runs a standalone harness smoke gate (`harness_smoke.py`) to quarantine broken harness cases before fuzzing. LibFuzzer then explores at native speed under ASan/UBSan, after which an E-ACSL judge (`-rte -rte-initialized` plus MetAcsl when enabled) replays seeds, imported corpora, explorer crashes, and a stratified corpus sample to catch intra-struct overflows, uninitialized reads, and security-property violations.
- **Phase 2 (`/framac-eva`):** Runs module-level abstract interpretation from each harness's `eva_main()` using a fixed tuning ladder and case-level sharding (`eva_shards.py`) to discharge the majority of RTE checks without hand-written loop invariants.
- **Crash Verification Gate:** Before WP runs on any function, every fuzz/Eva candidate is triaged by a fresh Crash Verifier subagent that replays the witness in the sandbox and audits the harness against documented preconditions. Root-cause siblings serialize one representative first, and a Verifier Circuit Breaker pauses fanout and opens harness repair when `>= 2` and `>= 2/3` of completed verdicts in a module are `harness_induced`. Confirmed defects are excluded from WP so provers never waste budget trying to prove broken code.
- **Phase 3 (`/framac-wp` — Prover Swarm, Dual-Oracle Guardrail, and Breakers):** A deterministic scheduler (`wp_scheduler.py`) runs speculative Header Architects alongside dependency-ordered Function Provers. Every proposed ACSL contract must pass **two orthogonal oracles**:
  1. **Oracle 1 (Dynamic E-ACSL Guardrail):** Compiles the proposed `requires`/`ensures`/`loop invariant` checks with `e-acsl-gcc` and replays the module's fuzzer corpus. Any precondition violated by real inputs is immediately rejected as `rejected_overconstrained` and logged as a dead end.
  2. **Oracle 2 (Static WP + Mechanical Checks):** Runs `frama-c -wp -wp-rte` (`Typed` or `Bytes` only; `+cast`/`Hoare`/`Region` are rejected as `unsound_proof`), runs isolated `-wp-smoke-tests`, verifies token-for-token C code immutability (`check-acsl-only`), bans `admit`/`axiom`, and enforces entry-function trust-boundary rules.
  When a prover stalls after `K` retries (`2`/`4`/`6` for `quick`/`standard`/`deep`), a non-blocking Adversarial Breaker subagent synthesizes targeted fuzzer seeds aimed at the unproven goal, and callers can negotiate stronger postconditions from callees through `contract_negotiator.py` (capped at `3` rounds per callee).
- **Six Security Property Layers (MetAcsl + WP/Eva/E-ACSL):** Beyond Layer 1 (AoRTE via `-rte`), the pipeline enforces Layer 2 (termination / anti-DoS via `loop variant` / `decreases`), Layer 3 (memory isolation via projected `assigns`/`\separated` frames and MetAcsl asset writers/readers), Layer 4 (authentication gates, state invariants, and call rules), Layer 5 (output sanitization—no CR/LF in log sinks, literal format strings, initialized output bytes), and Layer 6 (secret wiping on release and no-leak checks, optionally paired with Eva taint).
- **Phase 4 (Audit & Reports):** Runs `wp-sweep` without proof cache, resolves cross-session callee hypotheses and reverse-DAG caller preconditions (`ledger.py audit-hypotheses`), and emits `REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`, `report.sarif`, and `verified_acsl.patch`.

### Real-World Results and Honest Operational Limits

The pipeline has found and confirmed **20 distinct bugs** across evaluated open-source C targets (indexed in `docs/bugs-found/README.md`, with several already fixed upstream): **4** in `minmea`, **9** in `QCBOR` (including `run-5`/`run-6` manual re-assessment), **2** in NASA `CryptoLib` (disclosed as private GitHub security advisories; `CRYPTOLIB-01` fixed on `dev`), **5** in Netfilter `libmnl` (`3` merged upstream), plus **0** bugs and `11` proven units in `picohttpparser`. Exercising Frama-C at this scale also produced `39` filed upstream Frama-C bug reports (`#2793`–`#2831` plus `#2832`, followed by Wave 1 batches through `#2849` / `!139` in `docs/upstream/frama-c/README.md`, with two kernel fixes `#2`/`!63` and `#6`/`!113` already landed on upstream `master`).

At the same time, **complete proof coverage on large real-world C codebases is not yet the usual outcome.** Every supervised run in the current `README.md` status table (`docs/runs/`) ended `incomplete`:

| Target & Run | Profile | Duration & Stopping Point | Measured Outcome |
| :--- | :---: | :--- | :--- |
| `QCBOR v2.0-beta-1` (`run-2`) | `standard` | `22 h 52 min`, `incomplete` (Phase 3 user-capped) | Eva discharged `90.17%` of `9,260` checks across `16` shards; `25` confirmed `low` findings (mostly one root cause), `1` `needs_validation`, `124 / 1,002` units covered under open assumptions |
| `sudo` (`run-1`) | `quick` | `~23 h`, stopped by user (`21 / 25` modules fuzzed) | `25 / 25` modules built (`24` with E-ACSL); `110` fuzz crash fingerprints (sampled ones harness-induced); Eva and WP did not run |
| `nanopb` (`run-1`) | `standard` | `5 h 20 min`, `incomplete` (Phase 3 stopped early) | Eva discharged `96.95%` of `919` checks; `0` confirmed findings, `1` `needs_validation`, `16 / 209` units covered under open assumptions |
| `nginx 1.31.9` (`run-5`) | `standard` | `2 h 49 min`, `incomplete` (stopped in Phase 1) | First nginx run (`1,679` functions, `102,784`-line cluster, no OpenSSL) to pass Phase 0; E-ACSL timed out at `3,600 s`, sanitizer fuzzing hit `55` unverified crash fingerprints before coverage link failed |
| `libmodbus` (`run-1`) | `standard` | `16 h 05 min`, `incomplete` | `87 / 215` units covered (none unconditionally); `35` candidates triaged, `0` upstream-reportable bugs |
| `c-ares` (`run-1`) | `standard` | `21 h 09 min`, `incomplete` (stopped in Phase 3) | `13 / 1,942` units covered; Eva timed out on `4` modules |

Reporting these incomplete runs explicitly is part of the methodology. A verification pipeline that quietly hides timeouts, drops unreached functions, or conflates conditional proofs (`Valid_under_hyp`) with unconditional assurance is worse than no formal method at all.

---

## 5. Limits, Trusted Computing Base, and Roadmap

Formal verification narrows what must be trusted; it does not eliminate trust. Across all four repositories, the main residual TCB boundaries and open limitations are:

1. **Unverified OCaml glue, shims, and adapters.** In `Frama-C-verified-fork`, `392` patched upstream files, `14` hand-written OCaml adapters, `17` shims (`zarith_shim.ml`, `float_shim.ml`, `float_shim_stubs.c` relying on GCC `-frounding-math` and x86-64 `<fenv.h>`), and the unpatched remainder of Frama-C are outside Rocq's proof boundary. In `Frama-C-verification`, `7,808` extraction directives (`199` distinct realizations) replace Rocq terms with OCaml text; `102` integer realizations are checked on a finite probe grid (not proved), `44` float/bit primitives and `49` inductive mappings are hand-reviewed, and `4` placeholders have `0` uses reaching committed extracted OCaml.
2. **Section-scoped assumptions and specification adequacy.** While stage `.v` files contain `0` `Admitted` and `0` `Axiom`/`Parameter`/`Conjecture` commands, `21` `Hypothesis`, `69` `Variable`, and `7` `Context` declarations introduce section-scoped premises that have not yet been audited uniformly. Similarly, `Class A` liveness measures only what the fork's assessment and upstream test suites execute—and `1,432` Class C stage operations remain tested by differential scripts rather than invoked live across their module interfaces in the fork.
3. **External provers and compiler coverage.** Outside Tier-1 direct Rocq VC replay (`wp-why3-proofcheck`), WP relies on external SMT solvers (`Alt-Ergo`, `Z3`, `CVC5`) or Tier-2 `Ethos` CPC checking. Meanwhile, `fc-certc` certifies `52.6%` (`10/13`) of the CompCert-compilable real-world targets (`100%` of the six crypto case studies), but only `7.1%` (`46/645`) of the raw `ptests` + `realworld-benchmark` corpus due to GNU C extensions, inline assembly, and unsupported preprocessor patterns.
4. **Agentic pipeline scalability and threat boundary.** The agentic pipeline currently runs on Frama-C `34.0 (Selenium)` (x86-64 Linux containers only), requires `5` to `23` hours on medium-to-large targets, and treats deliberately hostile target repositories as out of scope because target-controlled binaries share `/framac-run` inside the outer container (mitigated by schema validation and SHA-256 checks, not an inner filesystem namespace).

### Converging the Stack

The next architectural milestone is straightforward: **re-base `Frama-C-agentic-pipeline` onto `Frama-C-verified-fork` (`35.0~~dev`) + `wp-why3-proofcheck` + `fc-certc`.** Today the agentic pipeline still runs stock Frama-C `34.0`, while the verified fork and case-study stack run verified Frama-C `35.0~~dev` with the `12` canonical Rocq-proved `.mlw` theories. Converging them closes the loop so that autonomous coding agents hunt bugs, synthesize ACSL contracts, and certify C99 binaries against a formally verified analyzer—with every metric accounted for by deterministic ledgers.

---

## 6. Reproducibility Appendix

All proof replays, differential checks, case-study certifications, and benchmarks run offline (`--network=none`). On Windows hosts over OneDrive, containers use `docker create` + `docker cp` + `docker start -a` + `docker rm -f` rather than `-v` bind mounts.

- **Frama-C Formal Verification:** [github.com/Harvester57/Frama-C-verification](https://github.com/Harvester57/Frama-C-verification)
  ```powershell
  $env:PYTHONIOENCODING = "utf-8"
  python -m pytest -n auto
  python tools/ledger/build_ledger.py --check
  python tools/ledger/render_docs.py --check
  python tools/ledger/check_extraction.py
  python tools/ledger/ratchet.py --check --base-ref origin/main
  ```
- **Compilable Verified Frama-C Fork & Docker Images:** [github.com/Harvester57/Frama-C-verified-fork](https://github.com/Harvester57/Frama-C-verified-fork)
  ```bash
  # Side-by-side verified vs. official upstream Frama-C containers
  docker run --rm -v "$PWD:/workspace" ghcr.io/harvester57/frama-c-verified-fork:latest \
    frama-c program.c -eva -eva-domains cvalue,verified-equality,verified-taint
  docker run --rm -v "$PWD:/workspace" ghcr.io/harvester57/frama-c-verified-fork:official \
    frama-c program.c -eva -eva-domains cvalue,equality,taint
  ```
- **Six Formally Verified C99 Cryptographic Case Studies:** [github.com/Harvester57/Frama-C-case-studies](https://github.com/Harvester57/Frama-C-case-studies)
  ```powershell
  $env:PYTHONIOENCODING = "utf-8"
  python -m pytest -n auto
  ```
- **Autonomous Hybrid Verification & Fuzzing Pipeline:** [github.com/Harvester57/Frama-C-agentic-pipeline](https://github.com/Harvester57/Frama-C-agentic-pipeline)
  ```bash
  docker build --target framac-analysis -t framac-analysis:latest .
  docker build --target framac-build -t framac-build:latest .
  ./wrappers/framac-docker.sh --target /path/to/c-project --new-run --build-if-missing \
    -- "frama-c -version && python3 /opt/framac-pipeline/scripts/sandbox_exec.py probe && python3 /opt/framac-pipeline/scripts/run_eacsl_fuzz.py selftest"
  ```

For related deep dives in this series, see [An Open Formal-Verification Benchmark and RL Environment for Frontier Models](/post/formal-verification-rl-eval-benchmark/) and [Governing Autonomous Verification Agents: Containment, Ledgers, and Anti-Hallucination Guardrails](/post/governing-autonomous-verification-agents/).
