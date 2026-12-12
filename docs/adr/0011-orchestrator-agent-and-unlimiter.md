# ADR-0011 — Orchestrator agent and The Unlimiter reporting

- **Status**: Accepted (mission approved by the project owner through
  The Unlimiter on 2026-12-12, PR #25)
- **Date**: 2026-12-12

## Context

The project owner drives several repositories from "The Unlimiter", a
command center whose superintendant sends instructions to each repository and
reads back what was done. The owner asked (PR #25) to install in this
repository:

- an `orchestrateur` Claude Code subagent, entry point for any global request,
  above any future specialised agent;
- an inbox (`.unlimiter/inbox.md`) for the superintendant's instructions;
- a mandatory machine-readable report per work session
  (`.unlimiter/reports/`, schema `unlimiter.report/v1`);
- project permissions in `.claude/settings.json` giving the agent every right
  inside the repository, while forbidding force-push and deleting the default
  branch.

The first run (PR #25) could not write under `.claude/`; this decision
completes it.

Verified facts (Claude Code documentation, code.claude.com/docs/en/permissions
and /sub-agents, 2026-12-12):

- In a subagent file, omitting `tools` makes the agent inherit every tool
  available to subagents; `model: opus` is a valid alias.
- In `permissions`, a bare tool name (`"Bash"`) allows every use of the tool;
  deny rules are evaluated first and an allow rule cannot override them.
- A Bash rule matches the command text only: the documentation states that a
  deny rule "isn't a security boundary around the program" (for example
  `git -C . push --force` is not matched by `Bash(git push --force *)`).

## Options considered

1. **Agent + inbox + reports + broad project permissions with deny rules**
   (requested) — the orchestrator works without permission prompts and the
   owner gets a uniform report across repositories; deny rules only catch the
   usual command forms.
2. **Same, without broad permissions** (prompt on each tool use) — safer but
   unusable from an unattended runner.
3. **Same, plus a PreToolUse hook blocking force-push** — stronger, but adds
   a script to maintain; not requested.

## Decision

Option 1. Files:

- `.claude/agents/orchestrateur.md` — no `tools` field (all tools),
  `model: opus`. Its `description` is kept in French, verbatim as given by the
  owner; the rest is in English (CLAUDE.md rule 4).
- `.claude/settings.json` — `allow`: `Bash`, `Read`, `Edit`, `Write`, `Glob`,
  `Grep`, `NotebookEdit`. `deny`: the usual forms of `git push --force`,
  `-f`, `--force-with-lease`, `--force-if-includes`, `+refspec`, `--mirror`,
  and deleting the default branch
  (`claude/coding-standards-mobile-app-1d66yw`) locally or on the remote.
  Network tools (`WebFetch`, `WebSearch`) are not pre-allowed: the
  orchestrator must not assume network access.
- `.unlimiter/inbox.md`, `.unlimiter/reports/SCHEMA.md`,
  `.unlimiter/reports/INDEX.md` and one JSON report per session.

## Consequences

- Any Claude Code session in this repository (not only the orchestrator)
  gets these permissions once the workspace is trusted.
- The deny rules are a guardrail, not a guarantee. **PROD: enable branch
  protection on GitHub for the default branch (no force-push, no deletion)**,
  which is the real control.
- If the default branch is renamed (e.g. to `develop`, an open question of
  the first report), the deny rules naming it must be updated.
- The orchestrator's list of specialised agents must be updated whenever an
  agent is added to `.claude/agents/`.
