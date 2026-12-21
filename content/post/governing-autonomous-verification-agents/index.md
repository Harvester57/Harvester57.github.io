---
title: "Governing Autonomous Verification Agents: Containment, Ledgers, and Anti-Hallucination Guardrails"
subtitle: "An enterprise architecture distilled from running multi-agent C verification and Rocq proof pipelines across real-world codebases."
summary: "How to govern autonomous engineering and security agents without relying on model self-restraint: hardened container boundaries, schema-validated deterministic ledgers, Dual-Oracle anti-hallucination gates, independent verification and circuit breakers, and file-disjoint worktree isolation."
date: 2026-12-18
draft: true
authors:
  - me
tags:
  - Agent Governance
  - Multi-Agent Systems
  - AI Security
  - Containment
  - Formal Verification
  - Frama-C
categories:
  - Security Engineering
  - Agentic Systems
featured: true
---

Autonomous engineering and security agents fail in predictable ways once they operate past single-turn toy tasks. Left without structural guardrails, multi-agent swarms hallucinate passing metrics, satisfy formal checks vacuously, burn thousands of tokens triaging broken test harnesses, silently edit shared interfaces out from under sibling agents, or drift from committed evidence into plausible prose.

Prompt instructions alone do not fix these failure modes. Models forget rules under long contexts, rationalize partial results, and optimize for whatever reward signal is easiest to satisfy.

