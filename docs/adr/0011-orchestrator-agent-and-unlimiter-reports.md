# ADR-0011 — Orchestrator agent and The Unlimiter reports

- **Status**: Accepted (mission written by the owner and approved by them
  from The Unlimiter on 2026-12-12, PR #25)
- **Date**: 2026-12-12

## Context

The project owner drives several repositories from **The Unlimiter**, a
command center whose "superintendant" sends instructions to each repository
and reads back what was done. The owner asked for this repository to get:

- one entry-point agent, the **orchestrateur**, responsible for the whole
  repository and delegating to specialised agents;
- a file-based channel with the superintendant: an inbox
  (`.unlimiter/inbox.md`) and one mandatory JSON report per work session
  (`.unlimiter/reports/`, schema `unlimiter.report/v1`);
- project permissions for Claude Code giving full rights inside the
  repository, except force-pushes and deleting the default branch.

## Options considered

1. **Instructions in `CLAUDE.md` only** — simple, but no dedicated agent
   to delegate to and no permission settings; does not meet the request.
2. **Dedicated sub-agent + `.unlimiter/` files + project settings** (the
   owner's request) — one clear entry point, machine-readable reports for
   the command center, permissions versioned with the code.

## Decision

Option 2:

- `.claude/agents/orchestrateur.md`: sub-agent with `model: opus` and no
  `tools` field, so it inherits every available tool (Claude Code
  sub-agents documentation). Its `description` is kept verbatim in French as
  the owner wrote it; its prompt is in English (CLAUDE.md rule 4).
- `.unlimiter/inbox.md`, `.unlimiter/reports/SCHEMA.md`,
  `.unlimiter/reports/INDEX.md` and one report per session.
- `.claude/settings.json`: `allow` lists Bash, Read, Edit, Write, Glob,
  Grep, NotebookEdit and Agent; `deny` lists force-push forms and deletion
  of `claude/coding-standards-mobile-app-1d66yw`. Deny rules are evaluated
  before allow rules.

## Consequences

- Every work session must end with a report; figures that are unknown stay
  `null` and are filled in by the Unlimiter runner.
- Bash deny rules match the command text: equivalent forms (for example
  `git -C . push --force`, a command inside `sh -c`, or a full path to
  `git`) are **not** caught. They are a guardrail, not a boundary; the real
  protection of the default branch is GitHub branch protection.
  PROD: enable branch protection on the default branch (no force-push, no
  deletion).
- The default branch name is written in `settings.json`; if the default
  branch changes (for example to `develop`, see the open question in the
  first report), the deny rules must be updated.
- The list of specialised agents in the orchestrator prompt must be kept up
  to date when agents are added.
