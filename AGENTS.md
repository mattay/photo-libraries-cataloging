# AGENTS.md

Guidance for coding agents working in this repository.

## What this project is

`photologue` catalogues photo libraries spread across volumes (Dropbox,
external drives). It collects file stats, EXIF metadata and checksums into a
local SQLite catalogue, then classifies masters, copies, filtered and ignored
images so duplicates can be cleaned up. **The photo libraries and the
catalogue are irreplaceable data**: the tool analyses and classifies, and must
never modify or delete original photos.

## Layout

- `src/photologue/` — the package: `main.py` (docopt CLI), `exif.py`,
  `catalogue.py` (SQLite), `config.py`, plus the `files`, `images` and
  `clean` logic. Flat modules and packages coexist (`clean.py`/`clean/`,
  `files.py`/`files/`) — the layout is mid-restructure; trace imports, not
  filenames, before editing.
- `config.yml` — the user's library configuration: volumes, extensions,
  ignore rules and cleanup camera rules. Personal configuration, not sample
  data.
- `run.sh` — task runner: `collect`, `process`, `cleanup` (dispatch
  commented out in `run.sh`, falls through to help), `summary`,
  `clearlogs`, `lint`, `test`, `profile` (unsafe: hardcodes a real volume).
- `tests/` — pytest suite; volume paths appear only as string fixtures.
- `catalogue/`, `logs/`, `reports/` — generated output; gitignored, never
  commit it.

## Commands

- Tests: `./run.sh test` (or `poetry run pytest`; coverage is enabled in
  `pyproject.toml`)
- Lint: `./run.sh lint` (mypy + flake8 on `src`). CI blocks only on flake8
  `E9,F63,F7,F82`; the rest are warnings — but keep mypy clean.
- Setup: `poetry install`; system tools (exiftool, sqlite with pcre regex,
  yq) are documented in `README.md`.
- CI: GitHub Actions on PRs to `develop` — flake8 + pytest on macOS.

## Git workflow

- **Never commit to `develop` (default branch) or `MASTER`.** Every change
  lands via branch → PR → review → merge; PRs target `develop`.
- **Work in a worktree, never another session's checkout.** The repo root is
  bare; `main`, `develop`, `test` and the `issue-*` directories are existing
  worktrees that may hold in-flight work. Create your own with
  [worktrunk](https://worktrunk.dev) (`wt` is installed):
  - `wt switch -c <branch>` — create branch + worktree; one worktree per task
  - `wt switch <branch>` — return to an existing worktree
  - `wt remove [<branch>]` — remove when done; deletes the branch if merged
  - Clean up finished worktrees and branches; never leave stale ones behind.
- **One branch and worktree per task, per session.** Before starting, check
  `wt list` and any other agents working in this repo. Never commit to,
  rebase, or reset a branch another session is working on; if your task
  overlaps theirs, coordinate or ask the user first.
- Meaningful commit messages. No force-push, rebase, or reset of shared
  branches without asking.
- Deliver through the no-mistakes gate (`no-mistakes axi run --intent
  "<what the user set out to accomplish>"`); it validates, pushes and opens
  the PR. Don't hand-push and hand-create PRs around it.

## How to work

No cowboy work. Quality over speed.

1. **Behaviour changes start from a GitHub issue.** Bugs, features, and
   changes to classification rules or output formats: open an issue first
   stating the problem, observed behaviour or data, and how you'd know it is
   fixed. The issue states the problem, not the design; the PR references the
   issue it solves (existing `issue-*` branches follow this). Housekeeping
   that leaves behaviour unchanged — refactors, formatting, docs, CI, test
   additions — goes straight to a PR.
2. **Understand before editing.** Read the code around the change and trace
   its callers first. If the task is ambiguous, ask — never guess intent.
3. **Bugs are fixed test-first.** Before fixing a bug or error, write a
   failing test that reproduces it against the real behaviour (a fixture
   plus expectation), then fix the code until it passes. A change with no
   failing test cannot demonstrate that it solved the problem.
4. **One change, one concern.** No drive-by edits: no reformatting, renames,
   "tidying", or silent fixes of unrelated code. Spotted problems get
   reported, not silently fixed.
5. **Match the existing style.** Small, deliberate codebase — reuse existing
   patterns. No new dependencies, frameworks, or abstractions without asking.
6. **No shortcuts.** No TODOs, stubs, placeholders, hardcoded fallbacks, or
   swallowed errors. If genuinely blocked, say so and stop.
7. **Verify before claiming done.** Run `./run.sh test` and `./run.sh lint`
   after every change and report the actual result. Nothing is "done" that
   has not been run.
8. **Ask before destructive actions**: deleting files, resetting or
   force-pushing branches, closing PRs, touching anything outside this repo —
   above all anything touching photo volumes or the catalogue database.
9. **Comments are evergreen documentation.** Describe the code as it is, not
   how it got there. Issue and PR numbers belong in commit messages and PR
   bodies, never in code or comments.

## Data & safety contract

1. **Never run `collect`, `process`, `cleanup`, `summary` or `profile`
   against real libraries.** `collect`/`process`/`cleanup`/`summary` scan the
   personal volumes configured in `config.yml`; `profile` hardcodes a real
   personal volume in `run.sh` and feeds `collect files`. Only the user runs
   real imports; agents work through tests and synthetic fixtures.
2. **Tests stay offline and hermetic.** No exiftool or stat against real
   photos, no external volumes, no network, no dependence on the user's
   catalogue. Real volume paths may appear as string fixture data, never as
   live scan targets.
3. **Don't edit `config.yml` or `.env` unless the task asks.** Both are
   tracked personal configuration. Never add credentials to the repo;
   report exposed secrets instead of silently "fixing" them.
4. **Classification semantics are deliberate.** Master/copy/ignore decisions,
   extension sets and the cleanup `camera_rules` in `config.yml` encode real
   library decisions. Changing them is a behaviour change: issue first, and
   update the affected fixtures in the same change.
