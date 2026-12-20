# Feasibility Walls, Red Flags & Protocols (On-Demand Reference)

Consult during Phase 1 (before reading code), Phase 3 (adversarial check / spikes), and Phase 4 (honest pivots).

---

## The 6 Universal Feasibility Walls

### Wall 1 · Causality & Information Availability
Ask: **Does the required information even exist — and can our system observe it — early enough to be useful?**
- **Future-decision paradox**: Requiring advance display/prediction of events that a reactive system has not yet decided (e.g., showing a long fixed lookahead timeline for an interactive opponent or user whose next action depends on what happens in the next 200ms).
- **Missing observer / private boundary**: Requiring state that lives only on a remote server, inside an encrypted tunnel, behind hardware isolation, or in another process with no supported read channel.
- **Signal-to-noise impossibility**: Trying to infer deterministic structured state from lossy, noisy, or ambiguous proxies (e.g., arbitrary screen pixels or unstructured text when precision must be near 100%).

### Wall 2 · System Dynamics & Feedback Loops
Ask: **Does the proposed design assume a static / open-loop world inside a reactive / closed-loop system?**
- **Static timeline vs reactive loop**: Any design assuming pre-scripted timing, fixed transitions, or deterministic replay breaks when user input, network jitter, interrupts, cancels, or adaptive AI continuously mutate the timeline.
- **Observer/intervention distortion**: Measuring or hooking a system alters its behavior (injecting latency, desyncing timing, triggering anti-cheat, or degrading host physics/UX).
- **Concurrency & multi-writer invalidation**: Assuming exclusive ownership or linear ordering when multiple clients, background jobs, or external events mutate state concurrently.

### Wall 3 · Human Perception, Latency & UX Physics
Ask: **Even if it works technically, do human reaction time, attention, and physical latency support the intended experience?**
- **Lookahead vs reaction budget**: Interactive timing/cue UX requires enough lead time (`lookahead > perception + motor reaction time`) AND stable arrival timing after commit. Too short = unreactable noise; mutating after appearing = frustrating chaos.
- **End-to-end latency budget**: Real-time voice, live collaboration, gaming, or inline interactive loops have strict budgets (tens to a few hundred milliseconds). Putting multi-second LLM calls, cold-start containers, or multi-hop round-trips inside a tight loop destroys the feel even when every API returns `200 OK`.
- **Precision & cognitive load**: Requiring pixel-exact touch input, complex multi-step setup inside a quick utility, or constant context-switching.

### Wall 4 · Platform, OS, Permission & Runtime Ceilings
Ask: **Does the host OS, browser, runtime, store policy, or auth provider hard-block the mechanism?**
- **Browser / WASM / Sandbox limits**: No raw TCP/UDP sockets, CORS restrictions, missing `SharedArrayBuffer`/threads headers, no arbitrary filesystem/subprocess access, strict memory limits.
- **OS & Mobile ceilings**: macOS TCC/Accessibility/Keychain dialogs, iOS background execution kills, App Store / Play Store review bans, code signing / notarization / entitlements.
- **Auth & Scope walls**: OAuth providers enforcing overly broad scopes, blocking loopback/PKCE, disallowing headless/service-account tokens, or gating flows behind interactive 2FA/CAPTCHAs.
- **Anti-cheat & Integrity**: Kernel anti-cheat, memory protection, binary integrity checks, or server-authoritative logic blocking client mods/hooks.

### Wall 5 · External Dependency, Quota & Unit Economics
Ask: **Will quotas, undocumented APIs, bans, or cost per action kill it in real use?**
- **Undocumented / reverse-engineered APIs**: No stability contract, frequent silent breakage, or account-ban risk under ToS.
- **Rate limits & quota ceilings**: Burst limits, daily caps, or concurrency quotas that fail under realistic usage (not just a single dev click).
- **Unit economics**: Model token cost, GPU inference, egress bandwidth, or third-party API fees exceeding what the workflow's value can justify.

### Wall 6 · Usability, Viability & Host-Experience Reality
Ask: **If we work around the technical walls, is the resulting product still worth using?**
- **Host-experience destruction**: Workarounds that satisfy the spec only by gutting the host system's core value (e.g., disabling a game's reactive combat AI just to force a scripted timeline).
- **Unacceptable setup/maintenance friction**: Requiring users to disable OS security, manually refresh tokens hourly, or maintain fragile multi-tool stacks for a minor gain.
- **Skin-in-the-game / real-behavior check**: When value or feel is the biggest unknown (not technical impossibility), favor a tiny real-use pretotype or interactive feel-test over hypothetical opinions.

