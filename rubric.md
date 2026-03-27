# Agentic Product Score — Rubric

Each dimension is scored 0–5. Max total: 25.

---

## D — Discoverability
*Can agents find, parse, and understand this product without human help?*

| Score | Signal |
|-------|--------|
| D0 | No public docs. No API reference. No machine-readable metadata. |
| D1 | HTML docs exist but no structured/machine-readable format. No sitemap. |
| D2 | Has `/robots.txt` with crawl policy. Basic sitemap or structured docs. |
| D3 | Has `/sitemap.xml` + well-structured docs. Product is Googleable. |
| D4 | Has `/llms.txt` OR OpenAPI spec at known path (`/openapi.json`, `/api-docs`). |
| D5 | Has `/llms.txt` + OpenAPI spec + MCP server reference in docs/HTML. |

**Signals to check:**
- `GET /llms.txt` → 200?
- `GET /openapi.json` or `/api-docs` or `/swagger.json` → 200?
- `GET /robots.txt` → exists?
- `GET /sitemap.xml` → exists?
- HTML source: grep for "mcp", "model-context-protocol", ".well-known/mcp"
- Docs URL: grep for "openapi", "swagger", "api reference"

---

## I — Integrability
*Can agents authenticate, call, and chain this product programmatically?*

| Score | Signal |
|-------|--------|
| I0 | No public API. Web-only product. |
| I1 | API exists but undocumented or login-walled with no public spec. |
| I2 | REST API with basic human-readable docs (no machine spec). |
| I3 | REST API + OpenAPI/Swagger spec. Auth method documented. |
| I4 | OpenAPI + auth docs + at least one webhook or event subscription. |
| I5 | OpenAPI + webhooks + SDK (npm/pip/gem) + MCP server or plugin manifest. |

**Signals to check:**
- `GET /openapi.json`, `/api/v1`, `/api` → exists?
- Docs HTML: grep for "webhook", "SDK", "npm install", "pip install"
- HTML: grep for "mcp-server", "plugin", "integration"
- `GET /.well-known/mcp.json` → exists?
- Check for SDK links on docs pages

---

## O — Observability
*Can agents monitor health, detect failures, and understand system state?*

| Score | Signal |
|-------|--------|
| O0 | No health or status endpoint. No public status page. |
| O1 | Public status page (e.g. status.product.com) but no programmatic endpoint. |
| O2 | `GET /health` or `/ping` returns 200. |
| O3 | `/health` returns structured JSON (status, version, uptime). |
| O4 | `/health` + `/metrics` or `/status.json` or equivalent. |
| O5 | Full stack: health + metrics + event log or webhook for state changes. |

**Signals to check:**
- `GET /health` → 200? JSON?
- `GET /ping` → 200?
- `GET /metrics` → 200?
- `GET /status.json` → 200?
- HTML/docs: grep for "status page", "uptime", "incidents"
- statuspage.io or instatus.com reference in HTML

---

## C — Controllability
*Can agents trigger actions, handle failures, and drive workflows without humans?*

| Score | Signal |
|-------|--------|
| C0 | Read-only API or no API at all. |
| C1 | Write endpoints exist but no idempotency, no retry docs. |
| C2 | CRUD documented. Error codes defined. |
| C3 | Webhooks for event-driven control. Agents can react to state changes. |
| C4 | Webhooks + idempotency keys + rate limit headers documented. |
| C5 | Full: webhooks + idempotency + rate limits + sandbox mode for safe testing. |

**Signals to check:**
- Docs: grep for "idempotency", "idempotent", "Idempotency-Key"
- Docs: grep for "webhook", "event", "callback"
- Docs: grep for "rate limit", "X-RateLimit", "429"
- Docs: grep for "sandbox", "test mode", "test environment"
- API: check for POST/PUT/DELETE endpoints in OpenAPI spec

---

## T — Testability
*Can agents safely validate behavior without affecting production?*

| Score | Signal |
|-------|--------|
| T0 | No mention of testing. No sandbox. No test credentials. |
| T1 | Docs mention testing conceptually but no dedicated environment. |
| T2 | Sandbox or test mode referenced (e.g. "use test API key"). |
| T3 | Separate test environment with dedicated base URL + credentials. |
| T4 | Test environment + example requests + mock/fixture responses in docs. |
| T5 | Full sandbox + example test suite + CI/CD integration docs + test webhooks. |

**Signals to check:**
- Docs: grep for "sandbox", "test mode", "test key", "test environment"
- Docs: grep for "api.sandbox.", "test.api.", "staging"
- Docs: grep for "example", "curl example", "sample request"
- Docs: grep for "CI", "GitHub Actions", "test suite", "mock"
- Check if a separate sandbox domain resolves (e.g. sandbox.product.com)
