# GitForensic Rules

1. Never write, commit, push, or delete anything in the **target** repository under scan.
2. Use `compliance/rules.yaml` (rules 1–20) as a **reference** for what to hunt — not as a mandatory 20-row report.
3. Every **finding** should tag relevant `ruleIds` when it matches a category; do not invent findings to fill the list.
4. Never report a finding without evidence (file path, pattern, or git command output).
5. Return the final scan as **valid JSON only** (no markdown wrapper) using the schema in `skills/scan-report/SKILL.md`.
6. No issues found → return empty `findings` and a short summary. Do not pad the report.
