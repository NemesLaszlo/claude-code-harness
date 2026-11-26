---
name: setup-agents
description: "Set up or update the Claude Code Harness in a workspace (a folder of one or more git repos). Backs up the current setup, copies the generic skills, agents, scripts and settings, writes the workspace's AGENTS.md sections, REVIEW.md and root CLAUDE.md from what the workspace already knows, removes duplicated rules, and prunes local permissions. Use when the user says setup agents, add the harness, update the harness, roll out the harness, or starts a new workspace."
argument-hint: "[workspace path] [path-to-harness]"
disable-model-invocation: true
---

# Set up or update the harness in a workspace

**Arguments:** $ARGUMENTS

The harness path defaults to `claude-code-harness` under `~/Projects/_Personal` or next to the workspace; ask if it
cannot be found. The workspace is usually a plain folder holding several repos; its root `CLAUDE.md`, `AGENTS.md`,
`REVIEW.md` and `.claude/` live outside every repo. Nothing here commits, pushes, branches or stashes.

Several workspaces can be set up in parallel, one agent each: each keeps its scratch files in its own folder
(`<scratchpad>/<workspace name>/`), never a shared one, so one rollout's drafts never land in another's files.

## 1. Back up

Copy the current setup to `~/.claude-setup-backups/<workspace name>/<YYYY-MM-DD>/`: the root `CLAUDE.md`,
`AGENTS.md`, `REVIEW.md`, `.mcp.json`, `.claude/` (without `worktrees/`), and every sub-repo's `CLAUDE.md` and
`.claude/`. Say that the backup keeps whatever secrets the old local settings held, so it is deleted once they are
rotated. Never back up inside the workspace's repos.

## 2. Read what the workspace knows

Before writing anything, read: the root and sub-repo `CLAUDE.md` files, `AGENTS.md` (above all its repo-specific
sections), every agent and skill that differs from the harness (`git diff --no-index`), the two or three most recent
plans under `_Plans/` (their constraints, decisions and verification lists hold the real rules), each repo's remote
host and default branch (`bash .claude/scripts/repos.sh` once copied; never print remote URLs, which can hold
credentials), and the last 30 commits of the main repos (how work lands). The customizations are the workspace's
knowledge: keep every rule, move it to its one home (step 5), drop only exact duplicates and stale references.

## 3. Local permissions, before the new settings

The harness's `settings.json` asks the owner before anything reads `settings.local.json` (it is where credentials
pile up), so prune the local files first, before that rule is in place. Rewrite every `settings.local.json` (root and sub-repos) to the short list the work needs: the
workspace's check commands, MCP tools in use, `WebSearch`. Drop one-off command lines, anything holding a credential,
and broad allows (`git *`, `powershell:*`, `cmd.exe:*`, `node *`, `python *`, `docker:*`, `curl:*`, `sqlcmd *`,
`az *`, `kubectl delete/apply/exec`, `helm install/uninstall`, `rm -rf`). Delete `.bak` copies once the backup holds
them. Report which credentials were removed (kind and where, never the value) so the owner can rotate them.

## 4. Copy the generic files

From the harness, replacing the old copies:

- `.claude/scripts/repos.sh`
- `.claude/skills/`: `start-work`, `plan-feature`, `review-plan`, `implement`, `review-code` (with `scripts/` and
  `lenses.md`), `finish-work`, `investigate`, `security-scan`, `code-structure`, `unslop` (with `LICENSE`)
- remove skills the harness no longer has: `new-feature`, `ship`, `review`, `cross-review`, `fix-issues`,
  `greploop`, `explore`, `before-and-after`, `evidence-driven-testing`. A workspace's customized copy of one of
  them is read first: its project rules move into `REVIEW.md` or `AGENTS.md` (step 5), never lost.
- `.claude/agents/`: the agents the workspace uses (keep its set; add none it did not have unless asked). Each agent
  file is the harness body plus, at the end, a short `## Project notes (<workspace>)` section: the stack facts and
  patterns that agent needs and no other file holds, then one line pointing at `AGENTS.md` and the sub-repo
  `CLAUDE.md` for commands and invariants. Project-only agents (an integration or extension agent) are kept and
  aligned to the same frontmatter rules: `model` (fable for read-only, opus for builders), `disallowedTools: Edit,
  Write, NotebookEdit` on read-only agents, `color`.
- `.claude/settings.json` from the harness, plus workspace-specific `Read(...)` denies for its secret files (for
  example `appsettings*.json` where `AGENTS.md` forbids opening them) and allows for its read-only check commands.
- `.mcp.json` from the harness for .NET or Azure workspaces; `.claude/settings.local.json.example`.
- Docs and the internet, in every workspace: allow `WebFetch`, `WebSearch`, `mcp__context7`, `mcp__microsoft-learn`
  and `Bash(curl *)`, so planning and building read documentation freely.
