# Claude Code Harness

A Claude Code setup for workspaces of one or more git repos: **12 agents**, **10 skills**, and one loop that takes a
change from a plan to a clean, evidence-backed report. Claude runs the loop without being asked. The review hunts
for gaps as much as for bugs, refutes every finding before reporting it, and fixes and re-reviews until clean. Work
stays on each repo's own branch and nothing is committed or pushed until the owner asks.

## The loop

| Step | Skill | What happens |
|---|---|---|
| Start | `start-work` | Reads every repo's state, checks nothing else is in flight, sizes the change. Non-trivial work gets a plan in `_Plans/<topic>-YYYY-MM/`: `plan-feature` drafts it, `review-plan` reviews it, the owner approves |
| Build | `implement` | One builder agent per task, each task with its test and the owner's go |
| Review | `review-code` | Scope resolved with git; light, standard (fable + opus) or deep tier by size and risk; every finding refuted with quoted evidence; fixes through the builders; the delta re-reviewed until clean |
| Finish | `finish-work` | Docs, every repo's checks with their numbers, a clean review for this exact working tree, evidence, a report with proposed commit messages; commits only when asked |

Also: `investigate` (forked DeepDive, root cause), `security-scan` (forked scanner, before deploy), `code-structure`
(actions vs service layer), `unslop` (plain prose in every message, plan and doc).

## Why the review works the way it does

- `REVIEW.md` lists yes-or-no questions; a "no" blocks. Lenses
  (`.claude/skills/review-code/lenses.md`, plus project lenses in `REVIEW.md`) look for what is missing: a planned
  step not done, a provider's migration left out, docs that now lie, a weakened check.
- Every finding must survive a refutation: a reviewer quotes the line that proves or kills it. Serious findings
  get a fresh refuter on the other model, minor ones three voters. Refuted findings stay in the record; a refuter
  that fails leaves its finding unverified, never refuted.
- Security, the invariants, data loss and the harness itself are never fixed
  without a yes, and a blocker there is never waived.
- The scope comes from git, not a description: `scope.sh` writes a closed file list and the diff, works on uncommitted
  work across several repos, withholds secret files, and snapshots each round so the next one reviews only the
  delta.
- Cost follows risk. A small fix gets one opus reviewer (two agents in all). A medium change gets fable on
  correctness and opus on design. The deep tier (one agent per lens, roughly 15 to 30 agents) is opt-in. Re-review
  rounds always use one reviewer.

## Install into a workspace

Run `/setup-agents <workspace>` (copy `user-skills/setup-agents` to `~/.claude/skills/` first). It backs up the
current setup, copies the generic files, writes `AGENTS.md`'s repo-specific sections, `REVIEW.md` and the root
`CLAUDE.md` from what the workspace already knows, puts every rule in one home, and prunes local permissions.

```
workspace/
├── AGENTS.md          # the loop, landing rules, models, evidence + layout, commands, invariants
├── REVIEW.md          # review questions, sensitive areas, project lenses
├── CLAUDE.md          # @AGENTS.md + agent and skill tables
├── .mcp.json          # Microsoft Learn (Context7 lives at user level)
├── _Plans/            # one folder per change; _Done/ when finished
├── Backend/  Frontend/  ...   # the repos, each with its own CLAUDE.md
└── .claude/
    ├── settings.json  # no attribution, secret reads and destructive git denied, read-only git allowed
    ├── scripts/repos.sh
    ├── agents/
    └── skills/        # start-work plan-feature review-plan implement review-code finish-work
                       # investigate security-scan code-structure unslop
```

## Agents

Agents that plan, investigate or review correctness run on **fable**; agents that build, and the design side of
reviews, run on **opus**. Read-only agents cannot edit (`disallowedTools`). See [`CLAUDE.md`](CLAUDE.md) for the
table and the hand-offs. Create new ones from `agent-template.md`.

## Requirements

git and bash (Git for Windows on Windows). No `gh`, `jq` or `ffmpeg` needed. The scripts run on bash 3.2 or later and never print line-ending warnings.

## Sources and licenses

| Skill | Source | License |
|---|---|---|
| `start-work`, `review-plan`, `review-code`, `finish-work` | adapted from the WriteableFileProviders harness | see upstream |
| `code-structure` | adapted from [michaelshimeles/skills](https://github.com/michaelshimeles/skills) | see upstream |
| `unslop` | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) | MIT (in folder) |

See [LICENSE](LICENSE) for the rest.
