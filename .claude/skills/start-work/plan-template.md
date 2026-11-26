# Plan folder

A non-trivial change gets a folder in the workspace's `_Plans/`, named `<topic>-YYYY-MM` (the month it started), for
example `_Plans/s3-upload-list-permission-2026-11/`. When the work is done and the owner says so, the folder moves to
`_Plans/_Done/`. A done plan is a record of what was decided and why at the time, not a spec to keep current.

| File | Holds | Written by |
|---|---|---|
| `PLAN.md` | the plan, below | `plan-feature`, then edits from `review-plan` and the owner |
| `DECISIONS.md` | the owner's decisions, dated, one line each with the reason; "do not reopen" | the main session, when the owner decides |
| `HANDOFF.md` | where the work stands: done, in progress, next step, numbers (test counts, warnings), what is not verified. Read first when resuming | the main session, at every stop |
| `review/` | `plan-review.md`, `code-review.md` (every round, every finding with its status) | `review-plan`, `review-code` |
| `evidence/` | before and after captures, request and response pairs, test output, measured numbers | `implement`, `finish-work` |
| `changelog.txt` | the changelog lines the change adds, as they will ship | `finish-work` |

Only `PLAN.md` is required. A small fix gets the short form: Defect, the fix, size and risk, owner decisions needed.

## PLAN.md

Fill every section. "None" is an answer; a blank is not. Plan, task and finding ids (`T3`, `P5`) live in this
folder only, never in code, tests, commits or docs.

```markdown
---
title: <a plain imperative sentence, which can become the commit subject>
status: draft            # draft, approved, in-progress, done
repos: <the sub-repos it touches, e.g. Backend, Frontend>
approved_at:
---

# <title>

## Goal

What is true when this is done, and why it matters. In scope; out of scope.

## Decisions

| Decision | Who, when | Why |
|---|---|---|

## What the code says

The facts the plan rests on, each with `file:line`: the classes, endpoints, tables, settings and tests that exist
today and what they do. Validated against the code, not memory.

## Design

How it works: what it adds or changes in each repo, the data model, the API shape. The alternatives considered and why
this one.

## Contracts and compatibility

The hard invariants and one-way doors (AGENTS.md) it touches; API, generated client, stored data, configuration and
shared-library changes, and who consumes them; migrations (every provider) and whether they roll back. Or "none".

## Tasks

Ordered; each buildable and checkable on its own.

| # | Task | Agent | Files | Proven by |
|---|---|---|---|---|
| T1 | | Backend Architect | | the test or check that fails without it |

## Edge cases

| Case | Expected behaviour | Covered by |
|---|---|---|

## Verification

The checks that run (AGENTS.md, Commands and checks), the live checks as a checklist (`- [ ]`), the evidence each
produces (into `evidence/`), and what cannot be tested here and how it is checked instead.

## Docs

The docs that change with it: sub-repo CLAUDE.md, AGENTS.md, user docs, the changelog line.

## Risks

| Risk | Mitigation | Resolved or accepted (by whom) |
|---|---|---|

## Validation

Written by `plan-feature`: the Feature Planner's three phases, each PASS, PASS WITH WARNINGS or BLOCKED, with the
warnings accepted and the open questions.

## Plan review

Written by `review-plan`: the tier, the models, the date, the verdict, and a pointer to `review/plan-review.md`.

## Progress log

Dated lines as the work moves: what landed, what changed from the plan and why.
```
