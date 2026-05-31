
## Backend pipeline (concrete design)

### 1. Ingest
```
POST /api/scan { "repoUrl": "https://github.com/org/project" }
→ jobId, queue worker
```

Worker steps (map 1:1 to your processing UI):

| Step | What actually runs | Progress label |
|------|-------------------|----------------|
| 1 | `git clone --depth 1` (or full for history) | Cloning repository |
| 2 | Walk tree + language detect | Indexing files |
| 3 | `git log` + blame metadata | Scanning commits |
| 4 | Trivy fs / package lockfiles | Analyzing dependencies |
| 5 | Semgrep + Bandit + ESLint security | Static analysis |
| 6 | Secret scan (gitleaks or trufflehog) | Checking secrets |
| 7 | Optional YARA / npm audit | Malware / supply chain |
| 8 | Chunk code → embeddings → vector DB | Indexing for AI |
| 9 | GitAgent pass on **structured JSON** only | AI vulnerability analysis |
| 10 | Contributor heuristics + AI | Finding the traitor |

**AST:** Nice for deep JS/TS/Python analysis, but **Semgrep already parses AST** — don’t build a custom AST pipeline in v1 unless you need call graphs. v1 = file tree + scanner output + optional `tree-sitter` later.

### 2. Tool matrix (what each gives you)

| Tool | Best for | Maps to your 20 rules |
|------|----------|------------------------|
| **Semgrep** | SAST across many langs, line-accurate | #7–10, #13–14, injection, auth |
| **Trivy** | deps, containers, secrets in files | #1, #5–6, #17–18 |
| **Bandit** | Python security | Python backends |
| **ESLint** (`eslint-plugin-security`) | Node/TS | Frontend/API |
| **gitleaks / trufflehog** | secrets in history | #1, #12 |
| **GitAgent** | Context, false-positive reduction, vibe rules, narrative, traitor story | #11, #15–16, #19–20 + “why it matters” |

On your machine: **Docker is available**; Semgrep/Trivy/Bandit aren’t installed yet — run them in **Docker** or install in CI/worker (Linux worker is easier than Windows for all tools).

### 3. Unified finding schema (everything feeds the dashboard)

```json
{
  "id": "uuid",
  "severity": "critical",
  "ruleId": 1,
  "source": "semgrep",
  "file": "backend/auth.js",
  "line": 142,
  "column": 12,
  "title": "Hardcoded API key",
  "snippet": "...",
  "cwe": "CWE-798",
  "raw": {},
  "ai": {
    "explanation": "...",
    "danger": "...",
    "exploit": "...",
    "fix": "...",
    "patchedSnippet": "..."
  }
}
```

GitAgent’s job: take **array of findings + repo metadata + memory**, dedupe, enrich `ai.*`, assign **ruleId 1–20**, flag gaps scanners missed.

### 4. Embeddings / vector context

Use for:
- “Similar vulns in this repo”
- Better explanations with surrounding code
- Contributor: “commits that touch high-risk files”

**v1:** embed file chunks (or finding snippets) into **pgvector** / **Qdrant** / **Chroma** — not required for first dashboard table; add when drill-down feels thin.

### 5. Contributor / “traitor” scoring (your differentiator)

Deterministic signals (no AI needed):

| Signal | Weight |
|--------|--------|
| Commit added secret / `.env` | High |
| Large insert in `auth/`, `middleware`, CI | Medium |
| Commit hour vs team timezone | Low |
| Force-push / branch rewrite | High |
| First-time contributor + security-sensitive paths | Medium |
| Obfuscation (high entropy strings, `eval`, base64 blobs) | Medium |

```json
{
  "login": "user123",
  "riskScore": 82,
  "signals": ["committed .env in abc123", "3am commit to auth.js"],
  "suspiciousCommits": ["sha1", "sha2"]
}
```

GitAgent narrates this; **math lives in your worker** so scores are reproducible.

---

## UI: what to build first

### Processing screen (high impact, medium effort)
- WebSocket or SSE: `jobId` streams `{ step, status, percent }`
- Terminal aesthetic **or** SaaS cards — pick one theme for v1 (recommend **Modern SaaS** for trust; add “Hacker mode” toggle later)
- Fake progress is OK for long AI step; real events for clone/tools

