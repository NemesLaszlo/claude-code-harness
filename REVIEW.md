# Review

What every review of a change to this workspace checks, whoever does it: the owner, Claude (`review-plan`,
`review-code`) or another tool. Each point is a yes-or-no question. A "no" blocks the change, unless the owner
accepts it with the reason recorded. Fill in the bracketed parts when dropping this file into a workspace; delete a
question that cannot apply, never one that is inconvenient.

## Always

1. **Checks.** Do the build (no new warnings) and the tests pass for every repo the change touches, with the counts
   recorded (`AGENTS.md`, Commands and checks)? For what cannot be tested locally (`AGENTS.md`, Local test
   infrastructure), does the report say how it was checked instead, or that it was not?
2. **The plan.** Does the change do what its plan says, all of it and only that, with every departure in the plan's
   Progress log?
3. **Invariants.** Does the change leave the hard invariants and one-way doors in `AGENTS.md` alone, or does the plan
   name the one it changes and the owner's decision?
4. **Tests.** Is new behaviour covered by a test that fails without it? Is a bug fix pinned by a test that reproduced
   the bug? Do the tests clean up what they create?
5. **Secrets.** No keys, tokens, passwords or connection strings in code, comments, settings, tests, logs, plans or
   permission rules?
6. **Docs.** Did the docs that describe the change move with it: comments on changed members, the sub-repo
   `CLAUDE.md`, `AGENTS.md` when a rule or command changed, user docs, the changelog line? Do code, tests and docs
   explain themselves, with no plan, task or finding ids?
7. **Dependencies.** Is each new or bumped package needed, free of known advisories, and under a licence that fits
   how the product ships?
8. **Evidence.** Does every claim in the report point at a test, a capture or a measured number (`AGENTS.md`,
   Evidence)?

## When the change touches them

- **Data and migrations:** a migration for every database provider, safe to run unattended against production data,
  and its rollback stated? Persisted enums only appended to?
- **Contracts:** API routes, request and response shapes, status codes and headers unchanged, or changed with the
  owner's decision? The generated client regenerated, not hand-edited? The other repos that consume it updated?
- **Auth and permissions:** every new endpoint, job and query authorized and scoped to its tenant or workspace?
- **Deletes, overwrites, background jobs:** can a failure half way leave data lost or half-written? Can a job run
  twice when two instances run?
- **The harness:** a change to `AGENTS.md`, `REVIEW.md`, `CLAUDE.md`, `.claude/`, analyzers or CI changes how every
  other change is checked. Does it keep every check at least as strict?

## Sensitive areas

On top of those in `.claude/skills/review-code/lenses.md` (security, the invariants, data loss, the harness): [the
workspace's own, e.g. licensing, billing, the integration scripts deployed at customers]. A finding here is never
fixed without the owner's yes, and a blocker here is never waived.

## Project lenses

Lenses only this workspace needs, applied by every review on top of the generic ones. Each heading names its group:
`(correctness)` runs on fable, `(design)` on opus. A lens says when it applies, whether it applies to plans too, and
what to look for, like the lenses in `.claude/skills/review-code/lenses.md`.

### [example-lens] (correctness)

Applies when: [what in the scope]. Applies to plans: yes.

[What to look for, and what makes it a blocker.]
