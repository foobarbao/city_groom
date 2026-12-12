# Report schema `unlimiter.report/v1`

One JSON file per work session of the orchestrator:
`.unlimiter/reports/YYYY-MM-DD_HHMM_<slug>.json`, plus one line at the top of
`INDEX.md` (`date | status | summary | file`).

Rule: never invent a figure. Use `null` when a value is unknown (the Unlimiter
runner fills in costs and tokens).

| Field | Type | Meaning |
|---|---|---|
| `schema` | string | Always `"unlimiter.report/v1"`. |
| `repo` | string | Repository name (`"city_groom"`). |
| `agent` | string | Agent that wrote the report (`"orchestrateur"`). |
| `date_debut` | string | Start of the session, ISO 8601. |
| `date_fin` | string | End of the session, ISO 8601. |
| `declencheur` | string | Who triggered the session: `superintendant`, `alexis` or `autre`. |
| `consigne` | string | Text of the request handled. |
| `statut` | string | `termine`, `partiel`, `bloque` or `echec`. |
| `resume` | string | 2–3 sentences summarising the outcome. |
| `actions` | array of objects | What was done. Each: `type` (`code`, `doc`, `agent`, `config`, `test`, `analyse`), `description` (string), `fichiers` (array of paths). |
| `agents_utilises` | array of objects | Agents involved. Each: `agent`, `modele`, `role`. |
| `modeles` | array of objects | Usage per model. Each: `modele` (e.g. `claude-opus-5-5`), `tokens_entree`, `tokens_sortie`, `cout_usd` (numbers or `null`). |
| `cout_total_usd` | number or null | Total cost. |
| `duree_minutes` | number or null | Duration of the session. |
| `tests` | object | `resultat` (`ok`, `ko`, `non_lance`) and `details` (string). |
| `branche` | string or null | Working branch. |
| `pr` | string / number or null | Pull request, if known. |
| `commits` | array of strings | Commit hashes or messages, if known. |
| `pour_le_superintendant` | object | `questions`, `blocages`, `decisions_alexis`: arrays of strings, for Alexis. |
| `prochaines_actions` | array of strings | Proposed next actions. |

## Template

```json
{
  "schema": "unlimiter.report/v1",
  "repo": "city_groom",
  "agent": "orchestrateur",
  "date_debut": "ISO8601",
  "date_fin": "ISO8601",
  "declencheur": "superintendant|alexis|autre",
  "consigne": "text of the request",
  "statut": "termine|partiel|bloque|echec",
  "resume": "2-3 sentences",
  "actions": [{"type": "code|doc|agent|config|test|analyse", "description": "", "fichiers": []}],
  "agents_utilises": [{"agent": "", "modele": "", "role": ""}],
  "modeles": [{"modele": "", "tokens_entree": null, "tokens_sortie": null, "cout_usd": null}],
  "cout_total_usd": null,
  "duree_minutes": null,
  "tests": {"resultat": "ok|ko|non_lance", "details": ""},
  "branche": null,
  "pr": null,
  "commits": [],
  "pour_le_superintendant": {"questions": [], "blocages": [], "decisions_alexis": []},
  "prochaines_actions": []
}
```
