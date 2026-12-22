# Codebase Audit Axes & Checklists (On-Demand Reference)

Read only the sections assigned to your scope/lens. Every finding must pass the **Reachability & Plausibility Gate**: exact `file:line`, concrete trigger or code evidence, real impact under assumed load, and zero over-defensive filler.

---

## Axis 1: Bugs, Cross-Business Conflicts & Implicit State Machines

### 1A. Implicit State Machines (Prime Source of Subtle Bugs)
Hunt for lifecycles represented implicitly instead of explicitly:
- [ ] **Boolean / Nullable Soup**: Multiple booleans or nullable timestamps/fields (`isLoading` + `error` + `data`, `approvedAt` + `cancelledAt` + `status`) permitting impossible combinations or inconsistent caller checks.
- [ ] **Scattered Mutations**: Status/lifecycle fields mutated directly across unrelated handlers without a single pure transition entry enforcing allowed `from -> to` transitions.
- [ ] **Unexhausted Switches / Silent Defaults**: Status enums with `default:` branches that silently no-op or misclassify new states.
- [ ] **Async Stale-Write & Re-Entrancy Races**: Concurrent requests, retries, or callbacks overwriting newer state with older results without cancellation, sequence tokens, or optimistic precondition/version guards in persistence.
- [ ] **Destructive / Half-Applied Ordering**: Performing irreversible side effects (deleting files, killing processes, committing partial DB rows, sending external requests) *before* preconditions are validated or outside an atomic boundary.

### 1B. Cross-Business Conflicts (7 Bidirectional Patterns)
Whenever shared domain entities, statuses, tables, caches, events, or helpers span multiple workflows, audit both **outbound** (consumers/projections broken) and **inbound** (other rules constraining this entity):
- [ ] **1. Orthogonal Entity States & Modifiers**: Read the **full model/schema** of core entities. Do holds, locks, suspensions, soft-deletes, caps, tiers, or manual overrides properly block/pause/alter every operation acting on that entity? Flag undocumented or colliding precedence.
- [ ] **2. Materialized History ↔ Derived Formula Erasure**: Where values are derived on-read instead of read from discrete historical records (or cached), do mid-period pauses, status toggles, rate/policy changes, or manual adjustments get silently erased or stale?
- [ ] **3. Dual-Path / Multi-Entry Rule Drift**: Compare sibling paths enforcing the same invariant (create vs edit vs cancel, single vs bulk/import, UI vs API/CLI, interactive vs scheduled job, primary vs fallback). Flag rules enforced on one path and silently skipped on another.
- [ ] **4. Shared Storage / Projection / Cache Desync**: Writers updating source state without invalidating/updating shared caches, counters, indexes, materialized views, search indexes, or downstream events.
- [ ] **5. Temporal Boundaries & Mixed Cohorts**: Server-local vs business timezone cutoffs, expiry/grace boundaries (`<` vs `<=`), rolling upgrades, and historical records persisted under older rules coexisting with new records.
- [ ] **6. Idempotency & Compensation Asymmetry (vs Deliberate One-Way Safety Locks)**: Retries, duplicate deliveries, mid-flight cancellations, manual overrides, and undo/rollback/refund paths diverging from the forward path's state transitions or side effects — **always test counterfactually before flagging** that an un-released lock/uniqueness key (e.g., consumed tx hash, nonce, idempotency key retained across manual settlement) is NOT a deliberate anti-replay / anti-double-spend invariant. If it protects a safety invariant, do not flag it as a bug (at most suggest a 1-line "why" comment as `P2`).
- [ ] **7. Rule Precedence & Stacking Collisions**: Multiple policies/overrides applying simultaneously where evaluation order is accidental instead of explicit.

### 1C. Core Correctness, Reality Boundaries, Security & Scale
- [ ] **Logic, Null & Type-Escape Bugs**: Off-by-one (`limit - 1 / limit / limit + 1`), empty/zero/last item, rounding/precision, stale-first log lookup (oldest instead of newest), overwrite-by-key destroying history, swallowed exceptions (`catch {}`), fake defaults masking failure, `any`/`as`/`!`/`@ts-ignore` clusters overruling compiler guarantees.
- [ ] **External Contract Reality & AI-Hallucination Sweep**: Actively audit code that *looks* clean and plausible — weak models routinely invent flags, methods, headers, config keys, or behaviors that only pass because tests mock them or paths weren't exercised live. Verify against real installed binaries (`--help`), dependency source, schemas, or official docs:
  - Hallucinated/wrong CLI flags, outdated library v1 APIs used against v3, omitted mandatory companion flags, speculative SDK/RPC fields or event names.
  - Un-drained stderr pipes (deadlock), wiped inherited env vars, leaked child processes, symlink escape or non-atomic config writes.
  - Fake completeness: real capabilities lazily stubbed as `unsupported`, silent no-ops, TODOs hiding unimplemented branches, or swallowed failures masked as success.
