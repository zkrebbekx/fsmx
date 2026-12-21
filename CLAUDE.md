# CLAUDE.md

Guidance for AI assistants and contributors working in this repository.

## What this is

`fsmx` is a small, type-safe finite state machine for Go. States, events and the
owning model are user-supplied type parameters (`Machine[S, E, M]`), so the API is
checked at compile time, the transition table is validated once at `Build`, and
the machine can render itself as a Mermaid `stateDiagram-v2`. It has **zero
runtime dependencies** — keep it that way.

## Architecture

| File         | Responsibility                                                       |
| ------------ | -------------------------------------------------------------------- |
| `fsm.go`     | `Machine`, `New`, `NewFor`, `Stateful`, `Fire`/`Can`/`Available`/`Init`, errors, the mental-model package doc.|
| `builder.go` | `Builder`: `Transition`/`Guard`/`OnEnter`/`OnExit`/`OnTransition`/`Build`.|
| `field.go`   | `Field[S]`, an embeddable state holder (satisfies `Stateful`, pairs with `NewFor`).|
| `mermaid.go` | `Mermaid` / `MermaidFor`: render the machine as a state diagram.     |
| `docs/concepts.md` | Concept-by-concept guide (the canonical explanation).          |
| `examples/order`   | The guide as a runnable program (`go run ./examples/order`).   |

Two constructors: `NewFor[S,E,M Stateful[S]]` (model carries state — embed `Field`
or implement `GetState`/`SetState`) is the documented default; `New` takes explicit
get/set accessors for mapping onto a DB column without methods. `NewFor` is just
`New` with the accessors wired to the interface.

The machine is immutable after `Build` and safe to share across goroutines; the
only mutation is to the model passed to `Fire` (the caller's to synchronise).
State access goes through the `get`/`set` accessors, never reflection, so the
state can live in a DB column, a struct field, or an embedded `Field`.

## Lint and checks

CI fails on any finding. Fix the code; do not add a `//nolint` or a config
exception without a written reason next to it. Run `make check` before you commit.

| Check | What it enforces |
| --- | --- |
| `golangci-lint` (`.golangci.yml`, pinned v2.16.0) | Correctness, security, style, modern Go, and complexity limits: gocognit 20, nestif 4, funlen 80 lines or 50 statements, at most 3 results and 8 parameters, no boolean control-flag parameters, no package-level variables except sentinel errors. depguard allows only the modules each package imports today. |
| `ast-grep` (`.ast-grep/rules`) | Tests use Given/When/Then `Convey` blocks, with no `t.Run` and no `time.Sleep`. Library code has no `panic` (except `New*`/`Must*`), `context.Background`, `log`, `os.Getenv`, or matching on error text. `cmd/` and `examples/` are programs and are exempt. |
| `go mod tidy -diff`, `gofmt -s -l`, `go vet`, `go fix -diff` | The module is tidy, the code is formatted, and the modernizers have nothing to change. |

Each ast-grep rule has examples in `.ast-grep/tests`. After you change a rule,
run `ast-grep test --skip-snapshot-tests`.

A configuration exception that stays has a reason, written next to it in
`.golangci.yml`:

- revive `unhandled-error` ignores writes to `strings.Builder` and
  `bytes.Buffer`, which never fail, and `fmt.Fprint*` into them.
- gocritic `hugeParam` is off: a config struct passed by pointer becomes
  mutable for no gain.
- gocritic `emptyFallthrough` is off: exhaustive needs every enum value named,
  and a value that shares the default's handling is written as
  `case X: fallthrough`.
- exhaustive checks `switch` statements, not map literals: a map keyed by an
  enum is often a set, not a full mapping.
- gocognit replaces cyclop and revive's complexity rules: a flat dispatch
  switch is easy to read.
- modernize `omitzero` is off: it changes JSON output.
- Test files may exceed the complexity limits, and may dot-import goconvey.
- `forbidigo` allows `fmt.Print*` and `os.Exit` in `cmd/` and `examples/`.

## Coding standards

Follow the Go standard library style. Document every exported identifier with a
doc comment beginning with its name (`revive` enforces it). Comment the *why*,
not the obvious.

- Errors wrap the sentinels `ErrNoTransition` / `ErrGuard` / `ErrConfig` with `%w`.
  Every error that `Build` returns wraps `ErrConfig`.
- Programmer mistakes (bad transition table, nil callbacks) are surfaced by
  `Build`, not by `Fire`. `Fire` only returns runtime outcomes.
- Keep the surface small: one obvious way to declare a machine and to fire it.

## Testing

- BDD `Convey` Given/When/Then ([goconvey](https://github.com/smartystreets/goconvey))
  — the required style for all tests.
- Runnable `Example` functions double as documentation.
- New behaviour needs tests; don't let coverage regress.

## Commits

[Conventional Commits](https://www.conventionalcommits.org). Subject imperative,
≤ ~72 chars; body explains *why* when non-obvious.
