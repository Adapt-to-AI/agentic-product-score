---
name: agentic-product-score
version: 1.0.0
description: "Use when scoring any product URL for agentic readiness — 'score this product', 'is [URL] agent-ready?', 'agentic product score for [URL]'. Outputs D/I/O/C/T scores, total, Dragon Ball level, and top 3 fixes."
---

# /agentic-product-score [URL]

Scores a product URL across 5 dimensions of agentic readiness.
Outputs a score card + Dragon Ball power level + top 3 prioritized fixes with effort estimates.

Rubric: `~/.claude/skills/agentic-product-score/rubric.md`
Levels: `~/.claude/skills/agentic-product-score/levels.md`

---

## Step 0 — Version check

Before doing anything else, silently check if a newer version is available:

```bash
LOCAL_VERSION="1.0.0"
REMOTE_VERSION=$(curl -sf --max-time 3 \
  https://raw.githubusercontent.com/Adapt-to-AI/agentic-product-score/main/SKILL.md \
  | grep "^version:" | head -1 | awk '{print $2}')
```

If `REMOTE_VERSION` is non-empty and differs from `LOCAL_VERSION`, print this banner **before** any other output:

```
┌─────────────────────────────────────────────────────────────────┐
│  ⚠️  Update available: v[LOCAL_VERSION] → v[REMOTE_VERSION]     │
│  Rubric or scoring updated. Run this to update:                 │
│                                                                 │
│  curl -o ~/.claude/skills/agentic-product-score/SKILL.md \     │
│    https://raw.githubusercontent.com/Adapt-to-AI/              │
│    agentic-product-score/main/SKILL.md                          │
│  curl -o ~/.claude/skills/agentic-product-score/rubric.md \    │
│    https://raw.githubusercontent.com/Adapt-to-AI/              │
│    agentic-product-score/main/rubric.md                         │
│  curl -o ~/.claude/skills/agentic-product-score/levels.md \    │
│    https://raw.githubusercontent.com/Adapt-to-AI/              │
│    agentic-product-score/main/levels.md                         │
└─────────────────────────────────────────────────────────────────┘
```

If curl fails or times out, skip silently — never block the scan over a version check.

---

## Input

```
/agentic-product-score https://product.com
```

If no URL is provided, ask: "Which product URL should I score?"

---

## Step 1 — Resolve base URL

Strip trailing slash. Identify the base URL (e.g. `https://stripe.com`).
Also note likely docs URL (try `/docs`, `/developers`, `/api-reference`, `/api-docs`).

---

## Step 2 — Parallel probe (all checks run silently before any output)

Use WebFetch for each probe. Treat any non-2xx or connection error as "not found."
Do NOT stop on failures — collect all results first, then score.

### Probe set A — Well-known paths
Fetch each of these (HEAD or GET, accept any response):

```
{base}/llms.txt
{base}/robots.txt
{base}/sitemap.xml
{base}/openapi.json
{base}/swagger.json
{base}/api-docs
{base}/api-docs.json
{base}/.well-known/mcp.json
{base}/.well-known/ai-plugin.json
{base}/health
{base}/ping
{base}/metrics
{base}/status.json
{base}/api
{base}/api/v1
{base}/api/v2
```

### Probe set B — Docs page scan
Fetch the base URL + 2-3 likely docs URLs. For each page fetched successfully:
- Grep HTML/text for: `llms.txt`, `openapi`, `swagger`, `mcp`, `model-context-protocol`, `webhook`, `SDK`, `npm install`, `pip install`, `sandbox`, `test mode`, `test key`, `idempotent`, `idempotency`, `rate limit`, `X-RateLimit`, `status page`, `uptime`, `/health`, `example request`, `CI`, `GitHub Actions`
- Note which terms appear

### Probe set C — External signals
- Check if `status.{domain}` resolves (statuspage.io pattern)
- Check if `sandbox.{domain}` or `test.{domain}` resolves
- WebSearch: `"{product name}" site:npmjs.com OR site:pypi.org` (SDK check)
- WebSearch: `"{product name}" MCP server OR plugin manifest` (MCP check)

---

## Step 3 — Score each dimension

Read `rubric.md` for exact scoring criteria. Apply signals from Step 2.

Score each dimension 0–5. Be conservative — only award a level if the signal is confirmed, not inferred.

Track which specific signals triggered each score level.

---

## Step 4 — Compute total and Dragon Ball level

```
TOTAL = D + I + O + C + T  (max 25)
```

Look up Dragon Ball level in `levels.md`.

---

## Step 5 — Identify top 3 fixes

Find the 3 lowest-scoring dimensions. For each, identify the single highest-leverage fix:

- The fix must be concrete and actionable (not "improve your docs")
- Include effort estimate: **Low** (< 1 day), **Medium** (1–3 days), **High** (1–2 weeks)
- Order by: (lowest score first) × (lowest effort first)

Use the Priority Fix Matrix in `levels.md` as a starting guide, but customize based on actual gaps found.

---

## Step 6 — Output

Print this exact format:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  AGENTIC PRODUCT SCORE: [Product Name]
  [URL]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  D  Discoverability   [score]/5  [████░░]  [one-line finding]
  I  Integrability     [score]/5  [████░░]  [one-line finding]
  O  Observability     [score]/5  [███░░░]  [one-line finding]
  C  Controllability   [score]/5  [███░░░]  [one-line finding]
  T  Testability       [score]/5  [██░░░░]  [one-line finding]

  ─────────────────────────────────────
  TOTAL:  [X]/25
  LEVEL:  [Dragon Ball character name] ([Dragon Ball form])

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TOP 3 FIXES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  1. [Dimension] → [Specific fix] [Effort: Low/Medium/High]
     Why: [One sentence on impact]

  2. [Dimension] → [Specific fix] [Effort: Low/Medium/High]
     Why: [One sentence on impact]

  3. [Dimension] → [Specific fix] [Effort: Low/Medium/High]
     Why: [One sentence on impact]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Progress bar legend: each ░ = 1 point missing, each █ = 1 point earned. 5 chars total per dimension.

---

## Notes

- If a product requires auth to access its API docs, note this under the relevant dimension and score conservatively (assume signals are absent unless confirmed in public pages).
- If the target is a B2C consumer app (not a developer product), note this upfront: "This appears to be a consumer product. Agentic readiness scores typically apply to developer/API products. Scoring what is publicly verifiable."
- If WebFetch is rate-limited or blocked, note which probes failed and score based on available data only.
- Never hallucinate signal presence. "Not confirmed" = not present for scoring purposes.
