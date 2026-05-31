---
name: scan-report
description: Final JSON report format for dashboard (findings-first)
---

The 20 rules in `compliance/rules.yaml` are a **reference checklist** of what to look for — not a fixed report template. Each project is different. Only report **real issues you found**.

When the scan is complete, respond with **only** this JSON (no markdown fences):

```json
{
  "repoUrl": "https://github.com/owner/repo",
  "repoName": "owner/repo",
  "scannedAt": "ISO-8601",
  "summary": {
    "findingCount": 0,
    "bySeverity": { "critical": 0, "high": 0, "medium": 0, "low": 0 },
    "categoriesChecked": "Brief note: what areas you inspected (optional)"
  },
  "findings": [
    {
      "id": "finding-1",
      "title": "Hardcoded API key in auth.js",
      "severity": "critical",
      "ruleIds": [1],
      "category": ".env or secrets committed",
      "file": "src/auth.js",
      "line": 142,
      "evidence": "exact snippet or git grep output",
      "detail": "why this is a problem",
      "fix": "actionable fix (one sentence)"
    }
  ]
}
```

## Rules for the report

- **`findings`** is the main list. **Zero findings is valid** — return `"findings": []` and a honest summary.
- Do **not** emit 20 placeholder rows. Do **not** list rules that were not violated.
- **`ruleIds`**: use IDs 1–20 from `compliance/rules.yaml` when a finding matches a reference category. Multiple IDs allowed if one issue spans categories. Omit or use `[]` only if nothing fits (rare).
- One real problem can produce **one finding** (preferred). Do not split one issue into multiple findings unless they are separate locations.
- **`severity`**: critical | high | medium | low — per finding, not per empty rule.
