# Deep Review Checklists

Read the entire checklist each round. Apply the checks relevant to the reviewed change and the current round.

---

## Global Business Impact & Cross-Business Patterns

Use whenever a commit alters shared domain rules, persisted state, APIs, events, caches, permissions, or cross-cutting helpers. Audit **both directions** (outbound: what this change breaks; inbound: what existing business rules constrain or invalidate this change) across these 7 recurring failure patterns:

- [ ] **1. Orthogonal Entity States & Modifiers (Inbound Policy Matrix)**: Open the full schema/model of every touched domain entity (not just diffed fields) and enumerate all other lifecycle statuses, flags, holds/suspensions/locks, soft-deletes, caps/quotas, tiers, exemptions, and manual overrides. Verify whether each should block, pause, alter, or ignore the modified logic; if the interaction policy is undocumented, surface the ambiguity explicitly instead of assuming silently.
- [ ] **2. Materialized History ↔ Virtual / Derived Computation (Time-History Erasure)**: When replacing discrete periodic records/snapshots/jobs with formulaic on-read derivation (or adding caching/precomputation), check whether mid-interval pauses, status toggles, rule/rate changes, or manual adjustments that discrete records captured implicitly are now silently erased or stale.
- [ ] **3. Multi-Entry / Dual-Path Rule Drift (Workflow Symmetry)**: Compare every path enforcing or mutating the same domain invariant (create vs edit vs cancel, single vs bulk/import, interactive vs scheduled/automated, online vs offline/sync, primary vs fallback). Flag when one path updates a rule or guard while sibling paths keep the old behavior.
- [ ] **4. Shared Data, Derived Projections & Cache/Index Desync (Outbound Blast Radius)**: Search every indirect reader and writer sharing the same persisted tables/records, files, status values, summary counters, materialized views, search indexes, caches, events/queues, webhooks, audit trails, and reports — ensuring changed write shapes, skipped persistence, or altered invalidation do not silently break downstream features.
- [ ] **5. Temporal Boundaries & Mixed Historical Cohorts**: Check calendar/settlement cutoffs, timezones, expiry/grace windows, rolling-update in-flight requests, and mixed cohorts (records persisted under old rules coexisting with records created after this commit).
- [ ] **6. Idempotency, Re-Entrancy & Compensation/Reversal Asymmetry (vs Deliberate One-Way Safety Locks)**: When a forward flow changes its steps, side effects, state transitions, or deduplication keys, verify retries, duplicate deliveries, mid-flight cancellations, manual overrides, and inverse/compensation flows (undo, rollback, reversal) remain safe and consistent. **Critical anti-false-positive check**: before flagging an un-released lock/uniqueness key or asymmetric override/settlement path as a bug, test counterfactually whether releasing/clearing it would enable **replay, double-spend, duplicate fulfillment, or monotonic-state bypass** (e.g., a consumed external tx hash, nonce, idempotency key, or voucher intentionally kept locked after manual settlement). If keeping it locked protects a safety invariant, it is deliberate — do NOT ask to release it (at most note a missing 1-line "why" comment as non-blocking `P2`).
- [ ] **7. Rule Precedence, Stacking & Conflict Resolution**: When multiple policies can apply to the same operation simultaneously (overrides, inheritance, allow/deny, caps, priority rules), verify evaluation order and conflict resolution explicitly — never leave colliding business rules order-dependent by accident.

---

## Security & Attack Surface Checklist

Map every untrusted boundary first (**trust follows who wrote a value, not which channel delivered it**: network inputs, CLI arguments/env, subprocess streams, IPC, webhooks, third-party APIs, message queues, model output, filenames on shared volumes, job payloads).

- [ ] **Injection**: Parameterized queries and safe argument arrays; zero string concatenation of untrusted input into queries, shell commands, templates, or headers.
- [ ] **Output Encoding & Code Injection**: Context-appropriate escaping intact; raw markup sanitized with an allowlist; zero dynamic code evaluation or unescaped raw markup injection on untrusted data.
- [ ] **Authentication & Sessions**: Adaptive password hashing; secrets supplied from environment or secret storage, never hardcoded; transport-protected, non-script-accessible session tokens with bounded expiry; no session fixation.
- [ ] **Authorization / Access Control**: Resource-level ownership and permission checked on every protected operation — never treat authentication alone as authorization.
- [ ] **Cross-Site / Cross-Origin Forgery**: State-changing operations protected against forged cross-origin requests.
- [ ] **Concurrency & Check-Then-Act Races**: No race windows between validation/read and state mutation on permissions, balances, files, locks, or transitions.
- [ ] **Cryptography & Secrets**: Cryptographically secure randomness; verified signatures and message authentication codes (never silently skip verification); zero tokens, passwords, keys, or personal data in code, commits, logs, or error replies.
- [ ] **Information Disclosure**: Generic external error responses; no stack traces, internal filesystem paths, or timing-oracle leaks.
- [ ] **DoS & Resource Caps**: Bounded request/frame sizes, rate limits, timeouts, pagination, and bounded memory/queues.
- [ ] **Business Logic & Trust Boundaries**: Invariants enforced at the trusted boundary (never rely on client-side checks); fail closed on ambiguity.

