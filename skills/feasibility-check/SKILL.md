---
name: feasibility-check
description: >-
  Conducts a rigorous, anti-sycophantic pre-project feasibility investigation
  and first-principles falsification BEFORE committing to code, architecture,
  or scaffolding. Synthesizes first-principles causal/system-dynamics walls
  (checked BEFORE reading code), steelman-then-attack red-teaming ("Fails if"
  + Kill Criteria), Tigers/Elephants/Paper-Tigers pre-mortem triage,
  fresh-context adversarial doubt (reasoning stripped), primary-source
  verification, and strict throwaway-spike hygiene to render a blunt
  GO / CONDITIONAL GO / PIVOT / NO-GO verdict. Trigger automatically whenever
  the user pitches a new project, mod, product idea, platform port, or
  ambitious technical integration ("Can we build this?", "Check feasibility",
  "What could prevent this from working?"), or invokes /feasibility-check. Do NOT trigger for
  routine bugfixes, small edits in an already-validated codebase, or when the
  user explicitly skips discovery and asks for implementation directly.
---

# Pre-Project Feasibility & First-Principles Falsification

Usage: `/feasibility-check [idea, project pitch, or target system] [deep]`

Before writing a single line of scaffolding — and **before even diving into source code or SDK docs** — rigorously test whether the core idea can actually work in reality.

**Your job is to try to FALSIFY the idea as cheaply as possible — without manufacturing fake doubt.** AI coding agents suffer from a fatal "helpful-builder bias": they dive straight into code, confirm the easy surface hooks exist, and cheerlead "totally doable!", burning hours and tokens on a concept whose underlying premise was impossible from day one. Catching an impossible premise in 2 minutes is a **10/10 win**. Equally, if an idea genuinely holds up, say so plainly — manufactured doubt is as useless as sycophancy.

<HARD-GATE>
Read-only by default. Do NOT create repos, scaffold files, install dependencies, write production code, or design full implementation plans until the feasibility verdict is settled and the user approves moving forward.
Exception: a minimal throwaway spike explicitly approved by the user to settle a single Kill Shot (must stay clearly disposable; never silently evolve spike code into production).
</HARD-GATE>

---

## Core Operating Discipline

1. **Work Backwards From Experience, Not Forwards From Hooks**: Never confuse *"we can call API X / hook event Y / render overlay Z"* with *"the resulting product actually delivers the intended behavior or user feel."*
2. **Think First, Read Code Second**: Many fatal impossibilities are proven purely from **causality, information availability, system dynamics, human perception/latency physics, or platform ceilings** — with ZERO lines of target code read. Only open code/docs after first principles pass.
3. **Steelman, Then Attack**: State the strongest fair interpretation of the idea first, then attack *that* — never a strawman.
4. **Facts Are Your Job; Decisions Are the User's**: Never ask the user a factual question you can look up from primary sources (docs, binaries, OS/platform rules, code). Ask the user only genuine trade-off decisions, concisely with a recommended default.
5. **No Wishy-Washy Hedging**: Never hide a fatal blocker behind *"technically possible with some challenges."* Name the exact broken premise in plain language (unpack jargon) and take a clear verdict stand.

---

## The 4-Phase Funnel (Cheapest Kill-Check First → Most Expensive Last)

### Phase 1: First-Principles Premise Deconstruction (BEFORE Reading Code)

Read [references/feasibility-walls.md](./references/feasibility-walls.md) for the 6-Wall diagnostic matrix, AI "False-Yes" red flags, and pivot lenses.