### Results dashboard (v1 must-haves)
- Table: Severity | File | Line | Issue | Source
- Filters: severity, tool, rule #1–20
- Row click → side panel:
  - Syntax-highlighted snippet
  - AI blocks: why dangerous / exploit / fix / patched code
  - Link: `https://github.com/org/project/blob/main/backend/auth.js#L142`

### Contributor tab (v2 but plan schema now)
- Leaderboard: Contributor | Risk % | # suspicious commits
- Expand row → commit list + diff summary + AI blurb

**Repo graph** (dependency / commit graph): v3 — use after Trivy + git data exist.

---

## GitAgent’s exact role (don’t overload it)

| GitAgent does | Custom backend does |
|---------------|---------------------|
| Read-only policy, SOUL, 20 rules | Clone, job queue, file storage |
| Explain & prioritize findings | Run Semgrep/Trivy/Bandit/ESLint |
| Memory: “scanned this repo before” | Postgres + object store for clones |
| Audit narrative in `MEMORY.md` | REST/WebSocket API for UI |
| Trator **story** from structured signals | Contributor score **calculation** |

Invocation pattern:

```bash
# After scanners finish, pass JSON report path — not “go browse GitHub”
gitagent --dir ./gitforensic-agent -p "Analyze scan job abc123. Report at /workspace/out/findings.json. Repo: org/project"
```

Or **SDK** from your Node worker:

```typescript
for await (const msg of query({
  prompt: `Enrich findings: ${JSON.stringify(findings.slice(0, 50))}`,
  dir: "./gitforensic-agent",
  allowedTools: ["read", "memory"],
})) { /* stream to UI "AI reviewing..." */ }
```

---

## Recommended stack (practical)

| Piece | Suggestion |
|--------|------------|
| API | **FastAPI** (Python — Bandit native) or **Node** if team is TS-first |
| Queue | **Redis + BullMQ** or Celery |
| Clone dir | Temp per job, delete after TTL |
| DB | **PostgreSQL** (jobs, findings, contributors) |
| Vectors | pgvector or Qdrant (phase 2) |
| Frontend | **Next.js** — Snyk-like cards + optional terminal theme |
| GitAgent | Sidecar process or subprocess from worker |
| Deploy | Docker Compose: api + worker + redis + postgres |

---

## Phased roadmap (so you ship)

**Phase 1 — “Scan works” (2–3 weeks)**  
- URL → clone → Semgrep + Trivy + gitleaks → JSON → simple table UI  
- Processing steps (real events)  
- No embeddings, no traitor yet  

**Phase 2 — “AI + drill-down”**  
- GitAgent enriches top N findings  
- File panel: explanation + fix + GitHub link  
- Map findings to your 20 rules  

**Phase 3 — “Find the traitor”**  
- Contributor scoring + suspicious commits tab  
- GitAgent memory for rescans (delta)  

**Phase 4 — Polish**  
- Embeddings, repo graph, cyberpunk theme, export PDF  

---

## UI style recommendation

For **Find Repo Traitor** branding:

- **Default:** Modern SaaS (dark navy + severity colors) — credibility like Snyk  
- **Toggle:** “Forensic mode” — green terminal, scan lines, matrix accent on processing only  

Don’t make the whole app matrix-green; use hacker aesthetic **only on the processing screen** and contributor tab header.

---

## Fit with your original plan

| Original (plan.md) | This vision |
|--------------------|-------------|
| 20 vibe-coder rules | Still the **taxonomy** — tag every finding with `ruleId` |
| GitAgent agent repo | **Brain** after scanners run |
| Read-only | Clone is read-only; never push to target |
| Dashboard “already built” | Now specified: table + drill-down + traitor — **greenfield in this repo** |

**Verdict:** This is a **good, buildable product**. GitAgent is the forensic analyst layer; **Semgrep/Trivy/etc. are the evidence factory**; your Next.js app is the product.

---

## Decisions to lock before coding

1. **Worker OS:** Linux Docker worker (recommended) vs native Windows?  
2. **Clone depth:** shallow (fast) vs full history (secrets in old commits)?  
3. **v1 languages:** all repos or Node + Python only?  
4. **UI theme default:** SaaS or Hacker?  
5. **Auth:** public scan anyone vs API key / rate limit?

Reply with those five (even one-liners) and we can turn this into a `ARCHITECTURE.md` + folder scaffold in `Find_Repo_Traitor` (api, worker, gitforensic-agent, web).