---

## Language Idioms, Reuse, Cohesion & Coupling

Ground every check in the **actual language, runtime version, and ecosystem** of the repository:

- [ ] **Idiomatic Philosophy**: Does the code follow the language's native design philosophy (composition vs inheritance, value vs reference semantics, native concurrency/cancellation, native error propagation, zero-value/initialization conventions) instead of importing awkward idioms from another language?
- [ ] **Modern Standard Library & Runtime**: Did the author hand-write boilerplate or pull an external package for something already provided cleanly by the repository's current standard library or runtime version?
- [ ] **High Cohesion**: Does each module/unit own one clear domain responsibility and keep its invariants enforced in one place, rather than mixing unrelated concerns or scattering invariant checks across callers?
- [ ] **Low Coupling & Clean Seams**: Do dependencies flow cleanly in one direction? Are callers coupled only to narrow, stable contracts rather than internal data layouts, concrete adapters, or hidden shared state?
- [ ] **Code Reuse**: Did the commit reuse existing canonical helpers, models, and conventions in the repository instead of duplicating logic or introducing a second parallel pattern for the same job?

---

## Structural Code-Judo & Presumptive Blockers

When flagging a structural issue, always propose a concrete named move:

| Smell | Named Structural Remedy |
|---|---|
| Long branching chains or repeated shape checks | Replace with a typed model, tagged state/variant, or explicit dispatcher |
| Ad-hoc special case bolted onto an unrelated flow | Move behind a dedicated helper, state machine, or policy abstraction |
| Feature-specific logic inside a shared/common module | Relocate into the module that owns the concept |
| Bespoke helper duplicating a canonical utility | Delete duplicate and reuse the canonical helper (name exact path) |
| Wrapper/abstraction that only passes calls through | Apply the deletion test: delete the layer instead of polishing it |
| Untyped escape hatches, unchecked casts, or silent fallbacks | Make the type or trust boundary explicit so downstream branches disappear |
| File pushed past ~1,000 total lines with mixed responsibilities | Decompose by responsibility (never split arbitrarily by line count) |
| Independent asynchronous steps needlessly serialized | Run in parallel when orchestration also becomes simpler |
| Multi-step related state updates leaving partial states | Restructure into a single atomic transition or transaction |

---

## Performance & Scale Checklist

Evaluate against the repository's real expected load (state your assumption):

- [ ] **Algorithmic Complexity**: No quadratic copying or repeated full scans in streaming loops or growing collections.
- [ ] **Data Access**: No N+1 query/lookup patterns; list operations paginated or bounded.
- [ ] **Memory & Resource Leaks**: Bounded rings, caches, and buffers; timers, subscriptions, file/network handles, background workers, and child processes deterministically cleaned up on cancellation, close, or error.
- [ ] **Blocking & Backpressure**: No synchronous I/O or heavy computation blocking interactive or event-loop paths; slow consumers cannot trigger unbounded memory growth or stall control paths.
- [ ] **Hot-Path Waste**: Avoid repeated parsing/serialization, redundant pattern compilation, or heavy allocations per token/frame.

---

## Ecosystem Library Trade-Offs & Dependency Review

Evaluate dependencies dynamically against the target language's real ecosystem:

- **Prefer mature libraries for complex domains**: For parsing, protocols, cryptography, serialization, compression, rendering, or platform integration, check whether the standard library or an actively maintained, well-regarded ecosystem package already handles the edge cases before accepting a hand-rolled implementation.
- **When hand-rolling is justified**: Accept a self-contained implementation over a third-party package only when (a) existing ecosystem packages are unmaintained, buggy, or semantically mismatched, or (b) the dependency footprint and transitive graph are wildly disproportionate to actual usage — and verify the rationale and edge-case tests are solid.
- **When adding a dependency**:
  1. Confirm the standard library, platform APIs, or an existing repository dependency does not already solve the task.
  2. Verify active maintenance, API/contract quality, binary/bundle footprint, release maturity, license compatibility, and vulnerability audit status.
- **When upgrading a dependency**:
  1. Read the changelog and migration notes (never assume version numbering prevents behavioral breakage).
  2. Prefer isolated per-package upgrades over opaque bulk bumps.
  3. Verify tests pass before *and* after; thin coverage around the dependency's contract is itself a finding.
  4. Inspect the lockfile diff for unexpected transitive dependency churn; never hand-edit lockfiles.

---

## Test Reality & Pruning Audit

Keep or require tests **only** when they anchor to current observable behavior and fail on real regressions:

