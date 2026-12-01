# Architecture: Pokédex (Go rewrite)

## Overview

A small Go web app. One binary, one SQLite database file, one HTML page
with a little JavaScript. It does what the old Python app did, with
fewer moving parts.

```
Browser ── HTTP ──► Go server (net/http)
                        ├── handlers   (parse input, write JSON)
                        ├── store      (SQLite, one repo per entity)
                        └── seed       (first-run data)
```

## Stack

| Piece | Choice | Why |
|---|---|---|
| Language | Go | Single binary, fast startup, strong stdlib |
| HTTP | `net/http`, `http.ServeMux` (Go 1.22+) | No framework needed for a handful of routes |
| Database | SQLite, file on disk | Same as the Python app; no server to run |
| SQLite driver | `modernc.org/sqlite` (pure Go) | No CGO, builds anywhere; revisit only if it proves slow |
| Migrations | Numbered SQL files in `migrations/` | Applied in order at startup, no manual DB edits |
| Front end | Static HTML + `index.js`, served by Go | Keeps the existing page; no build step |
| Tests | `go test`, `httptest`, in-memory SQLite | No live server or real database needed |

No TypeScript. No ORM. No web framework. Add a dependency only when
the standard library genuinely cannot do the job, and say why in the
PR that adds it.

## Layout

```
.
├── cmd/pokedex/main.go        # Entry point: config, wiring, server start
├── internal/
│   ├── httpapi/               # Handlers only: parse, call store, write JSON
│   │   ├── handlers.go
│   │   └── errors.go          # One JSON error shape for the whole API
│   ├── store/                 # SQLite access, one file per entity
│   │   ├── sqlite.go          # Open, migrate, close
│   │   └── pokemon.go         # Pokemon repository: Get/List/Create/Update/Delete
│   └── seed/                  # Seed data loading (first run only)
├── migrations/                # 0001_create_pokemon.sql, ...
├── seed/                      # seed data (SQL or JSON)
├── web/                       # Static front end: index.html, index.js, assets/
├── docs/
│   ├── plan-go-rewrite.md
│   └── architecture.md        # This file
├── CLAUDE.md
├── go.mod
├── go.sum
└── README.md
```

Rules for the layout:

- `cmd/pokedex/main.go` wires things together. It contains no business
  logic and no SQL.
- Handlers contain no SQL. If a handler needs data, it calls the store.
- The store contains no HTTP. It returns Go values and errors, never
  HTTP status codes.
- Anything in `web/` is served as static files. The Go server does not
  generate HTML.

## Data model

The model mirrors what the Python app stored. Confirm the exact fields
against `models.py` before freezing this; the list below is the starting
point, not the final word.

```go
type Pokemon struct {
    ID     int64  `json:"id"`
    Number int    `json:"number"` // Pokédex number
    Name   string `json:"name"`
    Types  []string `json:"types"`
    // Stats, sprite URL, description: add only what the Python
    // app actually stored. Do not invent fields.
}
```

Storage notes:

- One table per entity, with a migration per change. Never edit a
  migration that has already been merged.
- The runtime database file lives outside the repo (default
  `./data/pokedex.db`, overridable with `DATABASE_PATH`). It is never
  committed. The old `mydb.db` is deleted once its contents have been
  exported into `seed/`.
- Types are stored in a small join table or as JSON in one column —
  pick the simpler one for the queries the app actually runs, and
  note the choice here when it is made.

## API

Base path `/api`. All responses are JSON. Errors are always:

```json
{ "error": "pokemon not found" }
```

| Method | Route | What it does |
|---|---|---|
| GET | `/healthz` | Liveness check, returns `{"ok": true}` |
| GET | `/api/pokemon` | List Pokémon (search/pagination as the Python app had) |
| GET | `/api/pokemon/{id}` | One Pokémon by id or number |
| POST | `/api/pokemon` | Create one |
| PUT | `/api/pokemon/{id}` | Update one |
| DELETE | `/api/pokemon/{id}` | Delete one |

Confirm each route against the Python controllers before building it.
If the Python app had no route, do not invent one in the rewrite.

## Configuration

Environment variables only, with sensible defaults:

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8080` | Port the server listens on |
| `DATABASE_PATH` | `./data/pokedex.db` | Where SQLite lives |
| `STATIC_DIR` | `./web` | Where the front end lives |

No config files. No secrets in the repo.

## Running it

```sh
go run ./cmd/pokedex
# or
go build -o pokedex ./cmd/pokedex && ./pokedex
```

Then open `http://localhost:8080`.

## Testing

- Store tests use an in-memory SQLite database (`:memory:`). They
  never touch the real data file.
- Handler tests use `httptest` against the real handlers and a test
  store. No live server.
- `go test ./...`, `go vet ./...` and `gofmt -l .` must all be clean
  before a PR is opened.

## Deployment

The old `Procfile` (Heroku) is retired with the Python code. The Go
app deploys as a single binary plus its migrations and `web/` files.
Pick the host in Phase 6; do not let deployment choices leak into
the rewrite phases.
