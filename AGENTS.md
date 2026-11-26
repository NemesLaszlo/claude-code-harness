# Agent workflow

How work happens in this workspace, for any person or coding agent (Claude Code, Cursor, Codex and others read
`AGENTS.md`; Claude Code imports it from `CLAUDE.md`). A workspace is usually a plain folder holding several git
repos (`Backend/`, `Frontend/`, ...); the skills in `.claude/skills/` handle that. Drop this file into a workspace
with the `.claude/` folder and `REVIEW.md`, and fill in the repo-specific sections at the bottom.

## The loop

Every code change runs this loop. The skills run without being asked: start-work before the first edit, review-code
after the last one, finish-work before anything is called done.

| Step | Skill | What happens |
|---|---|---|
| Start | `start-work` | Reads every repo's state, checks nothing else is in flight, sizes the change. Small: build it. Otherwise: `plan-feature` drafts `_Plans/<topic>-YYYY-MM/PLAN.md`, `review-plan` reviews it until approved, the owner approves. No code before that. |
| Build | `implement`, or directly for a small change | One builder agent per task, each with its test; the owner's go between tasks. Actions own the "why/when", a service layer the reusable "how" (`code-structure`). |
| Review | `review-code` | Automatic after building. Scope resolved with git; depth by size and risk (light, standard on fable and opus, deep); gaps hunted as much as bugs; every finding refuted with quoted evidence; fixes through the builder agents; the delta re-reviewed until clean. |
| Finish | `finish-work` | Docs moved, every repo's checks with their numbers, review clean for this exact working tree, evidence for every claim, a report with proposed commit messages. Commits only when the owner asks. |

Also: `investigate` (root cause, read-only, before fixing a bug you do not understand), `security-scan` (before a
deploy that touches a sensitive area), `unslop` (every piece of text a person will read).

| Size | Path |
|---|---|
| Small: one repo, a few files, no schema, contract, auth or sensitive area | start-work (sizes it) → build → review-code (light) → finish-work |
| Plan: anything else | start-work → plan-feature → review-plan → owner approves → implement → review-code → finish-work |
| Unknown cause | investigate first, then the plan path |

`REVIEW.md` holds the questions every review answers, the workspace's sensitive areas and its project lenses. A "no"
to a question blocks the change, unless the owner accepts it with the reason recorded.

## How a change lands

- Work on the branch each repo is on, usually its default branch. Do not create, switch or delete branches; the owner
  does that.
- Nothing is committed or pushed unless the owner asks. Until then the working tree may be the only copy of the
  work: never stash, reset, clean or check out over it.
- A commit holds one coherent change with its tests and docs, staged by name (`git add -- <files>`), never `-A`.
  The subject says what changed, in the imperative; the body says why. No plan, task or finding ids; no AI
  co-author trailers, "Generated with" lines or session links: commits are the owner's.
- Push only when asked: `git pull --rebase` first, rerun the checks if it brought changes. Never force-push.
- A shared library or submodule is changed in its own repo and pushed first; the repos that use it then bump it.
- A conflict that cannot be resolved confidently stops the work and is reported, never guessed.

## Plans

Plans live in the workspace's `_Plans/`, outside every repo: one folder per change, `<topic>-YYYY-MM/`, with
`PLAN.md` (required), `DECISIONS.md`, `HANDOFF.md`, `review/`, `evidence/` and `changelog.txt`
(`.claude/skills/start-work/plan-template.md`). A done folder moves to `_Plans/_Done/` on the owner's word and is a
record, not a spec. Resuming work starts with `HANDOFF.md`; owner decisions in `DECISIONS.md` are not reopened.
Plan, task and finding ids never leave the plan folder.

## Evidence

A claim that something works points at its proof:

- a test that fails without the change, with the suite's pass count before and after;
- for UI: before and after screenshots (Playwright MCP), or a live checklist with each item's result;
- for APIs: the request and response pair (status, headers that matter, body), with secrets cut;
- for everything else: the measured number or the output pair.

Capture the before state while reproducing a bug, before fixing it. Save evidence under the plan's `evidence/` (or
`.local/evidence/<task>/` without a plan); copy what is worth keeping out of `.playwright-mcp/`. Screenshots that show
people's data stay local. Say plainly what was not verified and why.

## Models

Agents that plan, investigate or review correctness run on **fable**; agents that build and edit files, and the
design side of reviews, run on **opus**. A review's serious findings are refuted by the model that did not find them.
Small changes and re-review rounds use one reviewer, to keep the cost in line with the risk. When fable's quota is
out, name opus for the run and the record says the second opinion was lost.

## Working together

- Several agents may share a workspace. Uncommitted changes that are not yours belong to someone: never overwrite,
  stage or revert them; ask.
- One build or test run per repo at a time: parallel `dotnet` or `npm` runs collide on `bin/obj` and caches. Review
  agents read; they never build.
- A worktree is scratch only (`git worktree add --detach`), removed when done; it never holds the real work.
- Dev-server ports, databases and caches are shared: confirm a port answers your process before trusting it, and
  never run migrations or schema experiments against a shared database without the owner's go.
- Lockfile conflicts are resolved by regenerating, never by hand.

## Writing for humans

Apply `unslop` to anything a person will read: commit messages, reports, plans, docs, comments, the closing reply.
It strips AI tells (em dashes, filler, hedging, puffery, bold-label lists) and swaps fancy words for plain ones.

## Never

- Write code for a plan-size change before the plan is approved, or call work done before `review-code` is clean.
- Commit, push, branch, stash, reset or clean without the owner asking.
- Read or print secrets: `.env`, user secrets, keys, connection strings, tokens. Never put one in code, a test, a
  log, a plan, a commit, a permission rule or a shell command line. A .NET app's `appsettings*.json` is the
  exception to reading: a feature may need a new settings block there, so it is read and edited like code, but a
  secret value in it (a password, a key, a token) never leaves the file, and a new secret setting ships empty with
  the real value in user secrets or the environment.
- Weaken a test, an analyzer, a warning setting or a review step to make a change pass.
- Change a hard invariant or one-way door below without the owner's decision recorded.

## Repo-specific sections

Fill these in when dropping this file into a workspace. Every rule is written once, here or in a sub-repo's
`CLAUDE.md` (code patterns of that repo), and the agents and skills point at it instead of copying it.

### Layout

| Repo | What | Default branch | Remote |
|---|---|---|---|

### Commands and checks

### Hard invariants and one-way doors

### Environment quick reference

### Local test infrastructure

## Skill sources

| Skill | Source |
|---|---|
| `start-work`, `plan-feature`, `review-plan`, `implement`, `review-code`, `finish-work`, `investigate`, `security-scan` | this collection |
| `code-structure` | adapted from [michaelshimeles/skills](https://github.com/michaelshimeles/skills) |
| `unslop` | vendored from [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) (MIT); frontmatter edited so agents apply it unprompted |