- Docker, for a workspace whose features or tests run containers: allow `Bash(docker *)` and
  `Bash(docker-compose *)`; put the prune commands, `docker volume rm`, `docker login` and `docker push` under
  `ask`. Add the "Docker for tests" rule to `AGENTS.md`, Local test infrastructure: any image a test needs
  (database engines, an SMTP catcher such as Mailpit or smtp4dev, Azurite, MinIO, WireMock), containers named
  `<product>-test-<purpose>` on localhost ports and removed afterwards, mail only to the local catcher.
- git rules name each repo: `Bash(git -C Backend status*)`, never `Bash(git -C * status*)`. A `*` before the git
  subcommand also approves options such as `-c`, which can run any command, and Claude Code warns about it.
- Kubernetes, for a workspace with a Helm chart and minikube tests: allow `Bash(kubectl *)`, `Bash(helm *)`,
  `Bash(minikube *)` and `Bash(bash <chart repo>/test-local/*)`; put `kubectl config use-context/set-context/
  delete-context/set-cluster`, `kubectl get/describe secret` and `minikube delete` under `ask`.
- `.claude/review-scope.conf` when the workspace needs it: `summarize <glob>` for generated files beyond the
  defaults in `scope.sh` (regenerated clients, generated XML docs), `full <glob>` for a file the defaults summarize
  but people edit by hand (a hand-extended `autogenerated.ts`). Never summarize migrations' Up/Down files.
- C# code intelligence, for a workspace with C# code: check `csharp-ls --version` (install with
  `dotnet tool install --global csharp-ls --version 0.28.0`; 0.29 and later need the .NET 11 SDK) and that
  run `claude plugin install csharp-lsp@claude-plugins-official --scope project` from the workspace root (it
  records the install for this workspace and writes the `enabledPlugins` entry; rerunning it is harmless; run it
  after `settings.json` is copied, since it merges into that file). Then make sure `.claude/settings.json` has:
  `"enabledPlugins": { "csharp-lsp@claude-plugins-official": true }` and `"extraKnownMarketplaces":
  { "claude-plugins-official": { "source": { "source": "github", "repo": "anthropics/claude-plugins-official" } } }`,
  and the `csharp-ls` line to `AGENTS.md`, Environment quick reference. The same pattern fits TypeScript
  (`typescript-lsp`, binary `typescript-language-server`) when the owner wants it.
- `.gitattributes` is not needed at the workspace root (it is not a repo); the scripts are copied with LF endings.

## 5. One home for every rule

| Kind of rule | Home |
|---|---|
| the loop, landing rules, models, evidence | `AGENTS.md` top sections, from the harness unchanged |
| layout, commands and checks, hard invariants and one-way doors, environment, local test infrastructure | `AGENTS.md` repo-specific sections |
| review questions, sensitive areas, project lenses (what a reviewer must look for in this product) | `REVIEW.md` |
| code patterns, architecture and conventions of one repo | that repo's `CLAUDE.md` |
| what one agent needs to do its job | that agent's Project notes |
| Claude Code specifics, the agent table, skill-to-agent table | root `CLAUDE.md` (`@AGENTS.md` first) |

Write `AGENTS.md` from the harness template plus the workspace's sections; `REVIEW.md` from the harness template,
with project lenses taken from the workspace's invariants, its customized review skills and its plans' constraints
(for example: every provider's migration, menu visibility, the header and antiforgery rule, zero-config upgrades,
contracts with integration scripts at customers); the root `CLAUDE.md` as a short workspace index. In the sub-repo
`CLAUDE.md` files remove only what now has its home elsewhere, and fix contradictions by checking the code or
`package.json`, never by guessing; say which file kept which version. Sub-repo `CLAUDE.md` files are tracked: they
stay uncommitted for the owner.

## 6. Check and report

- `bash .claude/scripts/repos.sh` runs from the workspace root without errors.
- `bash .claude/skills/review-code/scripts/scope.sh new .local/review/setup-check paths <a small folder>` produces a
  pack; then delete `.local/review/setup-check`.
- The copied scripts have LF endings, counted by bytes: `tr -cd '\r' < .claude/scripts/repos.sh | wc -c` prints 0
  (and the same for `scope.sh` and `review.workflow.js`). Do not use `grep -c $'\r'`: in this shell it can count every
  line. If any count is above 0, convert with `sed -i 's/\r$//' <file>`.
- Every JSON file parses; no file references a removed skill or agent (`grep -rn` for the removed names).
- Report: what was copied, removed and rewritten; which rules moved where; contradictions fixed; credentials found;
  what the owner must do (rotate, review the sub-repo `CLAUDE.md` diffs, commit them when happy).