---

## Classic AI "False-Yes" Traps & Rationalizations

| Naive AI Thought / Claim | Why It's a Trap | Reality Check |
|---|---|---|
| "I checked the code — we can hook `OnEvent` and render a UI, totally doable!" | **Surface-Yes Trap**: Confirms API hookability while ignoring causality/lookahead/dynamics needed for the actual UX. | How far in advance does `OnEvent` fire, and can it cancel/branch afterward? |
| "There's a WASM build / library for X, so it'll work in the browser!" | **Runtime-Subset Trap**: Compiles, but relies on raw sockets, PTY, native threads, or filesystem syscalls absent in WASM. | Verify the *exact* runtime feature matrix required by the core loop. |
| "We can just use CLI / OAuth X to sign in." | **Scope / Auth Trap**: Assumes minimal scopes or headless tokens without checking real OAuth/2FA enforcement. | Verify exact OAuth scope rules, 2FA/CAPTCHA gates, and refresh behavior via primary docs or a 1-command probe. |
| "It's technically possible, just complex!" | **Sycophancy Trap**: Buries a fatal UX/causal/economic death sentence under polite optimism, burning tokens on a doomed build. | Name the broken premise plainly; issue `NO-GO` or an honest `PIVOT`. |
| "Let's scaffold an MVP first and see how it feels!" | **Expensive-Discovery Trap**: Builds routing, DB, and polish before testing a 5-minute Kill Shot. | Test Phase 1 first principles first; if empirical, run a <30-line disposable spike ONLY on the Kill Shot. |
| "The throwaway spike worked, let's keep building on it!" | **Spike-Creep Trap**: Throwaway code has zero architecture/boundaries and rots immediately into MVP debt. | Extract the validated fact, discard the spike, and start clean via `/sota` → `/project-bootstrap`. |
| "Let me invent 10 generic risks to look thorough." | **Manufactured-Doubt Trap**: Generic risk padding buries the 1 real Tiger and undermines trust. | Distinguish Tigers vs Paper Tigers; state plainly what holds up. |

---

## Fresh-Context Adversarial Doubt Protocol (Phase 3 Optional)

Use for high-stakes, ambiguous, or suspiciously smooth `GO` verdicts (or when user passes `deep`):
1. **Strip your own reasoning, conclusion, and enthusiasm.** Package ONLY:
   - **Idea (2–4 sentences)**: What the user proposes to build.
   - **Intended Experience / Contract**: Exact behavior, timing/latency, environment, and constraints it must satisfy.
   - **Known Primary Facts** (raw facts only, no conclusions).
2. **Adversarial Prompt to Fresh-Context Subagent**:
   > *"Assume this idea fails fundamentally in practice. Do NOT suggest how to build it and do NOT rubber-stamp it. Attack the strongest version of the concept against causality/information availability, reactive system dynamics, human perception/latency physics, platform/OS/auth walls, and unit economics. Return only concrete, falsifiable 'Fails if ___' killers, plus what genuinely holds up."*
3. **Reconcile against reality**: Classify each returned point as `Actionable Blocker`, `Real Trade-off`, `Contract Misread`, or `Noise` — never defer blindly and never dismiss valid blockers ("doubt theater").

---

## Honest Pivot Lenses (Phase 4 Rescue Toolkit)

When the original mechanism hits an unbreakable wall, test these 4 lenses before giving up — and **always disclose the exact UX difference** honestly:
- **Reactive-Native Redesign**: Drop the static/predictive abstraction and design around what information *actually* exists at the moment of commitment (e.g., on-telegraph cues after commit instead of pre-commit scrolling timelines).
- **10× Simpler Scope**: Cut the single assumption that hits the hard wall (e.g., local desktop native app instead of browser WASM; manual human-triggered step instead of blocked 2FA automation).
- **Constraint Shift / Inversion**: Change *who* or *where* the work runs (e.g., server-side observer instead of sandboxed client; opt-in curated mode instead of universal live interception).
- **Adjacent High-Value Problem**: Keep the user's underlying goal ("make combat timing easier to read / master") while replacing the broken mechanism entirely.
