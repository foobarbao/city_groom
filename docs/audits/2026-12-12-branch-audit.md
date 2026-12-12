# Audit of branches ahead of the default branch (2026-12-12)

Read-only audit. No branch was deleted, renamed, modified or merged.
Compared by **file content** (tree diff), not only by commits, because PRs
#28 and #29 were squash-merged.

Default branch: `claude/coding-standards-mobile-app-1d66yw` (head `6589802`).

## Important findings

- **The default branch is not `main` and not `develop`.** Relative to the
  default branch: `main` is 127 commits behind (0 ahead); `develop` is 106
  behind and 4 ahead. `CLAUDE.md` / `CONTRIBUTING.md` say pull requests go to
  `develop`, but `develop` lacks the orchestrator, `.unlimiter/` files and
  the style sheet. **Decision for the owner:** which branch is the real
  integration branch, and should the default be realigned.
- The request mentioned 6 branches; **9** are ahead of the default branch
  (see the table). The "6" count seems to be the dashboard's.
- The `unlimiter/*` branches are a repeated attempt at the same two tasks
  (orchestrator = PR #28, style sheet = PR #29). Their content is merged in
  the default branch, in more recent form.

## Classification

| Branch | +/- vs default | Verdict |
|---|---|---|
| `unlimiter/54-open-pr-25-…` | +5 / -2 (2 own commits) | **Already integrated.** All 11 files are byte-identical to the default branch (PR #28). |
| `unlimiter/64-lis-et-respecte-…-ag` | +3 / -2 | **Already integrated.** All 7 files identical to the default branch (PR #29). |
| `unlimiter/50-open-pr-25-…` | +5 / -2 | **Superseded duplicate of 54.** Older variant of PR #25 work. Differs from the default in `orchestrateur.md`, `settings.json`, `inbox.md`, `INDEX.md`, `CHANGELOG.md`, `CLAUDE.md`. Only unique file: `docs/adr/0011-orchestrator-agent-and-unlimiter-reports.md` (ADR number 0011 collides with the merged ADR and with `0011-customer-mailing-provider.md` on develop) plus report `…_1828_finalisation-orchestrateur.json`. Nothing worth keeping except possibly the ADR wording. |
| `unlimiter/35-lis-et-respecte-…-ag` | +4 / -2 | **Superseded duplicate of 64.** Earlier style sheet draft; all 6 style files differ from the default (which has 64's version). Unique: report `…_1725_fiche-style.json`. Nothing to keep. |
| `unlimiter/23-lis-et-respecte-…-mi` | +1 / -2 | **Already integrated / superseded.** Contains the Unlimiter inbox, report schema (`SCHEMA.md`), first survey report (`…_1815_etat-des-lieux.json`) and the `CLAUDE.md` "Orchestrator & The Unlimiter" section. `SCHEMA.md` and the survey report are **identical** to the default. `inbox.md`, `INDEX.md`, `CHANGELOG.md`, `CLAUDE.md` differ only because they are an earlier state: the default has strictly more (the PR #25 inbox entry and report, the `.claude/settings.json` bullet in `CLAUDE.md`). Nothing is missing from the default. |
| `develop` = `claude/crm-client-database-integration-x7w9um` | +4 / -106 (develop); +17 / -106 (crm) | **Same tree** (no file differs between them); crm has extra merge commits. The default already contains the equivalent work of #21–#23 (merged via "ours" merge commits). **Keep / needs a decision:** commit `f49a925` "locker chooser on the Casiers autour de moi screen (#24)" is the only one not clearly in the default: `NearbyPage.vue` and `LockerPicker.vue` differ (≈137 lines) from the default's map+list chooser (`7ac2a6a`), plus CHANGELOG/PRODUCT lines. Not verified which version is wanted. |
| `ccr-5513c7dc-uzfunj` | +2 / -108 | **Probably already integrated.** Scooter lockers "coming soon" (#19, `8a85df7`). The default has `87c7d2d` "restore develop's scooter lockers (#19)". 9 files still differ (`scooterLockers.ts`, `ScooterLockersPage.vue`, `fr.ts`, `LOCKERS.md`, `PRODUCT.md`…): not verified whether those are older or newer than the default. **Keep until checked.** |
| `claude/exciting-galileo-6gqpyo` | +1 / -98 | **To keep / open as PR.** Single commit `e4ae8fa` "Notre mission" portal page (`MissionPage.vue`, mission photos, router, i18n). The photos are identical to the default's, but `MissionPage.vue`, `missionPhotos.ts`, router, `fr.ts`, `HomePage.vue` differ, so the page is not in its final form on the default. Branch is based on an old state (98 commits behind): rebase before any PR. |
| `main` | +0 / -127 | Not ahead; strictly older than the default. |

## Suggested follow-up (not done here)

1. Delete or archive `unlimiter/23`, `35`, `50`, `54`, `64` (all superseded or
   identical to the default) — owner decision.
2. Decide the integration branch (`develop` vs the current default).
3. Review `f49a925` (#24), `ccr-5513c7dc-uzfunj` and `exciting-galileo` for
   what is not yet on the default.

ASSUMPTION: "integrated" means file-identical to the default branch head.
Behaviour was not tested; no code was run.