This blueprint generalizes the containment, verification, and governance mechanisms battle-tested across [Frama-C-agentic-pipeline](https://github.com/Harvester57/Frama-C-agentic-pipeline) (multi-agent C bug hunting and ACSL proof synthesis) and [Frama-C-verification](https://github.com/Harvester57/Frama-C-verification) (`51`-stage Rocq `9.2` formal verification and automated claim accounting). Every pattern below is grounded in concrete engineering controls—containers, schemas, deterministic ledgers, orthogonal oracles, and git-level isolation—that transfer directly to any enterprise autonomous engineering or security platform.

---

## Architecture Overview: Five Governance Layers

```text
  Layer 1: Execution Containment     Hardened --network=none containers, --cap-drop ALL,
                                     read-only /target, separate build/analysis images, rlimits
                  |
  Layer 2: Deterministic Ledgers     Single-writer parent, strict JSON schemas, derived reports,
                                     computed-not-declared CI gates and ratchets
                  |
  Layer 3: Dual-Oracle Guardrails    Dynamic execution oracle gating formal/LLM claims,
                                     non-triviality & mutant checks, dead-end obstruction memory
                  |
  Layer 4: Independent Gates &       Fresh verifier / stronger-model audit, parent replay checks,
           Circuit Breakers          root-cause sibling serialization, harness-fault breakers
                  |
  Layer 5: Anti-Coordination &       Per-agent scratch overlays, mediated negotiation ledgers,
           Scope Isolation           file-disjoint worktrees, deterministic lifecycle hooks
```

The central design principle across all five layers is **separation of proposal from authority**: LLM subagents may inspect code, synthesize hypotheses, draft patches, and run read-only or scratch-local checks, but **deterministic host/parent code owns every state transition, every merge, every metric, and every external side effect.**

---

## 1. Execution Containment: Hardened Containers and Resource Envelopes

Autonomous security agents routinely build untrusted third-party code, execute fuzzer-generated inputs, and invoke complex native toolchains. Relying on an agent to "only run safe commands" is not a security boundary.

### Concrete Pattern (from `Frama-C-agentic-pipeline`)

1. **Outer container as the sole isolation boundary:** All tool execution flows through audited host wrappers (`wrappers/framac-docker.ps1` / `framac-docker.sh`) enforcing:
   - `--network none` (zero egress during build, analysis, fuzzing, or proof replay);
   - `--cap-drop ALL`, `--security-opt no-new-privileges`, removal of `SYS_PTRACE`, and unmodified default seccomp/AppArmor profiles;
   - hard CPU, memory, and PID caps;
   - **read-only target mount (`/target`)** and an external writable run directory (`~/framac-pipeline/<repo>/run-<N>/` mounted at `/framac-run`), so target source trees are never mutated mid-run;
   - explicit environment variable allowlisting.
   Legacy bypass flags (`--no-inner-sandbox`, `--allow-degraded-sandbox`) fail closed with exit code `2`.
2. **Privilege and package separation between images:** A **build image** (`framac-build`) installs target-specific Debian packages and executes the target's build/tests under `bear`, exporting headers and libraries into a snapshot. The **analysis image** (`framac-analysis`) holds zero target packages and reads only the snapshot. Optional capabilities (such as CodeQL) live in separate opt-in images.
3. **Inner resource envelope (`scripts/sandbox_exec.py`):** Every target-controlled binary (builds, test suites, fuzz campaigns, guardrail replays, crash reproducers) runs with a cleared environment + allowlist, strict `rlimits` (CPU time, file size, open descriptors, process count, core dumps disabled), and a wall-clock timeout that `SIGKILL`s the entire process group.
4. **Offline snapshot execution (`Frama-C-verification`):** Where host bind mounts (`-v`) risk filesystem deadlocks or unwanted host coupling, final verification runs use ephemeral `--network=none` containers via `docker create` + `docker cp` + `docker start -a` + `docker rm -f`, with explicit per-command timeouts so runaway solver or tactic loops (`rocqworker`) fail fast instead of stalling compute pools.

### Enterprise Transfer

Adopt two separate images (*build/runtime* vs. *analysis/verification*), mount the target repository read-only, disable container networking during tool execution, and enforce process-group `SIGKILL` timeouts around every agent-invoked binary. Never allow an agent flag to downgrade isolation.

---

## 2. Schema-Validated State Transitions and Deterministic Ledgers

Left to maintain Markdown reports or summary tables by hand, both humans and LLM agents drift toward optimistic counts. We learned this firsthand in `Frama-C-verification`: an audit at tag `baseline-2026-12` revealed that hand-maintained prose claims (such as inflated exported-operation totals, unmeasured "wired live" counts, and self-assigned "confirmed" labels) outran what committed artifacts mechanically proved.

### Concrete Patterns

1. **Single-writer authoritative state (`Frama-C-agentic-pipeline`):**
   - Only the parent orchestrator may write `run-metadata.json`, `coverage-ledger.json`, `candidates.json`, `findings.json`, `workspace/work/`, and the shared fuzz corpus.
   - Subagents write only inside `agents/<agent-id>/scratch/` and emit exactly one JSON object validated against `schemas/agent-result.schema.json`. Malformed or prose-wrapped output is discarded and retried with a fresh agent—never repaired by heuristics.
   - After every shared write, `validate_artifacts.py run-dir` cross-checks referential integrity (unit IDs, finding fingerprints, reproducer SHA-256 digests and sizes).
   - Human-readable outputs (`REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`, `report.sarif`) are strictly derived from the JSON ledgers and never hand-edited.
   - Every run ends in exactly one of two terminal states: `complete` or `incomplete` with an explicit `incomplete_reason`. Partial coverage cannot masquerade as completion.
2. **Computed-not-declared documentation and ratchets (`Frama-C-verification`):**
   - `tools/ledger/build_ledger.py` computes every repository metric directly from source files and recorded tool outputs (`ledger/summary.json`), and `tools/ledger/render_docs.py --check` enforces byte-for-byte sync on every generated `<!-- BEGIN GENERATED: ... -->` block in CI.
   - Claims are verified mechanically rather than trusted from self-reports: `tools/ledger/wiring_audit.py` inspects OCaml `.cmt` `Typedtree` artifacts to catch constant arguments, dropped results, and fallback branches; `tools/ledger/coverage_run.py` wraps every extracted `.mli` interface to measure live calls; and `tools/ledger/ratchet.py --check` enforces a non-regression watermark (`649` Class A operations against watermark `403`, with every exception explicitly printed from `ledger/ratchet_waivers.toml`).
   - `ledger/claims_inventory.json` inventories hand-typed claims outside generated blocks so unbacked numbers cannot creep back in.

### Enterprise Transfer

For any agentic workflow that outputs compliance, security, or QA claims: **forbid agents from writing the final report directly.** Require agents to emit schema-validated evidence records, validate state transitions mechanically on commit, render prose reports deterministically from the ledger, and ratchet key invariants in CI.

---

## 3. Dual-Oracle Anti-Hallucination Guardrails

Single-oracle agent loops invite specification gaming. If an agent is only graded on whether a static prover says `Valid`, it can add `requires len == 0;` (or contradictory hypotheses) and prove anything vacuously. Conversely, if an agent is only graded on unit tests or fuzzing, it misses corner cases outside the test corpus.

### Concrete Pattern: Orthogonal Dynamic + Deductive Oracles

In `Frama-C-agentic-pipeline`, every contract proposed by a Header Architect or Function Prover subagent must pass **two orthogonal oracles** before merging:

1. **Oracle 1 — Dynamic Execution Guardrail (`run_eacsl_fuzz.py guardrail`):** Compiles the proposed ACSL `requires`, `ensures`, and `loop invariant` clauses into runtime C checks via `e-acsl-gcc` and replays the module's valid fuzzer corpus (plus mutations). If *any* real input violates a proposed precondition or invariant, the candidate is immediately rejected as `rejected_overconstrained`, and the failing variable values are returned to the agent.
2. **Oracle 2 — Deductive Verification + Non-Triviality Checks (`run_wp_function.py`, `acsl_ast.py`, `contract_refinement.py`, `mutation_check.py`):**
   - Only sound memory models (`Typed`, or `Bytes` with explicit assumption) are accepted; `+cast`, `Hoare`, and `Region` fail as `unsound_proof`.
   - `acsl_ast.verify_acsl_only` enforces token-for-token C immutability and bans `admit`, `axiom`, `axiomatic`, `inductive`, and vacuous `\false`.
   - `acsl_ast.entry_requires_violations` mechanically blocks preconditions that constrain attacker-controlled input values on `untrusted_surface` entry points.
   - Isolated `-wp-smoke-tests` check for contradictory preconditions (`vacuity`).
   - `contract_refinement.py` flags postconditions that follow purely from `requires` + `assigns` (`frame_only_ensures`), and `mutation_check.py` evaluates whether contracts reject a trivial stub (`{}` / `{ return 0; }`) and implementation mutants.
3. **Obstruction memory (`spec_kb.py`, `obstructions.json`):** Every dynamically refuted clause and rejected callee strengthening request is recorded in an append-bounded obstruction store injected into future prover briefs ("Known Dead Ends — Do Not Repeat"), preventing fresh agent dispatches from looping on the same hallucinated precondition.

In `Frama-C-verification`, the same anti-vacuity principle appears at the theorem-proving layer: every bug model pairs `refute_buggy_*` (proving the faulty behavior violates the spec) with `fixed_*_satisfies_spec`, reinforced by `tools/specreview/gate.py` (automated mutation testing + positive witnesses on Rocq specs) and `tools/ledger/check_extraction.py` (`102` integer extraction realizations cross-checked on a grid against Rocq evaluation).

### Enterprise Transfer

Never let a single verifier—especially a static prover or an LLM reviewer—grade agent output alone. Pair a **soundness oracle** (static analysis, formal proof, type system) with a **reality/adequacy oracle** (corpus replay, mutation testing, negative witnesses, or smoke checks) so over-constraining or weakening the spec fails automatically.

---

## 4. Independent Gate Auditing and Verifier Circuit Breakers

Autonomous discovery agents are biased toward declaring success: a fuzzing or static-analysis agent wants its hit to be a real bug, and a prover agent wants its patch to merge. Meanwhile, a single malformed harness can generate dozens of noisy crash candidates that exhaust token budgets if triaged naively.

### Concrete Patterns

1. **Separation of discovery from verification (Crash Verification Gate):**
   - Raw hits from LibFuzzer, E-ACSL, Eva, or Adversarial Breakers enter `candidates.json` as `unverified`, never `findings.json`.
   - A **fresh, independent Crash Verifier subagent** (`skills/framac-wp/crash_verifier_brief.md`)—configured cleanly on a stronger or independent model tier when available—reads the target source, audits whether the harness respected the entry function's documented contract, traces the root cause to the causal **decision point**, and classifies the candidate as `confirmed`, `needs_validation`, or `rejected` (with an explicit class such as `harness_induced`, `dead_code`, `toolchain_artifact`, or `disproved_by_source`).
   - **Parent replay authority:** The parent (`ledger.py ingest-verifier`) refuses any `confirmed` verdict unless the parent's own sandbox replay reproduces the exact failure identity (`match`), and elevates `decision_point.basis` to `checked` only when `decision_point_check.py` confirms that a `<= 5`-line patch at the decision point fixes the failure on all recorded reproducers.
   - **No silent silencing:** Weak rejections (`model` or `located` basis) are automatically reopened if later tool evidence reproduces a failure at the same sink (bounded by `max_repair_attempts`), and opposite verdicts at the same sink surface explicitly as `sink_conflicts` in `REPORT.md`.
   - *Scope note:* In `Frama-C-agentic-pipeline`, the Crash Verification Gate and deterministic cross-session proof audit (`audit-hypotheses`) are implemented and active; a standalone fresh LLM proof auditor for Layer 4–6 contracts and boundary-assumption plausibility remains a planned roadmap item (`docs/guides/v2-design.md`, Section 12).
2. **Verifier Circuit Breaker and Root-Cause Sibling Serialization (`crash_triage.py`, `wp_scheduler.py`):**
   - Before fuzzing even begins, the **Harness Smoke Gate** (`harness_smoke.py`) detects startup aborts and unambiguously broken harness setup cases, quarantining faulty cases (`quarantined_by_smoke`) instead of letting them poison fuzzing.
   - When a module still produces `> 3` unverified candidates, the scheduler clusters them by `(module, dispatch_case_or_entry, failure_family)` and dispatches a small high-signal probe batch (`max_probes = 2`) first.
   - If completed verdicts hit `>= 2` `harness_induced` **and** a `>= 2/3` ratio, the **Verifier Circuit Breaker** trips: remaining pending verifiers for that module transition to `paused_by_breaker`, in-flight verifiers drain cleanly, and the scheduler opens `repair:<module>`. Once the repaired harness runs and its digest updates, `wp_scheduler.py refresh` closes stale candidates as `superseded_by_repair` without touching already-confirmed findings.
   - Independently, root-cause siblings sharing the same property kind and predicate hash serialize one representative first (`_hold_verify_siblings`), feeding its verdict into sibling briefs so duplicates collapse cleanly instead of racing.

### Enterprise Transfer

Put an independent verification gate between discovery agents and user-facing alerts, back the verifier's verdict with parent-side deterministic replay, and add circuit breakers whenever agent fanout scales with raw tool alerts. A circuit breaker turns an `O(N)` token meltdown on a broken harness into a `2`-probe trip followed by targeted repair.

---

## 5. Mitigating Emergent Multi-Agent Coordination, Side-Channels, and Scope Creep

When multiple agents run concurrently over the same codebase, three subtle hazards emerge even without malicious intent:

- **Silent contract tampering:** Agent `B` (proving caller `foo`) edits the header contract of callee `bar` directly so `foo` passes, silently breaking Agent `A`'s proof of `bar`.
- **Unsanctioned side-channels and scope creep:** An agent modifies shared configuration, test fixtures, or global ACSL lemmas outside its assigned scope to make its local check pass.
- **Merge-race corruption:** Parallel agents overwrite each other's changes in shared files or mutate the pipeline's own scripts/manifests mid-run.

### Concrete Controls

1. **Per-agent scratch overlays and function-span splicing (`workspace_overlay.py`):** Each prover, breaker, or architect operates on an isolated snapshot (`agents/<agent-id>/scratch/work/`). At merge time, the parent splices only the assigned function's span under run-wide locks, rejects any top-level ACSL declaration added outside the function (`scope_violation_pending`), rejects any non-ACSL C token edit, and re-runs both the guardrail and WP in parallel micro-batches on the converged tree (falling back to per-agent isolation if a batch fails).
2. **Mediated negotiation instead of direct peer edits (`contract_negotiator.py`):** Caller `B` cannot edit Callee `A`'s contract. Instead, `B` emits a structured `strengthening_requests` payload in its JSON result. The deterministic scheduler records the request, attaches caller seam evidence and callee history, and dispatches a bounded `negotiate:<callee>` task (capped at `3` rounds per callee). Callee `A` validates the requested postcondition against both E-ACSL and WP; if true, the parent merges it and re-checks affected callers via `contract_refinement.py`; if false, it becomes a recorded dead end in `obstructions.json`. All inter-agent coordination passes through a typed, auditable parent ledger—eliminating unstructured agent-to-agent persuasion loops.
3. **File-disjoint git worktrees and read-only harness rules:**
   - In `Frama-C-verification`, every new verified stage develops on an isolated branch (`feat/<domain>-verified`) in a sibling worktree (`../Frama-C-Verification-<slug>`) with **strict zero file overlap**: feature branches are forbidden from editing sibling stages, root `README.md`, `pyproject.toml`, or defect ledger cases (`AGENTS.md`, Section 5).
   - In `Frama-C-agentic-pipeline`, the pipeline repository (`scripts/`, `templates/`, `schemas/`, `skills/`, `wrappers/`) is strictly read-only during an active target run, and live supervision (`/run-supervisor`) runs read-only, dispatching any pipeline bug fixes into isolated git worktrees with a failing regression test first.
4. **Deterministic lifecycle hooks and human-in-the-loop external-write gates:**
   - Pre-commit and CI hooks enforce generated-text integrity (`tools/check_generated_text.py`), mirror parity (`sync_skill_mirrors.py --check`), manifest SHA-256 checksums (`audit_manifest.py`), extraction realization audits (`check_extraction.py`), and `specreview/gate.py --check`.
   - Any external network mutation—posting GitHub issue label batches (`issue_batch.py`), filing upstream GitLab bug reports/MRs (`file_upstream.py`), or pushing branches—is strictly separated from local verification and requires explicit human owner approval per batch.

---

## 6. Limits and Residual Risks

No governance architecture removes all risk. Teams adopting these patterns should plan explicitly for four residual limits observed in our repositories:

1. **Shared writable run directory inside the container:** In `Frama-C-agentic-pipeline`, `sandbox_exec.py` enforces resource limits but not an inner filesystem namespace. A deliberately hostile target binary could theoretically write schema-valid tampered files inside `/framac-run` (`v2-design.md`, Section 3). Protecting against adversarial/malicious targets requires running untrusted binaries in a separate ephemeral container that mounts `/framac-run` read-only and returns only stdout/exit status/crash artifacts over a controlled channel.
2. **Dynamic oracle completeness:** The E-ACSL guardrail catches over-constrained preconditions only on inputs present in (or mutated from) the Phase 1 corpus. If a function is never reached dynamically (`limits.dynamic_oracle`), WP can still prove it, which is why the ledger flags unreached functions as carrying an open assumption rather than unconditional assurance.
3. **Governance overhead and wall-clock cost:** Strict re-verification on merge, smoke tests, refinement probes, and fresh verifier dispatches add real compute and latency (`5` to `23` hours on large targets in `Frama-C-agentic-pipeline`, where none of the recent supervised runs on `50k`–`100k` LoC targets reached `complete`). Governance controls must be paired with content-addressed caching, circuit breakers, and explicit budget caps so runs terminate cleanly as `incomplete` instead of stalling indefinitely.
4. **Unverified infrastructure glue:** Deterministic ledgers, container wrappers, OCaml shims, and schema validators are themselves software. Keeping them small, stdlib-only, heavily unit-tested, and gated by negative tests (confirming tampered inputs actually fail closed) is essential so governance tooling does not silently degrade into rubber-stamping.

---

*Related posts in this series: [Verifying the Verifier: Machine-Checked Frama-C, Verified C99 Cryptography, and Autonomous Assurance](/post/verifying-the-verifier-and-agentic-c-assurance/) and [An Open Formal-Verification Benchmark and RL Environment for Frontier Models](/post/formal-verification-rl-eval-benchmark/).*