- **Reject Mock Echo Chambers**: External CLIs, SDKs, protocols, filesystems, and OS calls cannot be proven solely by author-written fakes; require real command/source contract checks, golden/replay fixtures, or real-boundary tests.
- **Reject & Demand Deletion of Fake, Meaningless, and Over-Tested Suites**:
  - *Historical deletion proofs (past)*: assertions that deleted features, removed fields, or old paths remain absent — zero regression value, always delete.
  - *Fake / ceremonial tests (nothing)*: mocking the unit under test and asserting mock outputs, testing static constants or compiler/runtime guarantees, tautologies, or conformance checks that pass even when supported capabilities return errors.
  - *Over-testing & coverage padding*: duplicate test cases exercising the exact same branch with no new risk or failure mode, or bloated scaffolding testing trivial zero-risk glue.
  - *Implementation-coupled tests*: recomputing expected output with the same formula as code under test, asserting private state/internal call order, or adding test-only hooks to production code (delete both the test and the test-only hook).
- **Run a One-Shot Mutation Probe**: Temporarily invert one condition or remove one guard introduced by the commit, re-run tests, and immediately restore. A mutation that stays green proves a missing behavioral test.

---

## Common Review Rationalizations (Red Flags)

| Rationalization | Reality |
|---|---|
| "Tests are green, so it's fine" | Mocked tests only confirm the author's assumptions match their own fakes. |
| "It works, ship it" | Working code with swallowed errors, tangled branches, or security holes compounds debt fast. |
| "I'll clean it up / add real tests later" | Later rarely arrives; resolve before merge or file a concrete tracked follow-up. |
| "AI-written code looks clean and thorough" | Plausible, polished code is where hallucinated flags, invented RPCs, and dead interfaces hide best. |
| "The refactor looks cleaner" | If the reader still holds the same number of concepts and branches, complexity was moved, not removed. |
| "It's just a tiny diff on a big file" | Small diffs still push files past healthy boundaries and bolt branches onto unrelated flows. |
| "It's just a patch version bump" | Read the changelog and lockfile diff; upstream patches still break contracts. |
| "Let's add a defensive check just in case" | Internal checks for states already impossible at the trust boundary add noise, untestable branches, and infinite review churn. Prove a real reachable path or drop the finding. |
| "I should find at least one more thing on re-review" | Round 2+ is a delta verification pass, not a fresh nit hunt. Approving with zero findings once blockers are cleanly fixed is the goal. |
| "Let's do one more round on this minor cleanup" | Only `P0`/`P1` blockers warrant `REQUEST_CHANGES`; non-blocking `P2` notes or design preferences must never stall convergence (or `ESCALATE` if genuinely deadlocked). |
| "Extra fallbacks and internal checks make it safer" | Unbacked fallback chains and redundant internal guards mask real bugs, bloat control flow, and create unreachable dead branches; delete them and keep validation strictly at trust boundaries. |
| "More tests — even deletion-proof or constant checks — never hurt" | Meaningless, fake, and over-tested suites rot fast, create false confidence, and waste maintenance effort; every test must protect a distinct, real behavioral failure mode or be deleted. |
| "Let's think harder until we find some edge case on this 5-line diff" | A clean small change should pass fast. Manufacturing far-fetched hypotheticals wastes time and causes harmful over-defense. |
| "Direct callers still compile and pass tests, so other features aren't affected" | Cross-business conflicts rarely break function signatures; they break indirect consumers sharing the same persisted state, status invariants, caches, events, or sibling workflows. |
| "The new derived formula is clean and passes tests for normal cases" | Pure formulas silently break when an entity has orthogonal states (paused/suspended/locked/exempt), mid-period policy/rate changes, or historical cohorts that prior discrete records captured implicitly; always audit the full entity schema and surface unconfirmed cross-business policies. |
| "Path B doesn't release the lock / clear the unique key like Path A does, so it's a symmetry bug" | Surface symmetry is NOT always a correctness requirement. Many one-way locks (retaining consumed external tx hashes, nonces, idempotency keys, or revoked tokens across manual override/settlement paths) are deliberate anti-replay / anti-double-spend invariants. Always run a counterfactual abuse test on your own proposed fix first; never demand releasing a safety lock without proving replay/double-spend is impossible. |

## Implementation ownership

- Trace the changed public caller to the operation doing the work. Check sibling paths and scope against the base. Distinguish a newly expanded duplicate from unrelated inherited debt.
- Identify the competing implementation or inferred state and the maintenance obligation it creates. Check higher-level APIs, official adapters and viable maintained alternatives beyond installed packages. Cite the exact contract or source and version available to this project.
- Test the alternative against inbound policies, lifecycle, compatibility, actual dependency cost and outbound consumers. Name what can safely be removed and what must remain. Respect demonstrated gaps and disproportionate costs.
- Block only material, verified structural harm or a concrete integration breach. If fit is uncertain, report the missing evidence under unverified scope. Keep preferences non-blocking.
