---
name: system-migration
description: >-
  Guides safe, low-regret system rewrites, cross-language or cross-framework
  migrations/ports (with public-surface parity judges, translation rulebooks,
  and topological fan-out), zero-downtime database/schema migrations
  (expand-contract), incremental legacy replacement (strangler fig / parallel
  run / shadow parity), live production data cutovers, and complete legacy
  decommissioning. Trigger whenever rebuilding or rewriting a legacy system,
  porting a codebase from language A to language B, migrating frameworks or
  evolving live production schemas, auditing live systems as migration
  baselines, planning data backfills/cutovers/rollbacks, or deciding whether
  backward-compatibility layers are needed pre-launch vs post-launch. Do NOT
  trigger for greenfield projects with no legacy system or ordinary feature
  edits.
---

# System Rewrite, Cross-Language Port & Migration Playbook

Code is a liability, not an asset — and migrations fail in two predictable ways: **production data/contract migrations** cause irreversible breakage when coupled to live deploys, while **large cross-language/framework ports** fail when agents improvise conflicting translations without a public-surface parity judge. This skill handles both cleanly, then retires the legacy system so zombie code never lingers.

---

## Phase 0: Select the Migration Mode & Open ONLY Matching References

Identify the migration regime before designing any step, and load only the relevant reference on demand:

| Mode | When It Applies | Core Strategy & Reference |
|---|---|---|
| **A. Pre-Launch / Dev-Stage Rewrite** | Target system has **no live production users or data yet** | **Zero dev-stage compatibility glue.** Keep a clean flat target schema/codebase and rebuild local dev state cleanly — do not pile up incremental migration shims for disposable dev databases. |
| **B. Cross-Language / Large-Scale Codebase Port** | Porting a non-trivial codebase from language A → language B | Decide **Structure-Preserving Port vs Redesign** upfront → build & mutation-validate a **Public-Surface Parity Judge** BEFORE translating → author read-only **Translation Rulebook** + **Topological Dep Map** + **Gap Inventory** → stress-test on hardest files → batch translate → post-parity marker burndown. Open [references/language-porting.md](./references/language-porting.md). |
| **C. Live Incremental Replacement (Strangler Fig)** | Replacing a running service/framework with live traffic | Slice **vertically by business capability** behind a routing seam/adapter; run old & new in parallel; shadow-diff parity; shift traffic (`0% → canary → 50% → 100%`); contract. Open [references/migration-patterns.md](./references/migration-patterns.md). |
| **D. Zero-Downtime Schema / Storage Evolution (Expand-Contract)** | Mutating live production schemas or persistent contracts | Never mutate columns/contracts in place. **Expand** (additive) → **Dual-Write + Chunked Idempotent Backfill** → **Switch Reads & Bake** → **Contract** (separate later deploy). Open [references/migration-patterns.md](./references/migration-patterns.md). |
| **E. Planned Live Cutover (Legacy Takeover)** | Moving live users/data from an unmodifiable legacy system onto a new target system | Read-only production snapshots → deterministic ETL + in-flight state mapping → repeated local dry-runs with checksum parity → controlled cutover with tested rollback. Open [references/migration-patterns.md](./references/migration-patterns.md). |

---

## Phase 1: Establish Live Truth, Posture & Exit Judge

1. **Feasibility & Posture First**: Confirm the concrete pain forcing migration (evidence in code/ops, not language hype) — if viability is doubtful, run `/feasibility-check` first ("don't migrate" is always a valid verdict). Explicitly decide **Structure-Preserving Port** (1:1 fidelity first, improvements later in isolated commits) vs **Redesign Rewrite**.
2. **Live Production = Reality Baseline (Respect Hyrum's Law)**:
   - Business rules belong to the target design, but with real users every observable behavior may have live dependents. Audit the **actual live production code, schema, and data** — never trust archived repos or stale docs.
   - Keep live legacy systems **strictly read-only** during discovery; dump/snapshot data to isolated local environments; respect operational connection/auth limits and isolate credentials in a gitignored directory.
3. **Establish a Public-Surface Judge Before Migrating**:
   - Never migrate without a mechanical exit condition. Separate existing tests into **portable** (public CLI/HTTP/API/file surface that runs identically against old & new) vs **internal-bound** (dies with the old language/runtime).
   - If portable coverage is thin, build a **parity harness** first and **validate it against BOTH clean original code (100% pass) AND deliberately mutated original code (must catch every injected bug)**.

---

## Phase 2: Data & In-Flight State Conservation Contract (When Stateful)

Every stateful migration or cutover must explicitly verify four invariants:
1. **Zero User Data Loss**: Verified programmatically by row counts, aggregate totals/checksums, and referential integrity checks (never row counts alone).
2. **Explicit Handling of Legacy Defects**: Log and repair deterministically fixable corruption during ETL (or mark `BUG(port):` for post-parity fixes in a fidelity-first port) — never silently propagate corruption or silently drop rows.
3. **Zero In-Flight State Loss**: Map every active/mid-lifecycle entity (pending orders, locks, timers, queues, active sessions) to an equivalent target state or drain/settle explicitly before cutover.
4. **Temporal, Precision & Cohort Boundaries**: Verify timezone cutoffs, decimal/numeric precision, idempotency keys, and historical cohorts persisted under older rules.

---

## Phase 3: Reversibility, Stress-Testing & Controlled Execution

- **Live schemas/APIs**: Additive first, destructive last and alone; chunked throttled idempotent backfills; non-blocking index creation; tested rollback (`down`) path + explicit abort trigger; repeated dry-runs on real production snapshots.
- **Cross-language ports**: Stress-test the `RULEBOOK.md` on the 2–3 hardest files before full fan-out; apply the **3-Strikes Rule** (*a failure seen three times is a rulebook bug — stop fixing instances, amend the rulebook between batches, and regenerate the slice*).

---

## Phase 4: Cutover, Post-Parity Burndown & Complete Decommissioning (Contract)

- Preserve legacy fallback/access until post-cutover verification passes; distinguish live legacy hosts from new target hosts unmistakably.
- **Post-Parity Burndown** (for ports): After parity hits 100%, mechanically grep every `BUG(port)` / `TODO(port)` / `PERF(port)` marker, classify `fix-now` (each shipped as an isolated change proved by a parity re-run) vs `document-and-close`, and clear markers cleanly.
- **Complete the Contract Phase (Zero Zombie Code)**: Once metrics, logs, and codebase search confirm zero active legacy consumers, delete old code, dual-write branches, shims, flags, obsolete tests, and stale notices — and sync topology/runbook docs immediately.