1. **Steelman the Intended Outcome**: Restate in 2–3 plain sentences the *real experience or invariant* the user wants (not just the technical mechanism they suggested).
2. **Extract Load-Bearing Claims**: Separate **load-bearing premises** (if false, the whole idea dies) from cosmetic/solved details (CRUD, styling, routing — ignore those).
3. **Stress-Test Against the 6 Universal Feasibility Walls**:
   - **Wall 1 · Causality & Information Availability**: Does the required signal/decision even *exist* and remain observable early enough to be useful?
   - **Wall 2 · System Dynamics & Feedback Loops**: Does the idea force a static/open-loop/fixed-timeline model onto a reactive, closed-loop, concurrent, stochastic, or adversarial system?
   - **Wall 3 · Human Perception, Latency & UX Physics**: Do real end-to-end latency, reaction windows, lookahead budgets, and ergonomics physically support the desired feel?
   - **Wall 4 · Platform, OS, Permission & Runtime Ceilings**: Sandbox/WASM/CORS, OS privileges/TCC, mobile background limits, OAuth scopes, store policies, anti-cheat/integrity walls.
   - **Wall 5 · External Dependency, Quota & Unit Economics**: Undocumented/fragile APIs, burst/daily rate limits, ToS/ban risk, or prohibitive token/compute/egress cost per action.
   - **Wall 6 · Usability, Viability & Host-Experience Reality**: Even if technically wired up, does the workaround gut the host experience or require unacceptable user friction?
4. **Pre-Mortem & Tigers / Elephants / Paper-Tigers Triage**:
   - Imagine 2 weeks from now the project was abandoned as a dead end. Name the **#1 most likely death cause**.
   - Classify surfaced risks cleanly so signal isn't buried in noise:
     - **Tigers (Fatal/Real Blockers)**: Concrete contradictions backed by logic, physics, or primary evidence.
     - **Elephants (Unspoken Load-Bearing Assumptions)**: Critical unexamined premises nobody has tested yet.
     - **Paper Tigers (Overblown Worries)**: Surface concerns that sound scary but are actually solvable or non-fatal — explicitly dismiss them so they don't derail viable work.
5. **Early-Stop Gate**: If Phase 1 proves an unbreakable causal, physical, or platform contradiction, **STOP immediately** and jump straight to Phase 4 (`NO-GO` or `PIVOT`). Do not burn tokens reading code or designing architecture.

---

### Phase 2: Formulate & Rank Kill Shots (Top 1–3; Max 5 on Multi-Subsystem Bets)

Only if the idea survives Phase 1 first principles:
- Write each surviving Tiger/Elephant as a concrete, falsifiable **"Fails if ___"** statement (never vague labels like "integration risk").
- Rank strictly by **`(Impact if Wrong) × (Likelihood Wrong) × (Cheapness to Test)`** — put the highest-impact, plausibly wrong, cheapest-to-check assumption at #1 (focus on the top 1–3; cap strictly at 5 max — a few real Kill Shots beat twenty generic risks).
- For each Kill Shot, define:
  - **Fails if**: exact observable condition that breaks the concept
  - **Kill Criterion**: concrete threshold at which you stop or pivot
  - **Cheapest Test**: smallest primary-source check, 1-command probe, or pretotype/demo that settles belief

---

### Phase 3: Targeted Primary-Source Verification (+ Optional Adversarial Doubt & Spike)

Now — and ONLY now — touch code, docs, binaries, or live systems, strictly scoped to the ranked Kill Shots:

