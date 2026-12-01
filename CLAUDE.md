# CLAUDE.md

Guidance for anyone (human or AI) working on this repo.

## What this is

A Pokédex, rewritten in Go. The Python version is the spec: port its
behaviour, do not redesign it mid-rewrite. See
`docs/plan-go-rewrite.md` for the plan and `docs/architecture.md` for
how the code is laid out. If the plan and the code disagree, the plan
is wrong — fix the plan, or ask, before changing the code to match a
stale document.

## Code must be readable

This is the first rule, and it outranks cleverness, brevity and speed.

- Write code a tired human can read at 11pm. Short functions, plain
  names, no clever tricks.
- A function does one thing. If you cannot describe it in one short
  sentence, split it.
- Name things for what they are, not what they do in passing:
  `pokemonByID`, not `getData` or `doThing`.
- No abbreviations a newcomer would have to guess. `pokemon`, not `pkmn`.
- Comments explain *why*, not *what*. If the code needs a comment to
  explain what it does, rewrite the code first.
- No commented-out code. Delete it; git remembers.
- Keep the standard library first. A new dependency needs a reason
  stated in the PR, not just in a comment.
- `gofmt` everything. `go vet` clean. No warnings left for the next person.

## Pull requests must be short and understandable to a human reviewer

- One PR does one thing. A rewrite lands in small phases (see the plan),
  not in one giant PR.
- A PR a human cannot review in one sitting is too big. Split it.
- The PR description says, in plain words: what changed, why, and how
  to check it works. No auto-generated filler.
- Keep the diff focused. No drive-by reformatting, no unrelated fixes,
  no files touched "while I was there".
- If a change needs context a reviewer would not have, put it in the
  PR description, not in a chat message somewhere else.
- Tests go in the same PR as the code they test. A PR with behaviour
  changes and no tests needs a reason, stated in the PR.

## How to work here

- Branch from `main`. Branch names: `muse/<short-description>`.
- Never commit directly to `main`.
- Never commit a database file, a binary, or a secret. The runtime
  database lives outside the repo.
- Run before opening a PR:

```sh
gofmt -l .
go vet ./...
go test ./...
```

All three must be clean.

- Do not add features during the rewrite. Parity first; new ideas go
  in an issue, not in a rewrite PR.
- If the Python code's behaviour is unclear, ask rather than guess,
  and write the answer down in the plan or the architecture doc.
