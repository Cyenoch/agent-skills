# JavaScript / TypeScript Bootstrap Reference (On-Demand)

Load this file **only** when bootstrapping, modernizing, or configuring a JavaScript / TypeScript project.

---

## 1. Preferred Modern Local Stack

Unless the existing repository mandates another stack, default to:
- **Runtime / Package Manager**: `pnpm` (or `bun` where appropriate), `Vite+` (`vp`)
- **Language & Quality**: `TypeScript` (strict mode), `oxlint`, `oxfmt`, `vitest`
- Prefer `oxlint` + `oxfmt` + `vitest` + `vp` over legacy ESLint/Prettier/Webpack/Jest setups on greenfield or modernized repos.
- Wire a single fast check script (e.g., `pnpm check`: `oxfmt --check && oxlint && tsc --noEmit && vitest run`).

---

## 2. 24-Hour Cooldown in `pnpm`

Configure in `pnpm-workspace.yaml` (or `.npmrc` matching installed pnpm version):

```yaml
minimumReleaseAge: 1440
# Optional — ONLY for the owner's own first-party scopes:
# minimumReleaseAgeExclude:
#   - "@your-org/*"
```

Never add third-party packages to `minimumReleaseAgeExclude`.

---

## 3. npm Publishing with 2FA / OTP

- Non-interactive `npm publish` fails with `EOTP` when 2FA is enabled, and `pnpm publish` can return registry `404` on certain scoped packages.
- Always dry-run packaging first (`npm pack --dry-run` or `pnpm --dir <pkg> pack`), inspect the tarball file list, then provide the owner one ready-to-copy command (in their shell) for interactive 2FA publish:
  ```sh
  pnpm --dir <pkg> pack && npm publish <tarball>.tgz --access public
  ```
  *(In Fish shell, join with `; and`.)*
- Allow brief npm registry propagation time before confirming live version visibility.

---

## 4. `effect.ts` Adoption Guide (When It Fits)

In non-trivial JS/TS backends, CLIs, workers, or API clients, leverage `effect.ts` primitives instead of hand-rolling fragile glue:

| Need | Effect Primitive | Why |
|---|---|---|
| Dependency injection & wiring | `Context.Tag` + `Layer` | Explicit dependency graph, clean test swapping without global monkey-patching |
| Deterministic resource cleanup | `Scope` / `Effect.acquireRelease` | Guarantees sockets, handles, temp dirs, locks, and child processes close on error/interruption |
| Typed domain failures | `Data.TaggedError` | Exhaustive compile-time error handling separating expected failures from defects |
| Trust-boundary validation | `Schema` | Single source of truth for runtime decoding, encoding, and static TypeScript types |
| Retries, backoff & cron | `Schedule` / `Cron` | Composable, cancellable, jittered retry and scheduling policies |
| Concurrency & streaming | `Stream` / `Queue` / `PubSub` / `Fiber` | Structured concurrency, backpressure, and interruption safety |
| Deterministic time tests | `TestClock` | Test timeouts, retries, TTLs, and schedules instantly without real-timer flakes |

**Where NOT to force `effect.ts`**:
- Plain synchronous pure functions (keep them plain TypeScript — no `Effect.sync`/`Effect.gen` ceremony).
- Ordinary UI rendering components (keep Effect at service/client/lifecycle boundaries).
- Tiny one-off scripts (<50 lines) needing none of the primitives above.
