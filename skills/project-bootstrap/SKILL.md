---
name: project-bootstrap
description: >-
  Language-agnostic playbook for scaffolding new repositories, modernizing
  project toolchains, establishing Day-0 quality floors and one-command
  verification gates, verifying that selected dependencies are used through
  their primary architectural capabilities, configuring dependency hygiene and
  24-hour release cooldowns, installing project-scoped coding agent skills,
  setting up AGENTS.md/CONSTRAINTS/OpenSpec/CI, and preparing packages or
  open-source repos for release. Loads language-specific references strictly
  on demand. Trigger whenever creating a new
  project or repo, choosing or modernizing build/lint/test/CI toolchains,
  setting up quality gates or dependency policies, installing project-scoped
  skills (.agents/skills & .claude/skills), initializing OpenSpec, or
  preparing a package/repo release. Do NOT trigger for routine feature or
  bugfix edits inside an already-configured repository.
---

# Project Bootstrap, Quality Floor & Release Foundation

Set up any new repository — regardless of language or framework — so that **from commit #1** it has modern tooling, fast mechanical quality gates, clean dependency hygiene, and clear AI-navigable boundaries.

---

## Step 1: Detect Stack & Load ONLY the Matching Language Reference

Never impose one ecosystem's conventions onto another. Identify the target language(s), runtime version, and artifact type (CLI, service, web/mobile/desktop app, published library/SDK, monorepo), then read **only** the matching reference on demand:
- **Go** → [references/go.md](./references/go.md) *(modern Go layout, `golangci-lint` v2 floor, `-race`, Makefile/`check-drift`, optional Go ecosystem stack picks)*
- **JavaScript / TypeScript** → [references/js-ts.md](./references/js-ts.md) *(modern toolchain, `pnpm` 24h cooldown, `effect.ts` guide, npm 2FA publishing)*
- **Rust / Python** → [references/rust-python.md](./references/rust-python.md) *(modern toolchain defaults, linters, audit/packaging)*
- **Any other language (Swift, C++, Zig, Java, etc.)** → verify current official modern toolchain, formatter, linter, and lockfile conventions from primary docs before scaffolding; never default to outdated legacy tooling.

---

## Step 1.5: Capability Discovery & Dependency Contract

A dependency is integrated only when its primary architectural capabilities are exercised by production code and verified through a public behavior test. An import alone never counts as integration.

For every selected framework, platform, runtime facility, or major dependency:

1. Read its repository-local `AGENTS.md` when present, official documentation, release notes, and installed declarations or source for the locked version.
2. Inspect package exports or equivalent public API listings and at least two official examples that cover the intended use. For non-package tools, inspect the authoritative command, protocol, or schema reference instead. Run a minimal local probe against the locked version for each non-trivial API claim, then keep the probe or convert it into a behavior test.
3. Build a capability matrix before implementation:

   | Capability | Official API or contract | Intended project use | Current implementation | Missing or duplicated implementation | Evidence |
   |---|---|---|---|---|---|

4. Search the repository for hand-written code that duplicates a selected dependency's documented capability. Mark each item for reuse, deletion, or an explicit exception with a reason.
5. Record architecture-affecting API choices in a short ADR. Include the exact official URL or installed source path, the locked version, and the reason for the choice.
6. Mark every unresolved claim `UNVERIFIED`. Do not treat a package name, version, import, generated file, or passing compile as evidence that a capability is integrated.

### Capability-First Rule

Reuse verified selection findings. Check complete operations and official adapters in the runtime and selected dependencies. Before writing generic infrastructure, also check maintained packages outside the initial stack. Verify the leading capability against actual project constraints. Use the verified capability when it covers the required contract. Do not hand-write a competing implementation for:

- command-line argument or option parsing
- structured input validation and decoding
- typed error or failure modeling
- dependency injection and service construction
- resource acquisition, cleanup, cancellation, or scope management
- retries, backoff, scheduling, clocks, queues, or publish-subscribe delivery
- database schema, typed queries, transactions, migrations, indexes, or relations
- serialization, protocol framing, parsing, cryptography, or other complex boundary logic

An exception must name the checked capability, explain the semantic mismatch or disproportionate cost, cite the evidence, and add a behavior test for the chosen implementation.

### First Vertical Slice

The first implementation must exercise the selected stack end to end through the public entry point. It must include the real declaration or adapter, boundary validation, service construction, resource lifecycle, typed result or failure, and the project's normal execution path. The first slice is a tracer for integration. Do not scaffold empty layers or write a parallel manual path with a promise to migrate later.

The slice may be small, but its test must prove the user-visible behavior through the same public path that production uses. A test of an isolated helper or a mock-only path does not satisfy this gate.

## Step 2: Day-0 Quality Floor & One-Command Verification (Shift Left)

An agent writes more code in an afternoon than a human reads in a week. Put the quality floor into **fast mechanical checks from day one**, not prose people forget:

1. **One-Command Fast Verification Gate**: Wire a single top-level command (e.g., `make check`, `just check`, or ecosystem task runner) that runs in seconds:
   ```
   format check → lint → typecheck / compile → unit tests → build
   ```
   Keep slow E2E suites and deep security scans in a separate command / CI stage so the inner dev loop stays fast and nobody reaches for `--no-verify`.
