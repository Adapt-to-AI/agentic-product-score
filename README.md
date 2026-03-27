# agentic-product-score

**Score any product URL for agentic readiness.**

Probes 20+ signals across 5 dimensions. Outputs a score card, a Dragon Ball power level, and the 3 highest-leverage fixes to make your product agent-native.

---

## Install

```bash
npx skills add adapttoai/agentic-product-score
```

Or manually:

```bash
mkdir -p ~/.claude/skills/agentic-product-score
curl -o ~/.claude/skills/agentic-product-score/SKILL.md \
  https://raw.githubusercontent.com/Adapt-to-AI/agentic-product-score/main/SKILL.md
curl -o ~/.claude/skills/agentic-product-score/rubric.md \
  https://raw.githubusercontent.com/Adapt-to-AI/agentic-product-score/main/rubric.md
curl -o ~/.claude/skills/agentic-product-score/levels.md \
  https://raw.githubusercontent.com/Adapt-to-AI/agentic-product-score/main/levels.md
```

---

## Usage

```
/agentic-product-score https://yourproduct.com
```

---

## What it scores

| Dimension | Question |
|-----------|----------|
| **D** Discoverability | Can agents find and understand this product? (`/llms.txt`, OpenAPI, MCP) |
| **I** Integrability | Can agents authenticate and call it? (REST API, OpenAPI, webhooks, SDK) |
| **O** Observability | Can agents monitor health and failures? (`/health`, metrics, status page) |
| **C** Controllability | Can agents drive workflows? (webhooks, idempotency, rate limits, sandbox) |
| **T** Testability | Can agents safely validate behavior? (sandbox env, test keys, mock responses) |

Each dimension scored 0–5. Max total: **25**.

---

## Example output

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  AGENTIC PRODUCT SCORE: Stripe
  https://stripe.com
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  D  Discoverability   4/5  [████░]  OpenAPI + docs, no llms.txt yet
  I  Integrability     5/5  [█████]  REST + OpenAPI + SDKs + webhooks
  O  Observability     3/5  [███░░]  /health + status page, no /metrics
  C  Controllability   5/5  [█████]  Webhooks + idempotency + rate limits + sandbox
  T  Testability       5/5  [█████]  Full sandbox + test keys + example requests

  ─────────────────────────────────────
  TOTAL:  22/25
  LEVEL:  Super Saiyan Blue (Goku SSGSS)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Dragon Ball levels

| Score | Level | What it means |
|-------|-------|---------------|
| 0–2 | Yamcha (Earthling) | No agent can touch this |
| 3–5 | Raditz (Saiyan) | Some API exists but raw and untestable |
| 6–9 | Goku SSJ (Super Saiyan) | REST API + basic docs. Agentable with effort |
| 10–13 | Gohan SSJ2 | OpenAPI + webhooks starting. Solid foundation |
| 14–17 | Goku SSJ3 | OpenAPI + webhooks + health checks |
| 18–20 | Goku SSG (Super Saiyan God) | Full observability + idempotency + sandbox |
| 21–23 | Goku SSGSS (Super Saiyan Blue) | MCP server or plugin manifest |
| 24–25 | Goku UI (Ultra Instinct) | `/llms.txt` + MCP + OpenAPI + full sandbox + CI |

---

## Related

- [agentic-score](https://github.com/Adapt-to-AI/agentic-score) — Score your *Claude Code setup* (not your product)

---

Built by [AdapttoAI](https://adaptto.ai)
