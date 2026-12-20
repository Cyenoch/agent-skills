---
name: e2e-verification
description: >-
  Guides designing, auditing, and running high-signal end-to-end (E2E) tests,
  high-fidelity local verification for the real subsystems a project actually
  ships, root-cause fixing of E2E failures without retry band-aids, strict
  fresh-evidence completion gates, and batching autonomous verification before
  human-only handoffs. Trigger whenever planning or auditing E2E test suites,
  testing stateful or infrastructure-backed flows, debugging flaky/failing E2E
  runs, or preparing final verification handoffs. Do NOT trigger for isolated
  pure-function unit tests (use tdd instead).
---

# End-to-End Verification & Real-Fidelity Testing

Design and execute E2E verification that proves real user journeys work end-to-end, catches production regressions rather than echoing mocks, stays simple to read, and enforces **fresh evidence before any completion claim**.

**Scope Discipline**: Verify **only** the subsystems and capabilities the project actually ships — never invent extra infrastructure layers, protocols, or test harnesses for features the product does not have.

---

## The Iron Law: Fresh Verification Evidence Before Any Claim

```
NO COMPLETION OR "PASSING" CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

Before stating tests pass, a bug is fixed, or verification is complete:
1. **Identify** the exact command(s) that prove the claim.
2. **Run** the full command fresh *after the final edit* (never cite pre-edit runs, partial checks, or "should pass").
3. **Read** the full output, exit code, and pass/fail/skip counts (`0 failed, 0 skipped` for a green suite).
4. **For bug fixes / regression tests**, confirm **Red → Green** (verify the test fails before the fix or with the fix reverted, then passes after the fix).
5. **Report** exact commands and observed counts, plus an explicit list of anything left unverified.

Read [references/verification-patterns.md](./references/verification-patterns.md) for the test-boundary fidelity matrix, flake root-cause triage tree, browser/runtime isolation hygiene, and verification red flags.

---

## 1. Business Leaf-Node Coverage & Simple Structure

- **Cover every real business leaf node**: Enumerate the real user, operator, and external-caller outcome paths (happy outcomes + critical error/rejection/permission leaves + state-transition boundaries) and assert each leaf's observable outcome end-to-end.
- **Keep E2E tests flat, linear, and immediately readable**: Avoid deep custom test DSLs, multi-layer abstraction mazes, or clever meta-helpers that obscure what a test actually checks.
- **Keep local mock/debug surfaces lean**: If a project includes a local test harness or debug panel, keep only the minimal controls needed to drive real scenarios and keep E2E green — remove flashy or redundant panels.

---

## 2. High-Fidelity Local Verification (Anti-Mock-Echo-Chamber)

Never stub out the riskiest real boundary when a lightweight, deterministic local real equivalent exists:
- **Real boundaries over author-written fakes**: Exercise real persistence/migrations/queries, real HTTP/IPC/CLI boundaries, real auth/permission checks, and real subprocess lifecycles instead of in-memory fakes written by the same author.
- **Local protocol-compatible stand-ins for external infrastructure**: Only for external protocols/services the project genuinely depends on, prefer lightweight local protocol-compatible servers/containers/emulators over skipping that boundary or hitting live external quotas.
- **Strict run isolation & deterministic teardown**: Give each test run isolated state (fresh temp dir, isolated DB/schema, ephemeral ports, isolated browser profile) and deterministically clean up child processes, background workers, and timers on pass or fail.

---

## 3. Flake & Failure Root-Cause Protocol (Zero Retry Band-Aids)

When an E2E test fails or flakes, **diagnose the root cause before touching a single line of test code**:
1. **Production Defect?** Ask immediately: *Would a real user or real client hit this exact failure (race condition, burst rate-limit on real cold load, missing readiness check, unhandled timeout, resource leak)?* If yes → **fix the production root cause**. Never mask a real bug with test-only retries, arbitrary `sleep()` calls, or loosened assertions.
2. **Test-Harness Synchronization Bug?** If the failure is purely test timing (asserting before async state, network response, or font/layout settles) → replace blind sleeps with deterministic condition/event/readiness waits.
3. **Environment / State Contamination?** If tests pass alone but fail together → fix shared mutable state, port collisions, or incomplete teardown.

---

## 4. Autonomous Convergence & Single Batched Human Handoff

- **Run autonomous checks continuously to convergence**: Complete unit/race tests, lint/typecheck, build, full E2E (`0 failed, 0 skipped`), and visual screenshot/DOM checks (across relevant viewports/themes for UI changes) without stopping mid-way to ask the user.
- **Single batched human handoff**: Collect everything that genuinely requires human physical presence (real mobile device, OS password/Keychain prompt, interactive 2FA/OTP, live third-party console verification) into **one** concise final handoff with ready-to-copy commands in the user's shell.
- **Verification Ledger (Always End With)**:
  - Exact commands executed + observed exit code and `pass / fail / skip` counts
  - Artifacts/screenshots verified (if applicable)
  - Explicit **Unverified Scope** (what could not be run locally and why)
