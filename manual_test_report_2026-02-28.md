# Manual Test Report (2026-02-28)

Repo: `chemitaro/spec-dock-trial-20260228-active-checkout`

## Purpose

- End-to-end manual testing of `spec-dock` runtime installed into a GitHub repository.
- Regression verification for the fix: `active set --checkout` must **not** update active when checkout is refused (dirty working tree).
- Additional coverage: `sync --github`, `deps check`, `import`, `--gh-limit` degradation.

## Setup

- Local runtime installed from the tool repo (no uvx at runtime):
  - `PYTHONPATH=src python -m spec_dock.cli init <repo> --no-skill`

## Test Cases / Results

### T-01: `active set --checkout` must be atomic on failure

1) Create local initiative/epic + GitHub-linked issue (working tree becomes dirty)
- `./spec new initiative --title "Active Checkout Initiative"` -> `init-local-00001`
- `./spec new epic --initiative init-local-00001 --title "Active Checkout Epic"` -> `epic-local-00001`
- `./spec new issue --epic epic-local-00001 --title "Active Checkout Issue One"` -> `iss-00001 (github #1)`

2) Run checkout while dirty
- `./spec active set 1 --checkout`
- Expected: exit!=0 and **no active update**
- Observed: exit=1 and `spec-dock/.agent/active.json` was NOT created/updated

### T-02: `active set --checkout` succeeds on clean tree

- Commit spec tree, then:
  - `./spec active set 1 --checkout`
- Observed:
  - `ok (active set)` and `ok (active checkout)`
  - branch: `iss-00001-active-checkout-issue-one`

### T-03: deps guard + unblock via GitHub CLOSE

- Create blocker issue: `./spec new issue ...` -> `iss-00002 (github #2)`
- Add dependency:
  - `iss-00001/deps.json = {"schema_version":1,"depends_on":[2]}`

Checks:
- `./spec deps check 1 --github --json` -> blocked (exit=3)
- `./spec active set 1 --github` -> blocked (exit=1), active unchanged
- `./spec active set 1 --github --force` -> allowed with warnings

Unblock:
- `gh issue close 2 --reason completed`
- `./spec deps check 1 --github --json` -> ready=true (exit=0)

### T-04: `sync --github` and `deps.todo.puml`

- `./spec sync --github --no-update-active`
- Confirmed:
  - `.agent/index.json/tree.json/deps*.{json,puml}` generated
  - `deps.todo.puml` excludes done nodes (after #2 is CLOSED)

### T-05: `import` (initiative/epic/issue)

- Create source issues via `gh issue create`:
  - `#3` for issue import
  - `#4` for initiative import
  - `#5` for epic import

- Import:
  - `./spec import issue 3 --title "Imported Issue Three"` (parent resolved from active)
  - `./spec import initiative 4 --title "Imported Initiative Four"`
  - `./spec import epic 5 --initiative init-00004 --title "Imported Epic Five"`

- `./spec validate` -> ok

### T-06: `--gh-limit` degradation

- `./spec sync --github --gh-limit 1 --no-update-active`
- Observed: warning `gh_index_incomplete` and unknown fallback.

## Notes / Findings

- `init` currently installs `spec-dock/scripts/__pycache__/spec-dockcpython-312.pyc` (tracked). This looks like an accidental build artifact and is likely better excluded from assets.
- URL targets intentionally ignore owner/repo and parse issue number only (documented). This remains a UX/safety footgun in multi-repo usage.

## Verdict

- Regression fix (atomic `active set --checkout`) is confirmed: **PASS**.
- Major GitHub + deps flows: **PASS**.