- [ ] **Security & Trust Boundaries**: Trust follows *who wrote the value*, not which channel delivered it. Check SQL/shell/template/XSS/path injection, missing server-side resource authorization (auth ≠ authz / IDOR), CSRF on state-changing routes, check-then-act races, secrets in code/logs, unbounded request/queue sizes (DoS), fail-open defaults.
- [ ] **Scale & Resource Health** (against assumed load): Check-then-write races, N+1 queries/fetches, nested `O(n^2)` scans or quadratic copying in loops/streams, unbounded caches/buffers/goroutines/listeners, missing `finally`/cleanup, blocking I/O on event-loop/UI paths.

---

## Axis 2: Concrete Architectural & Design Improvements

Ask two first-principles questions: **"Should these pieces change together?"** and **"If we designed this knowing today's real requirements, which hasty early choice is causing downstream pain?"** Only report findings where a concrete named structural move materially increases **leverage** (capability per unit of interface) and **locality** (change/bugs concentrate in one place):

- [ ] **Hasty Foundations & Wrong Primitives (MVP / Early-Design Debt)**: Challenge early foundational choices that actively distort the whole codebase — wrong data/storage model, wrong state-ownership boundary, wrong concurrency/IPC/process model, or cargo-culted enterprise layers / flat script dumps that don't fit the problem. Propose the cleanest targeted foundational correction (never a gratuitous full rewrite when surgical redesign works).
- [ ] **Missing or Fragmented Norms & Conventions**: Multiple incompatible styles for error handling, config/env loading, boundary validation, logging, or data fetching across files (classic sign of hasty or multi-session AI drafting). Pick ONE canonical pattern matching the repo's best existing code (or idiomatic stack norm) and flag the drift for consolidation; note missing one-command verification (`lint`/`typecheck`/`test`) as a prerequisite.

- [ ] **Shallow Modules & The Deletion Test**: Modules whose interface (types + invariants + ordering + error modes + config) is nearly as complex as their implementation, or pass-through wrappers/factories-of-one/single-adapter seams (*one adapter = hypothetical seam; two adapters = real seam*). If imagining deletion makes complexity vanish, delete it; if merging a scattered cluster of shallow modules behind one clean interface concentrates complexity, propose deepening.
- [ ] **Broken Locality (Over-Fragmented Helpers)**: Pure functions extracted solely for unit-test convenience while real bugs hide in the multi-file orchestration gluing them together.
- [ ] **Hidden Links (Must Change Together, Code Hides It)**: Duplicated logic/constants that drift, implicit coupling via shared globals/files, features split across layer folders instead of colocated, undocumented call-order conventions. (Use git co-change history as evidence!)
- [ ] **Needless Links (Change for Different Reasons, Tied Together)**: Callers coupled to internals, stable code importing volatile modules, general utilities accepting caller-specific parameters, feature logic leaking into shared/common layers, cyclic dependencies.
- [ ] **Special-Case Clusters → Root "Code Judo" Reframing**: Recurring ad-hoc `if` branches for one value/provider, caller-specific flags, `sleep`/retry workarounds, or inconsistent parallel patterns (e.g., 3 ways of doing error handling or fetching in one repo). Look for **one** cleaner model/abstraction that deletes the whole cluster at once instead of patching special cases individually.
- [ ] **God Files & Orchestration Smells**: Files >~1,000 lines mixing unrelated responsibilities (propose split by responsibility, never by line count), needlessly serialized independent async steps, or code fighting the host language's native idioms/ownership/concurrency model.
- [ ] **ADR / Decision Drift**: If code has drifted from an ADR or a documented tradeoff now causes severe recurring friction, flag the contradiction explicitly rather than ignoring or blindly suppressing it.

---

## Axis 3: Missed SOTA Opportunities (Pragmatic, Not Trend-Chasing)

For Axes 3 and 4, trace a public operation to the code that owns its hard cases. Check higher-level APIs in installed packages and maintained candidates beyond the manifest. Look for parallel state, inference from event order, and partial migrations where a dependency handles only a sample path. Report the removable responsibility, verified replacement, affected callers and any constraints that justify keeping local code. Avoid replacement recommendations based solely on package presence or popularity.

