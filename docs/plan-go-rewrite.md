# Plan: Rewrite Pokédex in Go

## Where we are

- Repo: `SamMartin92/pokedex`, public, default branch `main`
- Current stack (as on `main`): Python, with `models.py` and a SQLite database
  (`mydb.db`) checked into the repo, a `controllers/` directory, a small
  JavaScript front end (`index.js`), static `assets/`, a `Procfile` (Heroku)
  and Gitpod config. The README is long (25 KB) and includes a flow chart.
- Last real activity was 2022, with one later commit in April 2024 that
  created the database file. Treat the Python code as the spec, not as code
  to preserve: read it, port its behaviour, then delete it.

## Goal

A Go rewrite of the same Pokédex that is easier to run, easier to read and
easier to change than the Python version — one small binary, no Python
runtime, no checked-in database file, and the same features the Python app
already has.

Non-goals for this rewrite:

- No new features in the first pass. Parity first, features second.
- No database migration to a hosted database. SQLite stays, but it moves
  out of the repo and into a local data file created at runtime.
- No framework churn. Standard library first; add a dependency only when
  it clearly earns its place.

## What the app does (to confirm against the Python code)

Before writing Go, confirm each of these by reading `models.py`,
`controllers/`, `index.js` and the README, and tick them off in the plan:

1. What a "Pokémon" record holds (name, number, types, stats, sprite/image).
2. How records are created, read, updated and deleted.
3. How search / listing works (by name? by number? by type?).
4. Where the data comes from — entered by hand, seeded, or fetched from an
   external API.
5. What the front end shows and what it calls on the back end.
6. What the `Procfile` was actually running in production.

Anything the Python code does that is not on this list is either dead code
to drop or a feature to add deliberately in a later phase — never silently
ported.

## Phases

### Phase 0 — Read and record (no Go yet)

- Read every Python file and the README. Note each endpoint / behaviour
  in a short checklist in this file.
- Decide the seed data: what ships with the app, and where it lives
  (a `seed/` SQL or JSON file, not a binary `.db` in git).
- Write the API contract first: the routes and the JSON shapes, in
  `docs/architecture.md`, before any handler code.

Done when: the checklist is complete and the API contract is written down.

### Phase 1 — Skeleton

- `go mod init` (module `github.com/SamMartin92/pokedex`).
- `cmd/pokedex/main.go`: starts the server, reads `PORT` and the database
  path from the environment, nothing else.
- `internal/` packages (see `docs/architecture.md`).
- `go build ./...` and `go vet ./...` pass. A `/healthz` endpoint answers.
- A `.gitignore` that keeps the runtime database and binaries out of git.
- Delete `mydb.db` from the repo once the seed replaces it.

Done when: the app builds, starts, and answers `/healthz`.

### Phase 2 — Data layer

- SQLite via `modernc.org/sqlite` (pure Go, no CGO) or `mattn/go-sqlite3`
  if CGO is acceptable — decide once, document why, in the architecture doc.
- Migrations: numbered SQL files in `migrations/`, applied in order at
  startup. No hand-edited database files.
- One repository per entity, with plain methods (`Get`, `List`, `Create`,
  `Update`, `Delete`). No SQL in handlers.
- Seed data loaded from `seed/` on first run only.

Done when: the app starts on an empty database, seeds it, and the data
survives a restart.

### Phase 3 — HTTP API

- `net/http` with `http.ServeMux` (Go 1.22+ routing). No web framework.
- Handlers are thin: parse input, call the store, write JSON. That is all.
- Routes mirror the Python app's behaviour, under `/api/`.
- Errors are JSON with a stable shape (`{"error": "..."}`) and honest
  status codes: 400 bad input, 404 not found, 500 something broke.
- `GET /api/pokemon`, `GET /api/pokemon/{id}`, `POST`, `PUT`, `DELETE`,
  plus whatever search the Python app actually had.

Done when: every route in the API contract works against a real database.

### Phase 4 — Front end

- Keep the existing front end working against the new API first.
  Port `index.js` and `assets/` as-is if they already talk HTTP; change
  only the URLs they call.
- Only then tidy it: one page, one script, no build step unless the
  page genuinely needs one.

Done when: the app looks and behaves like the Python version in a browser.

### Phase 5 — Tests and polish

- Unit tests for the store (in-memory SQLite) and for handlers
  (httptest, no live server).
- `go test ./...`, `go vet ./...`, `gofmt -l .` all clean.
- A short README section: how to run it locally in three commands.
- A pull request per phase, each short enough for a human to review
  in one sitting (see `CLAUDE.md`).

Done when: the Go app does everything the Python app did, and the
Python code is gone.

## Phase 6 (later, separate PRs) — only after parity

- Search improvements, pagination, caching, deployment (replace the
  `Procfile` with a Dockerfile or a single-binary deploy).
- Anything else goes in its own plan, not smuggled into the rewrite.

## Risks

- **Behaviour nobody remembers.** The Python app is old and barely
  documented. If a behaviour cannot be confirmed from the code, ask
  rather than guess, and write the decision down.
- **The checked-in database.** `mydb.db` is binary and its contents are
  the only copy of some data. Export its contents before deleting it.
- **Scope creep.** A rewrite is the worst time to add features. Parity
  first.