2. **Prevent Silent Floor Erosion**: Never silently silence lint/type errors, delete assertions, skip failing tests, or lower thresholds just to turn CI green. Fix the code, or record an explicit, time-bounded exception with rationale.
3. **AI-Navigable Repo Contract (`AGENTS.md`, symlinked as `CLAUDE.md -> AGENTS.md` where helpful)**: Keep a concise root contract documenting:
   - Exact runnable commands (with flags) for build, test, lint, format, and typecheck.
   - Directory layout & domain module responsibilities.
   - **Three-tier boundaries**: *Always do* (run verification before commit, validate at trust boundaries), *Ask first* (schema changes, new dependencies, CI changes), *Never do* (commit secrets, hand-edit lockfiles, bypass checks).
   - Add a `CONSTRAINTS.md` only when the project has concrete, tool-backed numeric budgets (e.g., latency, bundle/binary size, vulnerability floor) — never write numbers without a tool enforcing them.

---

## Step 3: Universal Dependency & Supply-Chain Hygiene

1. **Stdlib & Mature Active Packages First**: Use the standard library or actively maintained, reputable ecosystem libraries for complex domains (parsing, protocols, crypto, serialization, rendering); never add a dependency for trivial 10-line helpers.
2. **Mandatory 24-Hour Release Cooldown**:
   - Every newly added or upgraded third-party package version must be published for **at least 24 hours**.
   - Configure automatic cooldown enforcement in the package manager where supported (see language reference); otherwise verify the registry publish timestamp explicitly.
   - **First-party whitelist only**: Only the owner's own first-party scopes/orgs may be exempted from the 24h cooldown.
3. **Changelog & Lockfile Discipline**: Read upstream changelogs before upgrading; commit lockfiles cleanly; never hand-edit lockfiles.
4. **Published Library Compatibility**: When authoring a library or SDK consumed by downstream projects, keep dependency version ranges appropriately open (compatible range rather than exact pinning) so consumers can resolve latest compatible releases cleanly.

---

## Step 4: Project-Scoped Coding Agent Skills

Permanent supported coding agents: **Antigravity + Codex + Claude** (do **not** configure Pi).

- When initializing a project or adopting a major framework/dependency, run `/find-skills` to discover high-quality skills relevant to the stack.
- **Strict Project Scope**: Install project-relevant skills **inside the repository only** — **never** `-g` global install.
- Support both `.agents/skills/` and `.claude/skills/` in the repo, sharing via relative symlinks where supported:
  ```sh
  npx skills add <owner/repo> -s <skill> -a antigravity -a codex -a claude-code -y
  ```

---

## Step 5: Spec / OpenSpec Hygiene (When Used)

If the repository uses OpenSpec (or formal specs), keep specs strictly grounded in reality — never turn them into stale wishlists:
- `openspec/specs/` holds **only implemented, tested capabilities**.
- Unimplemented roadmap phases and planned work live under `openspec/changes/`.
- Archive completed changes promptly once verified.

---

## Step 6: Secrets, CI & Release Hygiene

- **Secrets & Environment Config**: Centralize local/site secrets in a dedicated, gitignored directory (never committed, never left only in chat). Commit an `.env.example` (or config schema template) documenting required variables without real values.
- **Baseline CI Pipeline**: Mirror the exact local quality gates in CI (`strict lockfile install → lint → typecheck → tests → build → security audit`), with dependency caching and zero skipped gates.
- **Public / Open-Source & Package Release Checklist**:
  - Verify `LICENSE`, accurate quickstart `README`, zero leaked internal paths/URLs/credentials; use Conventional Commits + automated changelog generation (e.g., `git-cliff` / `cliff.toml`) for versioned releases.
  - Check commit history language before making a repo public: only squash/reset history if non-English commits exist and the owner approves.
  - Always run a packaging dry-run first (`pack --dry-run` / `publish --dry-run` / archive inspection). For any interactive 2FA/OTP release step, hand the owner a single ready-to-copy command in their configured shell and allow registry propagation delay before verifying live visibility.

---

## Step 7: Dependency Capability Audit & Completion Gate

Before bootstrap is complete, produce this report for every major selected dependency:

### Dependency Utilization Report

#### Selected dependencies
- `<dependency>` `<locked version>` — `<role>`

#### Capabilities intentionally used
| Dependency | Required capability | Used API or contract | Evidence | Public behavior test |
|---|---|---|---|---|
| `<dependency>` | `<capability>` | `<API>` | `<official URL or local source path>` | `<test/command>` |

#### Existing code deleted because the dependency supersedes it
- `<path or symbol>` — `<duplicated capability removed>`

#### Capabilities intentionally not used
- `<capability>` — `<why it is outside scope or semantically unsuitable>`

#### Unverified assumptions
- `<claim>` — `UNVERIFIED: <missing evidence>`

### Bootstrap Failure Conditions

Bootstrap is incomplete if any of these is true:

- a selected framework is imported only for a trivial helper while its primary architectural capability is bypassed
- project code duplicates a documented capability of a selected dependency or runtime
- a manual parser, validator, error model, service registry, lifecycle manager, retry loop, query layer, or protocol implementation exists where the selected stack provides the required contract
- a dependency's API is used without verified documentation, declarations, source, and a local probe for the locked version
- the first vertical slice does not reach the public production entry point
- the public behavior test does not fail when the observable contract is broken
- required capability evidence is missing or marked `UNVERIFIED` without an explicit exception

A dependency is integrated only when its primary architectural capabilities are exercised by production code and verified through a public behavior test. An import alone never counts as integration.