Ground every suggestion in the repo's **actual language, runtime version, and problem domain**. Valid ONLY when adopting the modern SOTA approach demonstrably removes code, eliminates a bug class, or yields clear reliability/DX/performance wins:

- [ ] **Native Runtime & Standard Library Capabilities**: Custom boilerplate or workarounds for features already provided natively by the repo's current runtime/stdlib version (modern concurrency/cancellation, native structured error/typing primitives, native crypto/URL/time/fs/test/Web APIs).
- [ ] **Superior Contemporary Domain Patterns**: Fragile legacy patterns where the domain now has a clearly cleaner modern SOTA approach — e.g., polling loops where native event/watch/streaming mechanisms exist; brittle string/regex assembly where typed schemas/AST/query-builders exist; ad-hoc resource teardown where structured scopes exist; flaky custom fakes where lightweight local protocol-compatible test harnesses exist (only for subsystems the repo actually ships).
- [ ] **Anti-Hype Gate**: Reject cosmetic "rewrite in newer trendy framework" suggestions when existing code is simple, reliable, and low-maintenance.

---

## Axis 4: Hand-Rolled Code vs Active High-Quality Libraries

Evaluate both directions against the target language's real ecosystem:

- [ ] **Fragile Hand-Rolled Complex Domains**: Custom parsers (structured config, diffs, CSV, CLI quoting, templates), binary/wire codecs, protocol framing, cryptography/auth/JWT/PKCE, retry/backoff/cron schedulers, rate limiters, state/validation engines, or complex accessible UI primitives where the stdlib or an actively maintained, reputable ecosystem package handles the edge cases reliably.
  - **Verification Gate**: Verify the recommended package actually exists, is actively maintained, fits the repo's runtime/license/footprint, and deletes enough fragile code to justify the dependency (and respects >= 24h release maturity / changelog discipline).
- [ ] **Unjustified / Stale / Duplicate Dependencies (Reverse Check)**: Abandoned or archived dependencies on critical paths, two packages solving the same problem (e.g., two HTTP clients or two validators), major-version EOL lag with real security/compatibility cost, or heavy dependencies pulled in for a few lines the stdlib already provides.

---

## Axis 5: Dead Code, Glue, Over-Defense & Test Reality

Prefer **deletion** over polishing unnecessary code:

- [ ] **Dead Code & Orphans** *(grep the whole repo — including tests, configs, fixtures, and dynamic/string references — before calling anything unused)*: Unused functions/modules/exports, dead interfaces (zero implementations), dead fields (parsed/attached, never read), orphan flags/config switches, fully rolled-out feature flags still branching, unused manifest dependencies, commented-out dead blocks.
- [ ] **Obvious Glue & Compatibility Shims**: Pre-launch or leftover backward-compatibility branches with no live callers, multi-hop adapter layers that just copy fields between twin structs, speculative "for future use" plugin hooks/extension points/config flags, comments that merely restate code or explain obsolete workarounds.
- [ ] **Over-Defense & Unbacked Fallbacks**: Redundant validation inside already-trusted internal layers duplicating trust-boundary checks; speculative multi-tier fallback chains with no concrete failure mode; catch-all handlers returning fake defaults; unnecessary defensive copies/wrappers.
- [ ] **Test Reality (Both Bloated AND Missing)**:
  - *Delete*: historical deletion-proof tests ("assert removed feature stays gone"), fake/ceremonial tests asserting mock return values or compiler/constant guarantees, duplicate test cases hitting the exact same branch with zero new failure mode, tests coupled to internal call order/private state, and test-only hooks leaked into production code.
  - *Fix / Add*: mock echo chambers (critical external CLI/SDK/protocol/OS boundaries tested exclusively against author-written fakes with zero real contract check) and high-churn/high-risk critical paths (auth, money, persistence, parsers, state transitions) with zero behavioral regression test.

---

## Worker Finding Format (For Parallel Boost Workers Returning to Lead)

Return concise, evidence-only items — no fixes, no file dumps, confirm you read this playbook:

```markdown
- **[Axis / Tag]** `<short title>` (`path/to/file:Lstart-Lend`)
  - **Effort**: S | M | L · **Risk**: Low | Med | High · **Confidence**: High | Med
  - **Evidence & Trigger**: <exact symbols, lines, reachable trigger, git co-change, or verified doc/grep proof>
  - **Impact**: <concrete failure, conflict, friction, or maintenance cost>
  - **Proposed Move**: <smallest fix, deletion, unified root reframing, or verified library/SOTA replacement>
```
