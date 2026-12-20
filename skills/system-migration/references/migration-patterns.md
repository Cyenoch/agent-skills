# Migration Patterns, Verification & Red Flags (On-Demand Reference)

Consult the pattern matching your migration mode in `SKILL.md`.

---

## 1. Expand-Contract (Zero-Downtime Schema / Contract Evolution)

Never rename, retype, or drop a live column/field in the same deploy that starts using the new shape — during rolling deploys, old and new code run simultaneously.

1. **Expand**: Add the new column/table/field (nullable or defaulted) alongside the old one. Deploy. *(Old code ignores it; zero breakage.)*
2. **Dual-Write**: Update writers to populate both old and new shapes atomically on every insert/update. Deploy.
3. **Backfill**: Copy historical data from old → new in throttled, idempotent chunks (off the hot path; non-blocking index creation). Verify 100% parity via checksum/diff query.
4. **Switch Reads & Bake**: Route readers (ideally behind a feature flag) to the new shape while keeping dual-write active. Monitor errors, latency, and shadow diffs during a bake window. *(Rollback = flip flag / revert deploy cleanly.)*
5. **Contract**: Stop writing the old shape in one deploy; drop the old column/table in a **separate later deploy** only after zero reads/writes are confirmed.

---

## 2. Strangler Fig & Parallel-Run Patterns (System / Framework / Language Replacement)

Replace legacy systems **vertically by business capability** (one cohesive workflow end-to-end), never horizontally by technical layer:

- **Routing Seam / Facade**: Place a thin router or gateway in front of legacy and target implementations so traffic shifts by endpoint, tenant, or percentage (`0% → shadow → canary → 50% → 100%`).
- **Anti-Corruption / Adapter Seam**: Translate between legacy contracts and clean target domain models at a single boundary so legacy data quirks never pollute the new core.
- **Shadow / Parity Diffing**: Mirror read traffic (or replay captured production requests) to both old and new systems, logging every semantic diff while serving the legacy response until diff rate hits zero (or only intentional documented changes remain).
- **The Churn Rule**: Whoever owns the deprecated infrastructure owns providing the migration tooling or compatibility path — never announce a switch and leave consumers guessing.

---

## 3. Cutover Readiness Checklist

- [ ] Live production code, schema, and active consumers audited directly (not stale snapshots).
- [ ] In-flight workflow inventory mapped (pending items drained or cleanly transformed).
- [ ] Dry-run executed end-to-end against a real production snapshot with verified row counts, aggregate totals/checksums, and application smoke checks.
- [ ] Rollback script / fallback switch tested and abort threshold agreed.
- [ ] Post-cutover monitoring checks defined (error rate, latency, queue lag, data integrity invariants).
- [ ] Contract cleanup ticket/step scheduled so dual-write and shims are deleted once legacy traffic hits zero.

---

## 4. Common Migration Rationalizations (Red Flags)

| Rationalization | Reality |
|---|---|
| "We have an old copy of the repo, so we know how production works." | Production frequently carries hotfixes, schema drift, and data anomalies absent from archived repos. Always verify live state first. |
| "Let's do a big-bang rewrite and flip everything over on Friday." | Big-bang rewrites combine every unknown into one un-debuggable cutover. Prefer vertical Strangler slices or snapshot-tested dry-runs. |
| "We'll rename the column in one migration — the deploy only takes 30 seconds." | During those 30 seconds, in-flight requests on old instances crash against the missing column. Use Expand-Contract on live databases. |
| "Let's keep the old compatibility branch / dev migration just in case (pre-launch)." | Pre-launch systems have zero production data to protect; dev-stage compat glue only cements early mistakes into permanent debt. |
| "The new system is live at 100%, we'll delete the old code later." | "Later" creates zombie code that nobody owns and everyone trips over. Complete the Contract phase while context is fresh. |
| "Row counts match, so data migration succeeded." | Row counts miss truncated decimals, shifted timezones, dropped in-flight statuses, and corrupted foreign keys. Verify aggregates, invariants, and sampled edge records. |
