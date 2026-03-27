# Agentic Product Score — Dragon Ball Levels

Max score: 25 (5 dimensions × 5 points each)

| Score | Level | Character | What it means |
|-------|-------|-----------|---------------|
| 0–2   | **Earthling** | Yamcha | No agent can touch this. Web-only, undiscoverable, no API. |
| 3–5   | **Saiyan** | Raditz | Some API exists but raw, undocumented, untestable. |
| 6–9   | **Super Saiyan** | Goku SSJ | REST API + basic docs. An agent *could* use this with effort. |
| 10–13 | **Super Saiyan 2** | Gohan SSJ2 | OpenAPI + webhooks starting to appear. Agentable with work. |
| 14–17 | **Super Saiyan 3** | Goku SSJ3 | OpenAPI + webhooks + health checks. Solid agentic foundation. |
| 18–20 | **Super Saiyan God** | Goku SSG | Full observability + idempotency + sandbox. Production-ready for agents. |
| 21–23 | **Super Saiyan Blue** | Goku SSGSS | MCP server or plugin manifest. Built to be orchestrated. |
| 24–25 | **Ultra Instinct** | Goku UI | `/llms.txt` + MCP + OpenAPI + full sandbox + CI integration. Agent-native. |

---

## Score Interpretation

**0–9 (Earthling/Saiyan/SSJ):** Not agent-ready. Heavy manual work required to integrate. Fix Discoverability and Integrability first.

**10–17 (SSJ2/SSJ3):** Agentable with effort. Core integration works but agents will hit walls (no sandbox, no observability, no idempotency). Address Controllability and Testability.

**18–23 (SSG/SSGSS):** Production agent-ready. Suitable for autonomous workflows. Fine-tune with MCP server or `/llms.txt` for max discoverability.

**24–25 (Ultra Instinct):** Agent-native. Purpose-built for orchestration. No blockers.

---

## Priority Fix Matrix

Based on lowest-scoring dimensions, suggest fixes in this order:

1. **D < 3** → Add `/llms.txt` and publish OpenAPI spec (highest leverage — agents can't find you)
2. **I < 3** → Document your API with OpenAPI + auth flow (agents can't call you)
3. **T < 2** → Add sandbox/test mode (agents can't safely validate)
4. **C < 3** → Add webhooks + idempotency keys (agents can't drive workflows)
5. **O < 2** → Add `/health` endpoint returning JSON (agents can't detect failures)
