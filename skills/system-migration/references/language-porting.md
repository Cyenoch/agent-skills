# Cross-Language Codebase Porting Protocol (On-Demand Reference)

Load this reference for **Mode B** (porting a non-trivial codebase from language A to language B). Distilled from battle-tested large-scale agent porting workflows (Anthropic Code Migration Kit / structure-preserving porting rulebooks).

---

## 1. Three Upfront Gates (Before Translating File #1)

1. **Structure-Preserving Port vs Redesign**:
   - **Structure-preserving**: Same architecture, file/module boundaries, and behavior first — improvements ship only *after* 100% parity as separate reviewable changes. Enables parallel batch translation and objective parity checking.
   - **Redesign**: Target language idioms demand a different architecture — do NOT pretend to do 1:1 file translation; do architecture design (`/sota`) + public-surface parity tests instead.
2. **Build & Mutation-Validate the Public-Surface Judge First ("No Judge, No Exit Condition")**:
   - Audit existing tests into **portable** (hits external CLI, HTTP, file I/O, or public API — runs on both old and new) vs **internal-bound** (imports source-language internals — dies with old code; record what invariant it guarded).
   - If portable tests are insufficient, write a portable parity harness *while the original code still runs* (same inputs → exact mechanical output diff). Have a separate check ensure no rewritten assertion weakened precision (no loosened tolerances or `assert truthy`).
   - **Validate the Judge**: Run against **original code** (must pass 100%) AND against **deliberately mutated original code** (flip a comparison, drop an error path, tweak output format — judge MUST fail on each). An untested judge is a green light wired to nothing.
3. **Topological Dependency Map & Semantic Gap Inventory**:
   - Build the source import DAG, identify cycles, and generate a disk-backed work manifest ordered **leaves → roots** so dependencies exist before dependents.
   - Survey cross-language semantic gaps up front into one lookup inventory (e.g., ownership/lifetimes, nullability, out-of-bounds indexing, numeric overflow, locale/char-class quirks, allocation-failure vs domain-error guards) so implementers *look up* decisions instead of improvising inconsistently.

---

## 2. The Translation Rulebook (`RULEBOOK.md`)

> **Meta-rule: If two implementers could answer a translation question differently, the answer belongs in the Rulebook.**

Keep the Rulebook **read-only inside any translation batch** (queue amendments between batches so files stay consistent). Include:
1. **Canonical 1:1 Construct Table**: Every source construct lacking a direct target equivalent (exceptions/errors, null/optional, inheritance, indexing, string/byte semantics) gets **exactly one** canonical target mapping.
2. **Error-Recovery Separation Rule**: Never collapse fatal/resource failures (OOM, I/O abort) and structural/domain errors into one target construct just because the source reused one sentinel (`NULL`, `-1`, `None`).
3. **The `BUG(port):` Rule** *(for structure-preserving ports)*: When the source itself has a known quirk/bug, reproduce it bug-for-bug to hit 100% parity and tag the line `BUG(port): <repro>`. Fix defects only in separate post-parity flagged commits — mixing porting with bugfixes destroys parity bisecting.
4. **The `UNKNOWN` / `TODO(port):` Rule**: When neither the Rulebook nor the Gap Inventory decides a case, pick the most conservative target representation, leave a greppable `TODO(port): <question>` marker, and keep moving. Never stall a batch or silently invent policy.
5. **Sanctioned Escape Hatch & Status Trailer**: Allow at most one visible escape hatch (e.g., `unsafe` only where source was unsafe, mandatory `// SAFETY: <why>`). End each translated file with a verifiable trailer (`// PORT STATUS: confidence=[high|medium|low] todos=[N]`).
6. **Canonical Naming, Paths & Shared Type Owners**: Map `source path → target path` 1:1 and name the single canonical owner module for shared types/helpers (otherwise parallel translators invent N incompatible local copies).

---

## 3. Stress-Test Before Fan-Out & Resumable Execution

- **Stress-Test the Rulebook (Bakeoff on 2–3 Hardest Files)**: Pick the files exercising the riskiest Rulebook rules and gap rows (not trivial files). Compare a **Rulebook-strict translation** against a **blind native-idiomatic translation** (run both through target formatter first) using an independent diff inspector: every remaining diff exposes either a Rulebook flaw, a silent gap, or a native trap. Amend the Rulebook *before* fanning out across dozens/hundreds of files.
- **Disk-Resumable Queue & Cost Tiering**: Track progress mechanically by translated output files on disk (so reruns resume cleanly). Tier model strength by blast radius: strongest model for Rulebook authorship, amendments, and adversarial review (errors replicate into every file); fast/mid model for volume translation and compiler-guided fixing.
- **3-Strikes Rulebook Amendment**: A failure or review finding seen **three times** is a **Rulebook bug**, not an instance bug — stop patching files one by one, amend the Rulebook, and regenerate the affected slice.
- **Separate Translation from Compilation/Behavior**: Translate in clean batches with adversarial review against the Rulebook, then burn down compile/typecheck errors (or run cheap in-loop typecheck if fast), then smoke test, then burn down the Parity Judge to 100% match.

---

## 4. Post-Parity Burndown (Only After 100% Judge Parity)

1. Mechanically `grep` every `BUG(port):`, `TODO(port):`, and `PERF(port):` marker across the target tree (report raw grep counts, not estimates).
2. Classify each marker: **fix-now** vs **document-and-close**.
3. Ship each **fix-now** as its own isolated change, re-running the Parity Judge to prove the *only* behavior that shifted is the marked defect.
