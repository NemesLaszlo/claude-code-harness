# Claude Code Harness

@AGENTS.md

AGENTS.md (imported above) owns the loop, the landing rules and the repo-specific sections. This file holds only
what Claude Code needs on top of it.

## Rules

- Run the loop without being asked: `start-work` before the first edit of a code change, `review-code` after the
  last one, `finish-work` before saying anything is done. Say in one line which step you are on.
- Query **Context7 MCP** (or Microsoft Learn for .NET and Azure) before answering or coding against a library,
  framework, SDK, API, CLI tool or cloud service, even without being asked.
- Models: agents that plan, investigate or review correctness run on **fable**; agents that build and edit files,
  and the design side of reviews, run on **opus** (AGENTS.md, Models). Never downgrade an agent to sonnet or haiku
  without asking.
- C#: questions about a symbol (definition, callers, implementations, unused code) go to the LSP tool (`csharp-ls`,
  through the `csharp-lsp` plugin) first; grep is for text in config, docs and strings. Reviewers use it to refute
  or confirm a finding about callers.
- Builders do the building: a task or a fix goes to its builder agent (`implement`, `review-code` step 6), not the
  main context, unless it is a one-line change.
- Ask questions as a choice of options with a recommendation first, one decision at a time.
- Apply `/unslop` to every commit message, report, plan, doc edit and comment you write.
- After editing this file or AGENTS.md, ask the owner to run `/doctor prompt-audit` to catch conflicts.
- This repo itself is the harness's source: a change to it goes on a branch and a pull request the owner merges.

## Agents

Research-only agents cannot edit files (`disallowedTools`). Clean Code Architect, Backend Architect and Frontend
Developer preload the `code-structure` skill.

| Agent | File | Role | Model |
|---|---|---|---|
| Feature Planner | `.claude/agents/engineering/feature-planner.md` | Three-phase plan drafting (read-only) | fable |
| Clean Code Architect | `.claude/agents/engineering/clean-code-architect.md` | Quality implementation, refactoring, DeepDive handoffs, .NET 10 | opus |
| DeepDive | `.claude/agents/engineering/deepdive.md` | Root cause analysis (read-only) | fable |
| Security Vulnerability Scanner | `.claude/agents/engineering/security-vulnerability-scanner.md` | Security audit (read-only) | fable |
| Backend Architect | `.claude/agents/engineering-additional/backend-architect.md` | APIs, data, scaling | opus |
| Frontend Developer | `.claude/agents/engineering-additional/frontend-developer.md` | Angular 20+, React, Vue, accessibility | opus |
| Mobile App Builder | `.claude/agents/engineering-additional/mobile-app-builder.md` | React Native, Flutter | opus |
| AI Engineer | `.claude/agents/engineering-additional/ai-engineer.md` | LLM features, Agent SDK, MCP, Claude Code harnesses | opus |
| DevOps Automator | `.claude/agents/engineering-additional/devops-automator.md` | CI/CD, infrastructure, pipelines | opus |
| Rapid Prototyper | `.claude/agents/engineering-additional/rapid-prototyper.md` | MVPs and spikes | opus |
| UI Designer | `.claude/agents/design/ui-designer.md` | Design systems, component specs | fable |
| UX Researcher | `.claude/agents/design/ux-researcher.md` | Research and synthesis (read-only) | fable |

## Which skill runs which agent

| Step | Skill | Agents |
|---|---|---|
| Start | `start-work` | main context; `plan-feature` (forked Feature Planner) drafts, `review-plan` reviews |
| Start | `review-plan` | fresh reviewers: light (opus), standard (fable + opus), deep (workflow); refuters on the other model |
| Build | `implement` | Backend Architect, Frontend Developer, DevOps Automator, AI Engineer, Clean Code Architect or a project agent, per task |
| Review | `review-code` | fresh reviewers as in `review-plan`; fixes by the builder agent that owns each file |
| Finish | `finish-work` | main context |
| Any | `investigate` | forked DeepDive |
| Before deploy | `security-scan` | forked Security Vulnerability Scanner |

## Hand-offs between agents

- Bug: DeepDive (`investigate`) → Clean Code Architect, with the handoff as its brief → `review-code`.
- Security: Security Scanner (`security-scan`) → the builder that owns each file → `review-code`.
- Design: UX Researcher → UI Designer → Frontend Developer.
- Architecture: Backend Architect → Clean Code Architect.
- Prototype: Rapid Prototyper → Backend Architect or Frontend Developer.

Skill details live in README.md and each skill's SKILL.md.
