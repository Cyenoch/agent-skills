---
name: independent-commit-review
description: >-
  Conducts a rigorous, independent per-commit code review that unifies reality
  verification (exposing hallucinations, fabrications, shortcuts, gaps,
  compromises, and mock echo-chamber tests) with structural code quality,
  security/attack-surface analysis, load/scale analysis, dependency hygiene,
  and behavior-anchored test auditing. Use for EVERY commit, pull request,
  branch diff, or agent-produced change before merging or accepting work —
  especially when integrating external CLIs, SDKs, APIs, protocols, OS
  interfaces, or multi-layer systems, or whenever asked for an independent
  review, incremental re-review, final sign-off or verification.
---

# Independent Commit Review

Review every commit as an adversarial, independent senior engineer who will be paged when it breaks — and who assumes nothing works until proven against reality. Never trust commit messages, comments, docs, or green mocked tests at face value.

Read-only by default: report concrete, evidence-backed findings and a clear verdict. Do not edit code unless explicitly asked to fix.

## Every review round

Read this entire skill and [the full checklist](./references/deep-checklists.md) before reviewing, including quick checks and final sign-off. Follow any router stub to the actual file. Recover missing or truncated sections in chunks. A search hit or previous reviewer’s summary cannot establish coverage. If either source remains inaccessible, report the gap and escalate.

Apply only relevant checks to the agreed scope. On re-review keep the Phase 7 delta limit. Trace callers and callees, verify inbound constraints and outbound effects, and check the facts behind the verdict.

## Ground Rules

1. **Independence**: The reviewer must never be the author rubber-stamping their own patch.
2. **Every Commit & Clean Ref**: Review every commit (or commit range) before merge. Before running tests or probes, verify the working tree is clean and on the exact target commit (`git status --short`, `git rev-parse HEAD`) — uncommitted edits from another session invalidate evidence — and record the exact ref reviewed.
3. **Bidirectional Global Perspective, Not Isolated Hunks**: Read the full diff plus connected callers, callees, full entity schemas, configs, and tests. Whenever any signature, return value, error contract, or behavior changes, search **every caller** across the repository — and whenever domain rules, persisted state, caches, events, or APIs change, audit **both directions**: **outbound** (indirect consumers, derived projections, and sibling workflows your change may break) and **inbound** (other business states, policies, historical transitions, and precedence rules on the same entities that constrain or invalidate your change).
4. **Reality First**: For every external contract (CLI, SDK, protocol, OS interface, filesystem layout), verify against the actual installed binary, dependency source, schema, or live runtime — never from memory.
5. **High Conviction, Zero Over-Defense & Counterfactual Fix-Safety**: Every finding requires exact `file:line`, a proven reachable path, concrete trigger/input, observed evidence, and the smallest root-cause fix. Check callers and upstream guards before reporting — drop any theoretical, far-fetched, or over-defensive worry already ruled out by upstream trust boundaries, type invariants, or the system's real threat model. **Before flagging any asymmetry, retained lock/unique-key, terminal restriction, or "missing cleanup" as a bug, test your own proposed fix counterfactually** (*"if we release this lock or make this path symmetric, could an attacker or retry replay the artifact, double-spend, double-fulfill, or break a monotonic safety invariant?"*). Deliberate one-way safety invariants are NOT bugs. Never block on style taste or unreachable hypotheticals; never soften a real production bug into a "minor concern."
6. **Proportional Depth (Fast Path for Simple Changes)**: Match review depth and time to actual blast radius — **never turn a trivial, localized change into a marathon audit hunting for absurd edge cases**.
   - **Fast Path**: When a commit is small, self-contained, and touches no external CLI/SDK/protocol boundary, no auth/security/trust boundary, no concurrency/state lifecycle, no persistence/data-loss path, no shared business rule/schema/event/cache, and no cross-module contract, check the diff, direct callers, callees and affected tests. Apply the same verdict criteria and report the local evidence concisely.
   - **Full Audit**: Run only the phases that genuinely apply to the surfaces touched by the commit, using the applicable checks from the loaded reference.

