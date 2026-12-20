# Go Bootstrap Reference (On-Demand)

Load this file **only** when bootstrapping, modernizing, or configuring a Go repository. Apply ecosystem library picks **strictly when the project actually needs that capability** — never pull web/DB/queue frameworks into a small CLI or pure library.

---

## 1. Modern Go Baseline & Repository Layout

- **Modern Go & Pure-Go Bias**: Target the current installed Go toolchain; prefer pure-Go implementations (`CGO_ENABLED=0` friendly, e.g., `modernc.org/sqlite`, `ebitengine/purego`) whenever CGO is unnecessary so cross-compilation and builds stay fast and self-contained.
- **Standard Layout**:
  - `cmd/<app>/` — minimal entry points (wiring & CLI flags only; keep business logic out of `main`)
  - `internal/` — domain packages not exported as public API
  - Root package or `pkg/` — only when intentionally authoring a reusable Go library with a stable public import surface
- **Tool Pinning**: Prefer Go `tool` directives in `go.mod` or pinned `go run <pkg>@<version>` inside `Makefile` targets rather than relying on unpinned global binaries.

---

## 2. Day-0 Quality Floor (`Makefile` + `golangci-lint` v2)

### Self-Documenting `Makefile`
Wire `.DEFAULT_GOAL := help` with concise targets:
- `make test`: `go test -count=1 -race ./...` (always `-count=1` to bypass stale test cache + `-race`)
- `make lint`: `golangci-lint run ./...`
- `make check`: runs `test`, `lint`, `go vet ./...`, and (when codegen exists) **`check-drift`** (regenerates artifacts in a temp snapshot and asserts zero uncommitted drift)
- Security / CI gates: `govulncheck ./...` and fuzz targets (`go test -fuzz=... -fuzztime=...`) for parsers/codecs/crypto.

### Curated `golangci-lint` v2 Config (`.golangci.yml`)
Start from `version: "2"` with `linters.default: none` and enable an explicit, high-signal set scaled to project type:
- **Core floor (every Go repo)**: `govet`, `staticcheck`, `ineffassign`, `unused`, `errcheck`, `errorlint`, `exhaustive`, `modernize`, `unconvert`, `unparam`, `misspell`, `revive`, `gocritic`.
- **Services / HTTP / DB / Concurrent apps (add as applicable)**: `bodyclose`, `contextcheck`, `containedctx`, `noctx`, `nilerr`, `nilnesserr`, `sloglint`, `sqlclosecheck`, `rowserrcheck`, `gosec`, `gochecknoinits`.
- Exclude generated code strictly (`exclusions.generated: strict` + generated paths), and relax complexity/gosec rules only for `_test.go` where genuinely justified — never blanket-disable linters across production code.

---

## 3. Preferred Go Ecosystem Picks (Capability-Driven Only)

Reach for stdlib first (`net/http`, `log/slog`, `context`, `errors`, `testing`, `encoding/json`, `slices`/`maps`). When a project genuinely needs more, prefer these proven, idiomatic packages (always verifying >= 24h release maturity & changelog):

| Capability Needed | Preferred Go Choice | Notes |
|---|---|---|
| **Code-First HTTP + OpenAPI** | `github.com/danielgtaylor/huma/v2` | Single source of truth: export `api/openapi.yaml` directly from Go handlers to drive typed client generation |
| **Typed SQL & Migrations** | `sqlc` (v2: `omit_unused_structs: true`, `emit_empty_slices: true`) + `goose/v3` | Explicit SQL in `internal/db/migrations` + `internal/db/queries`; zero ORM magic; guard with `check-drift` |
| **Embedded SQL DB** | `modernc.org/sqlite` | Pure-Go SQLite without CGO |
| **Transactional Background Jobs** | `github.com/riverqueue/river` | Durable queue on Postgres or SQLite (`riversqlite`) |
| **WebSockets** | `github.com/coder/websocket` | Context-native, minimal API |
| **Exact Monetary Arithmetic** | `github.com/shopspring/decimal` | Never use `float64` for money |
| **YAML Config** | `go.yaml.in/yaml/v4` | Official maintained successor |
| **Built-In Auto-TLS** *(only if app serves public HTTPS directly)* | `github.com/caddyserver/certmagic` | Make TLS mode configurable (`off` / `auto` / `manual`) for deployments behind reverse proxies/CDN |
| **MCP Servers** | `github.com/modelcontextprotocol/go-sdk` | Official Go MCP SDK |
| **Go Native Desktop UI** *(when building Go desktop apps)* | `mygo` / `mygoui` / `mygoicons` / `mygostack` | Owner's native Go UI ecosystem |

---

## 4. Go CI & Dependency Hygiene

- **CI Workflows**: Run `go test -count=1 -race ./...`, `golangci-lint run ./...`, `go vet ./...`, `check-drift` (if codegen exists), `govulncheck ./...`, and cross-platform `GOOS`/`GOARCH` builds (`linux/amd64`, `linux/arm64`, `darwin/arm64`) as applicable.
- **Dependency Hygiene**: Keep `go.mod`/`go.sum` tidy (`go mod tidy`); check release timestamps (>= 24h) and upstream changelogs before bumping versions.