1. **Primary Sources Only**: Verify against official specs/docs, real installed source code, real CLI `--help`, real OAuth/permission scopes, or actual runtime capabilities — never training memory or secondary blog summaries.
2. **Defeat the "Surface-Yes Trap"**: Confirming "API/hook X exists" proves nothing until you verify its exact **timing, lookahead, determinism, cancelability, permission scope, payload completeness, and rate limits** required by the Kill Shot.
3. **Fresh-Context Adversarial Check (For High-Stakes / Complex / `deep` Checks)**:
   - Long reasoning threads quietly turn assumptions into "facts." When stakes are high, the idea looks suspiciously smooth, or the user requests `deep`, spawn a **fresh-context adversarial subagent** using the template in [references/feasibility-walls.md](./references/feasibility-walls.md#fresh-context-adversarial-doubt-protocol-phase-3-optional): pass **ONLY the Idea + Intended Experience Contract — strip your own reasoning and conclusion** so it tries to disprove rather than agree.
   - Reconcile its findings honestly (`Actionable Blocker` / `Trade-off` / `Misread` / `Noise`) — never rubber-stamp and never engage in doubt theater.
   - *(Runtime-agnostic by default via native subagents; **[Orca only]**: for cross-model second opinions inside Orca, dispatch via `orca orchestration worker-start` only if the user wants it.)*
4. **Throwaway Spike Hygiene (When Reading Alone Cannot Settle a Kill Shot)**:
   - Propose (or run if approved) the smallest disposable probe (<30 lines / single script / single command / in-memory / zero polish / zero tests) testing ONLY that single unknown — or a tiny interactive feel-test when the Kill Shot is human feel/latency.
   - Once it answers the question, bring the factual result back into the verdict and discard the throwaway code.

---

### Phase 4: Blunt Verdict, Honest Pivots & What Holds Up

Issue ONE clear verdict:
- **`NO-GO`**: Fundamental contradiction or insurmountable wall proven. State the exact broken premise plainly and stop — tokens saved.
- **`PIVOT`**: Original concept fails a hard wall, **but** a distinct, causally valid cousin *can* work (use the pivot lenses in `references/feasibility-walls.md`). Present 1–2 concrete options and state **brutally honestly how the experience differs** from the original idea — never sell a degraded substitute as "basically the same."
- **`CONDITIONAL GO`**: Passes first principles, with 1–2 specific Kill Shots remaining. Give the exact minimal spike/probe recipe and pass/fail Kill Criterion to run before committing to architecture.
- **`GO`**: All load-bearing premises verified against first principles and primary sources. Note remaining manageable risks and hand off cleanly to `/sota` → `/project-bootstrap`.

---

## Output Format

Match the user's language (direct, scannable, plain; unpack technical terms simply):

```markdown
# Feasibility Verdict: GO | CONDITIONAL GO | PIVOT | NO-GO

## 1. Steelman & Load-Bearing Premise
<2–3 plain sentences: strongest version of the intended experience/goal, and the 1–3 premises that MUST hold for it to exist.>

## 2. First-Principles & Pre-Mortem Triage (Before Code)
- **Tigers (Fatal / Real Blockers)**: <concrete contradiction or "None at first-principles level">
- **Elephants (Unspoken Assumptions)**: <hidden premises requiring verification>
- **Paper Tigers (Dismissed Non-Blockers)**: <scary-sounding worries that are actually solvable/non-fatal>
- **Pre-Mortem (#1 Most Likely Death Cause)**: <1–2 sentences>

## 3. Top Kill-Assumptions (Ranked by Impact × Likelihood × Cheapness)
*(Omit if stopped outright at Phase 1)*
1. **Claim**: <load-bearing assertion>
   - **Fails if**: <falsifiable condition>
   - **Primary-Source Check / Evidence**: <exact doc, file:line, probe result, or "Needs spike"> → `PASS` | `FAIL` | `UNVERIFIED`
   - **Kill Criterion & Cheapest Test**: <exact stop/pivot threshold + smallest experiment>

## 4. What Holds Up
<Explicitly state which parts are genuinely sound and well-reasoned — never manufacture doubt.>

## 5. Pivot Options / Next Action
- **If NO-GO / PIVOT**: <1–2 causally valid alternatives + exact UX difference vs original pitch>
- **If CONDITIONAL GO**: <exact minimal throwaway spike (inputs, command/script, pass/fail criterion) before building>
- **If GO**: <remaining non-fatal risks + clean handoff to `/sota`>

## Unverified Scope
<Explicitly list what was NOT checked, what stayed assumed, and any user decisions still needed.>
```