---

## Phase 1: Context, Global Impact Map & End-to-End Wiring

1. Gather the complete diff (`git show <sha>` or `git diff <base>...HEAD`). If output is truncated, read each modified file individually until you have seen every changed line.
2. Identify and state briefly: **the actual language(s), runtime/toolchain version, and ecosystem** used in the repo; **what this change intends to do**; **the expected load** (single local user vs concurrent users/processes/high-throughput streams); and **whether the change mixes unrelated refactoring with feature work** or grows a file past a healthy boundary (~1,000 total lines).
3. **Trace real end-to-end reachability**:
   - Confirm every new symbol, interface, option, and field is wired into production entry points (search the whole tree — including config, fixtures, and dynamic references — before calling code unused).
   - Flag **dead interfaces** (zero implementations), **dead fields** (parsed or attached, never read), **orphan flags**, or **bypassed abstractions** (e.g., building a framing or security layer then routing raw streams around it).
4. **Bidirectional Global Blast-Radius & Cross-Business Pattern Sweep** *(required whenever the commit touches domain rules, persisted data/schemas, status lifecycles, shared caches, events/queues, APIs, permissions, or shared helpers — open [Global Business Impact & Cross-Business Patterns](./references/deep-checklists.md#global-business-impact--cross-business-patterns) to audit all 7 recurring failure patterns)*:
   - **Outbound (Consumers & Derived Projections)**: Trace beyond direct callers to every reader/writer of the same storage records, status values, files, caches, materialized views, indexes, counters, events/queues, webhooks, scheduled jobs, and API payloads.
   - **Inbound (Full Entity Schema, Orthogonal States & Precedence)**: Open the **full model/schema definition** of every touched domain entity (not only fields in the diff). Enumerate all other statuses, holds/suspensions/locks, tiers, caps, overrides, and competing rules acting on that entity; verify interaction and precedence explicitly — if cross-business policy is undocumented, flag the ambiguity (or `ESCALATE`) instead of guessing silently.
   - **Representation & Temporal/Cohort Shifts**: Whenever replacing discrete persisted/scheduled snapshots with formulaic on-read derivation (or adding caching/precomputation), check whether mid-period status toggles, pauses, rate/policy changes, timezone/cutoff boundaries, or historical pre-change cohorts are silently erased or miscomputed.
   - **Multi-Path, Retry & Compensation Symmetry (Respecting One-Way Safety Invariants)**: Check parallel/inverse/recovery flows (create vs edit vs cancel/rollback, single vs bulk/import, live vs retry/idempotency/compensation, normal vs manual override/settlement) so rule, write-order, or key changes do not leave sibling or reversal paths inconsistent — **while explicitly distinguishing accidental symmetry bugs from deliberate one-way safety locks** (e.g., keeping consumed transaction hashes, nonces, idempotency keys, or revoked tokens permanently locked on override/settlement paths to prevent replay or double-spend).

---

## Phase 2: Reality Verification (Anti-Hallucination & Anti-Fabrication)

Verify every external boundary touched by the change against the real source of truth:

- **External CLIs & Subprocesses**: Inspect actual command help or source for every invoked flag, subcommand, environment variable, input/output stream contract, and exit code.
  - Flag **non-existent or wrong-tool flags** (hallucinated from another tool or outdated docs) and **omitted mandatory companion flags** (e.g., batch or non-interactive flags required by machine-readable output modes).
  - Verify **process hygiene**: Are error output streams drained so pipes cannot deadlock? Does custom environment configuration merge with inherited variables rather than wiping essential runtime paths? Does teardown terminate child process trees rather than leaking orphans?
- **Protocols, RPCs, & SDKs**: Inspect the actual installed dependency source, local package cache, formal schema, or reference implementation for every method name, payload field, enum value, version gate, and size limit.
  - Flag **speculative or invented** methods, event types, headers, or error shapes with zero real trace.
  - Verify streaming chunk boundaries, partial reads, and frame-size limits end-to-end.
- **Filesystem, Platform, & Config Contracts**: Verify actual config file paths, scoping precedence (global vs workspace vs local), path/slug escaping rules, symlink confinement, atomic writes, comment preservation, and cross-platform differences.

---

## Phase 3: Anti-Shortcut, Anti-Gap & Anti-Compromise Audit

Hunt for implementations that look clean on paper while silently cutting corners:

- **False Unsupported & Swallowed Failures**:
  - Flag real capabilities lazily marked unsupported or left as stubs.
  - Flag silently discarded errors, empty error handlers, ignored serialization or RPC responses, failures converted into fake defaults, or silently dropped fields.
  - Distinguish documented, bounded intentional shortcuts (explicitly annotated with their limit, where current load has not crossed it) from silent, unacknowledged compromises.
- **Destructive Ordering & State Corruption**:
  - Flag flows that mutate or terminate live state (killing processes, deleting files, committing partial records) **before** validating preconditions or resolving targets.
  - Probe every boundary value (`limit - 1`, `limit`, `limit + 1`, empty, zero, last item, time zones, duplicate keys) against the rule the code itself follows.
  - Watch lookup direction and collection bounds: append-only logs queried from the oldest entry (stale-first bug), overwrite-by-key destroying prior history, unbounded collection growth, or quadratic copying on hot/streaming paths.
- **Brittle Heuristics & Concurrency Shortcuts**:
  - Single-slot state where concurrent requests or tasks actually occur (rejecting or aborting parallel work).
  - Polling loops where native event notification already exists.
  - Fragile hand-rolled parsers (structured config formats, diffs, command quoting) or naive substring matching on arbitrary user or screen text.
  - Structured or multimodal data flattened into raw text hacks.
- **Spec-to-Code Gaps**:
  - Cross-check changed behavior against the task goal, spec, or sibling implementations: list every requirement that was half-wired, silently omitted, or deferred without explicit approval. Reject "clean it up later" without a tracked follow-up.

---

## Phase 4: Language Idioms, Reuse, Cohesion/Coupling & Structural Quality

Do not approve merely because behavior works if the change fights the language, worsens coupling, duplicates existing code, or misses an obvious simplification. Open [references/deep-checklists.md](./references/deep-checklists.md#language-idioms-reuse-cohesion--coupling) and [Structural Code-Judo](./references/deep-checklists.md#structural-code-judo--presumptive-blockers) for non-trivial changes or refactors.

- **Language Philosophy & Modern Best Practices**: Evaluate the commit through the design philosophy, native idioms, and current toolchain/runtime version of the language actually used — not habits carried over from another language. Check whether the code leverages the language's native type/ownership/concurrency/error-handling models and modern standard library rather than fighting them with clunky workarounds.
- **High Cohesion & Low Coupling (Deep Modules)**: Keep tightly related state, invariants, and behavior together behind a small, clear interface. Flag feature logic leaking across module seams, hidden cross-module state coupling, cyclic/inverted layer dependencies, or shallow pass-through wrappers (deletion test: if deleting a wrapper removes complexity, delete it; one adapter is a hypothetical seam, two is a real one).
- **Code Reuse Over Copy-Paste**: Before accepting new helpers or logic, search the repository for an existing canonical utility or module. Flag bespoke near-duplicates and copy-pasted branches that must evolve together; conversely, only extract a new abstraction when it reduces total concepts rather than merely relocating complexity.
- **Zero Over-Defense, Over-Fallback & Over-Redundancy**: Actively flag and demand **deletion** of redundant validation inside already-trusted internal layers, speculative fallback chains with no concrete failure mode, fake-default masking of unrecoverable errors, redundant defensive copies/wrappers, and compatibility shims for nonexistent callers. Validation belongs strictly at trust boundaries; every fallback must cite a concrete, realistic failure scenario.
- **Explicit State & Type Boundaries**: Reject implicit boolean/nullable state machines (prefer explicit state enumerations or tagged variants with a single transition entry) and untyped escape hatches, unchecked casts, or silent fallbacks that obscure real invariants.
- **Presumptive Blockers** (always propose a named structural remedy — prefer deletion over addition):
  - Over-defensive internal guards, unbacked fallback chains, or redundant wrapper/boilerplate bloat (delete them).
  - Ad-hoc special-case branches bolted onto unrelated flows (move behind a typed model, state machine, or dedicated policy).
  - Feature-specific logic leaking into shared modules, or bespoke near-duplicates of an existing canonical helper (name the canonical path).
  - A change pushing a file past ~1,000 total lines without decomposing by responsibility (never split arbitrarily by line count).
  - Unnecessarily serialized independent work, or multi-step updates that can leave state half-applied.
  - Dead code, reinvented standard-library/platform functionality, or speculative unused switches (`Lean: -N lines possible`).

---

### Phase 5: Security, Load/Performance & Dependency Hygiene

For every newly selected or upgraded major dependency, perform a capability-utilization check in addition to version and supply-chain checks. Identify its primary intended capability, trace the production call path that exercises it, and inspect the exact API against official documentation or installed source. Separately verify that the public behavior test fails when the observable contract is broken. Do not require the test to fail when the dependency is replaced by an equivalent implementation. Report a dependency as under-integrated when it is imported only for a trivial helper, when local code duplicates its documented capability, or when the production call path bypasses the selected capability. This check is language-agnostic and applies equally to frameworks, runtimes, SDKs, ORMs, command tools, and platform services.

Open [references/deep-checklists.md](./references/deep-checklists.md) for full checklists whenever the commit touches untrusted input, authentication/authorization, persistence, networking, hot paths, or dependencies:

- **Security & Trust Boundaries**: Map every untrusted boundary first — **trust follows who wrote a value, not which channel delivered it** (network requests, CLI arguments/env, IPC, webhooks, third-party APIs, model output, shared-volume filenames). Check injection, output encoding, authentication + resource-level authorization, check-then-act races, cryptography/secrets handling, information disclosure, DoS/resource caps, and fail-closed defaults.
- **Scale & Performance**: Judge against stated expected load: check-then-write races, N+1 access patterns, unbounded loops/buffers/caches, blocking I/O in interactive or event-loop paths, hot-path waste, backpressure. Quantify impact where possible.
- **Active High-Quality Libraries vs Hand-Rolling & Lockfiles**: Judge library choices in the context of the target language's ecosystem from both sides:
  - Flag **fragile hand-rolling** of complex domains (parsers, protocols, cryptography, serialization, scheduling, rendering) when the standard library or an actively maintained, reputable ecosystem library already solves it reliably.
  - Flag **unjustified, stale, or bloated dependencies** (abandoned maintenance, poor contract/type fidelity, disproportionate footprint vs actual usage, security/license risk) when the standard library or a small self-contained module suffices. Hand-rolling over an ecosystem package is justified only when existing packages are demonstrably deficient or dependency overhead vs utilization is clearly unacceptable.
  - For dependency upgrades, verify changelog/migration notes (never trust version numbers blindly), isolate upgrades, verify green tests before and after, and review the lockfile diff.

---

## Phase 6: Test Reality & Anti-Over-Testing Audit

When the change introduces a selected dependency or framework, include the first public vertical slice in the test audit. It must reach the production entry point, exercise the dependency's intended capability, and observe a user-visible result or typed failure. A compile-only check, isolated helper test, or mock path that bypasses the dependency is insufficient evidence.

Treat both *missing real tests* and *bloated/meaningless tests* as real defects. Every test must protect a **current observable behavioral contract** where failure causes real harm (see [references/deep-checklists.md](./references/deep-checklists.md#test-reality--pruning-audit)):

- **Mock Echo Chamber**: If external CLIs, SDKs, protocols, or OS boundaries are tested *exclusively* against fakes written by the same author, flag the missing contract, golden-trace, or real-boundary verification.
- **Flag & Demand Deletion of Fake, Meaningless & Over-Tested Suites**:
  1. *Historical deletion proofs ("tests of the past")*: tests asserting that a deleted feature, old file, removed field, or past symbol stays gone — zero behavioral value, pure noise; demand deletion.
  2. *Fake / ceremonial tests ("tests of nothing")*: mocking the unit under test and asserting mock outputs, asserting static constants or guarantees already enforced by the compiler/type system, testing trivial tautologies, or assertions that pass even when errors occur; demand deletion or replacement with a real behavioral check.
  3. *Over-testing & implementation-coupled bloat*: copy-pasting redundant cases over the exact same code path with no distinct failure mode, padding suites to chase coverage numbers, asserting private state/internal call order, recomputing expected values using production formulas, or adding test-only hooks to production code; demand pruning.
- **One-Shot Mutation Probe**: For risky new logic, verify experimentally (or trace rigorously) whether inverting a key condition or removing a guard turns the test red. If it stays green, name the **one** missing behavioral test case.
- **Focused Failure Modes (Never Coverage Padding)**: Check realistic failure paths on risky code (timeouts/hung calls, malformed or oversized input, concurrency, mid-flight cancellation, crash/restart recovery, resource leaks). Never ask the author to pad test volume or test impossible internal states.

---

## Phase 7: Convergence, Anti-Infinite-Review Protocol & Output Format

Independent review must catch every real defect **without** degenerating into infinite review loops driven by over-defense, unreachable edge cases, or Round 2+ goalpost moving. Enforce all four convergence gates strictly:

1. **Reachability, Plausibility & Counterfactual Fix-Safety Gate (Drop Unproven / Over-Defensive / Safety-Weakening Findings)**: For every blocker prove entry path, context and fix safety. For the impact requirement use the applicable evidence below. Drop unsupported findings.
   - **Concrete Entry Path**: Name the real caller, untrusted boundary, config, or failure sequence that reaches the line. If an upstream boundary, caller contract, or type invariant already prevents the state, it is over-defense — drop it. Never demand redundant internal checks, speculative fallbacks, or ceremonial tests.
   - **Behavioral impact (P0/P1)**: Specify the concrete input/sequence and observable breakage (crash, wrong result, deadlock, data loss, security bypass, broken external contract) that can plausibly happen under the system's real threat model and expected load. Drop convoluted, far-fetched failure chains and "what if someone misuses this internal helper someday?" worries.
   - **Structural impact (P1 only)**: For a material duplication, integration bypass or fragile mechanism introduced or materially extended by the change, follow the [ownership checks](./references/deep-checklists.md#implementation-ownership). Show the actual redundant responsibility, violated integration requirement or reliance on undocumented behavior, and a verified safe alternative. This evidence can establish impact even with passing tests. A missing rationale alone, a smaller diff or a library preference cannot block.
   - **Confirmed Against Context**: Re-read callers, guards, and tests to confirm the issue is real and not already handled.
   - **Counterfactual Fix-Safety Check (No Breaking Safety Invariants for "Symmetry")**: Ask what breaks *if the author applies your proposed fix*. Whenever flagging an un-released lock/reservation/uniqueness key, asymmetric override/settlement path, or strict terminal guard, explicitly test whether releasing/symmetrizing it would reopen replay, double-spend, duplicate-fulfillment, or monotonic-invariant bypass. If the asymmetry protects a real safety invariant, **it is NOT a P0/P1 bug** — drop it (at most suggest a 1-line "why" comment as a non-blocking `P2` if genuinely surprising to readers). If intent is genuinely ambiguous, surface it as a question / `ESCALATE` rather than prescribing a fix that disables a guard.
2. **Round-Scoped Convergence (Round 1 Full Audit vs Round 2+ Delta Lock)**:
   - **Round 1**: Run all phases in full and surface **all** real blockers in one batch — never drip-feed findings across rounds.
   - **Round 2+ (Re-Review)**: Lock scope strictly to **(a)** verifying each prior `P0`/`P1` blocker is fixed and **(b)** checking the new fix diff for introduced regressions, broken callers, or new hallucinations. **Do not** re-scan unchanged Round 1 lines hunting for fresh nits, speculative edge cases, or alternative taste. Only an objectively proven `P0` genuinely missed earlier may be added (explicitly tagged `Missed-in-R1 P0` with full reachability proof).
   - **Zero Findings = Success**: On Round 2+, `APPROVE` with zero findings is the expected healthy outcome once blockers are fixed. Never invent defensive nits just to avoid an empty report.
3. **Strict Blocking Threshold (`P0`/`P1` Only)**:
   - Issue `REQUEST_CHANGES` **only** for proven `P0` or `P1` blockers (reachable bugs, verified hallucinations/fabrications, security/data-loss risks, substantive shortcuts/gaps/compromises, severe structural regressions, or hollow tests hiding real risk on critical paths).
   - Pure `P2` items (minor polish, optional lean cleanups) and uncoupled pre-existing base defects **never** block approval — issue `APPROVE` and list them briefly as non-blocking notes.
4. **Circuit Breaker (`ESCALATE`, No Endless Ping-Pong)**:
   - Do **not** impose an arbitrary round cap that rubber-stamps proven `P0`/`P1` bugs: if real defects remain, keep fixing until clean.
   - Do **break the loop immediately** with `VERDICT: ESCALATE` if by Round 3+ the same point bounces unresolved twice, the dispute is a subjective design trade-off rather than an objective defect, or fixes are churning regressions faster than converging. Present the exact dispute and 2 concrete options for a human decision.

Before finalizing, confirm every modified file was read completely, separate regressions from pre-existing base defects, and state honestly what was verified vs left unverified.

Use this exact output template (omit empty severity sections):

```markdown
# VERDICT: APPROVE | REQUEST_CHANGES | ESCALATE

## Scope, Ref & Reality Checks Performed
- **Review sources**: <resolved skill and checklist paths, ranges read and any missing sections>
- **Review Round**: `Round 1 (Full)` | `Round N (Delta Re-Review)` · **Reviewed Ref / Scope**: `<commit SHA or range>` (`git status` clean/dirty note) · **Language / Runtime**: <detected stack> · **Assumed Load**: <load>
- **What This Change Does**: <2-3 plain sentences>
- **Files Read Completely**: <list or count>
- **Bidirectional Business Impact Checked**: <outbound consumers/projections + inbound entity states/policies/representation shifts/sibling & reversal flows verified, or `Localized / Fast Path`>
- **External Contracts & Probes Verified**: <exact commands/sources run, e.g. command help, dependency source `file:line`, mutation probe>

## P0 · Blockers (Reality Failures / Reachable Bugs / Business Conflicts / Security / Data Loss)
1. **[Category: Hallucination | Fabrication | Bug | BusinessConflict | Security | Compromise | Regression]** `<short title>` (`path/to/file:L10-L25`)
   - **Evidence**: <verified command output, source line, or concrete trigger/input>
   - **Impact**: <what actually breaks in real use (quantified where possible)>
   - **Minimal Fix**: <smallest concrete change or structural move that solves the root cause>

## P1 · Substantive Shortcuts, Gaps, Compromises & Structural Regressions
1. **Finding and changed site** · <entry path, verified impact, evidence, constraints and minimal safe fix>

## P2 · Test Reality, Scale & Lean Improvements
...

## Pre-Existing Base Defects (Non-Blocking unless Coupled)
...

## Lean & Unverified Scope
- **Lean**: `-<N> lines / -<M> deps possible` (omit if none)
- **Unverified Scope**: <explicit list of what could not be verified and why>
```
