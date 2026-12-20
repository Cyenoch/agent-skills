# SOTA Evaluation Rubrics, Sources & Red Flags (On-Demand Reference)

Consult during Step 2 (research), Step 3 (library/stack evaluation), and Step 5 (selective ADR).

---

## 1. Source Authority Hierarchy

Verify technical claims in strict order of authority:

| Priority | Source | Rule |
|---|---|---|
| **1** | Official docs, specs & installed dependency source | Primary truth for exact installed/target version (prefer deep links with section anchors). |
| **2** | Official release notes, migration guides & changelogs | Required before adopting a new major feature or upgrading dependencies. |
| **3** | Standards & runtime compatibility tables | Verify real platform/runtime support (not assumptions). |
| **Not Authoritative** | Blog posts, tutorials, Q&A threads, training memory | Leads only — never cite as proof; always trace back to Priority 1–2 or mark `UNVERIFIED`. |

---

## 2. Build vs Buy vs Stdlib Scorecard

Before recommending a third-party library or new architectural component, check all six dimensions:

- [ ] **Maintenance Pulse**: Actively maintained (recent releases, responsive issue/security handling, not archived or single-maintainer-abandoned on a critical path).
- [ ] **Contract & Type Fidelity**: Clean, idiomatic API matching the target language's native error, concurrency, and type models (no leaky untyped escape hatches).
- [ ] **Footprint vs Utilization**: Binary/bundle size and transitive dependency graph are proportional to how much of the library is actually used (never pull a giant framework for 10 lines).
- [ ] **Supply-Chain Hygiene**: Meets >= 24h release maturity for new/upgraded third-party versions, compatible license, clean changelog review, zero known high/critical advisories.
- [ ] **Exit Cost & Lock-In**: Can the library sit behind a clean narrow seam if it needs to be swapped later, or does it leak across every domain file?
- [ ] **Subtraction Payoff**: Clearly quantify whether adopting it deletes fragile hand-rolled code or eliminates an entire bug class.

---

## 3. Common SOTA Rationalizations (Red Flags)

| Rationalization | Reality |
|---|---|
| "I'm confident about this API — no need to fetch docs." | Training memory mixes versions and invents deprecated/nonexistent flags. One primary-source check prevents hours of debugging. |
| "Let's adopt this hot new framework to be SOTA." | **Trend-chasing ≠ SOTA.** SOTA means the cleanest, most reliable contemporary solution for *this* load and stack — not rewriting simple working code for hype. |
| "Let's add plugin hooks / abstraction layers for future needs." | Unconfirmed future plans are Non-Goals. Premature extensibility adds permanent complexity and rarely matches the eventual requirement. |
| "I'll list 4 options and let the user pick." | Dumping an unopinionated menu pushes engineering work onto the user. Compare concisely, commit to one clear recommendation, and justify it. |
| "It's fine to hand-roll this parser / codec / crypto helper — it's only 80 lines." | Complex domains hide subtle edge cases and security bugs; check stdlib and mature active libraries first. |
| "We should add extra defensive validation layers everywhere to be safe." | Validate strictly at trust boundaries; internal over-defense and speculative fallbacks mask bugs and bloat control flow. |

---

## 4. Selective ADR Template (Only When All 3 Criteria Hold)

Use only when a decision is **(1) hard to reverse**, **(2) non-obvious without context**, and **(3) a real trade-off**:

```markdown
# ADR-NNN: <Short Decision Title>
- **Status**: Accepted · **Date**: YYYY-MM-DD
- **Context**: <2–3 lines: real problem, constraints, assumed load>
- **Decision**: <chosen SOTA approach + primary-source citation>
- **Alternatives Rejected**: <1 line each with concrete reason>
- **Consequences & Revisit Trigger**: <what this unlocks, what it costs, and what change in scale/requirements would justify reopening>
```
