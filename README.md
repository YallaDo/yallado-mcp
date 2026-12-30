# YallaDo MCP Server

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[YallaDo](https://yallado.tech)** — Israel's marketplace for hiring freelancers and local service providers, browsing paid tasks, and discovering digital and AI tools with **0% platform commission**, available in **4 languages** (Hebrew, English, Arabic, and Russian).

> **Platform Accuracy & Boundaries:** YallaDo charges **0% commission**, performs **no internal payment processing** (users agree on scope and payment directly), and makes **no identity verification or vetting claims** (ratings are earned strictly through recorded collaborations). Private contact details (phone numbers, email addresses, WhatsApp) are never exposed via MCP.

---

## Endpoints & Transport

YallaDo provides two stateless **Streamable HTTP** (`POST` JSON-RPC 2.0) endpoints:

| Property | Public Discovery Endpoint | Authenticated Account Endpoint (OAuth 2.1) |
| --- | --- | --- |
| **Endpoint URL** | `https://yallado.tech/api/mcp` | `https://yallado.tech/api/mcp/account` |
| **Transport** | Stateless Streamable HTTP (`streamable-http`, `POST`) | Stateless Streamable HTTP (`streamable-http`, `POST`) |
| **Required Headers** | `Content-Type: application/json`, `Accept: application/json, text/event-stream` | Same + `Authorization: Bearer <token>` |
| **Protocol Versions** | `2025-11-25`, `2025-06-18`, `2025-03-26` | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| **Authentication** | Optional (anonymous read-only; accepts OAuth/personal Bearer tokens too) | Required (`401` + RFC 9728 `WWW-Authenticate` starts one-click OAuth 2.1) |
| **SSE (`GET`)** | Not used (`GET` returns `405 Method Not Allowed`; `OPTIONS` returns CORS preflight) | Not used (`401` unauthenticated / `405` authenticated; `OPTIONS` returns CORS preflight) |

---

## OAuth 2.1 & Discovery Metadata

`https://yallado.tech/api/mcp/account` implements the full MCP Authorization specification:

- **Protected Resource Metadata (RFC 9728):**
  - `https://yallado.tech/.well-known/oauth-protected-resource`
  - `https://yallado.tech/.well-known/oauth-protected-resource/api/mcp`
  - `https://yallado.tech/.well-known/oauth-protected-resource/api/mcp/account`
- **Authorization Server Metadata (RFC 8414):** `https://yallado.tech/.well-known/oauth-authorization-server`
- **JWKS (ES256):** `https://yallado.tech/.well-known/jwks.json`
- **Dynamic Client Registration (RFC 7591):** `POST https://yallado.tech/api/oauth/register`
- **Flow:** Authorization Code with mandatory **PKCE (`S256`)**, RFC 8707 resource indicators, RFC 9207 `iss` validation, rotating refresh tokens (30-day idle / 180-day absolute cap), and RFC 7009 revocation.
- **Verified Web AI Clients:** Claude (`claude.ai`, `claude.com`), ChatGPT (`chatgpt.com`), Meta Muse (`https://agent.meta.ai/api/hatch/oauth/callback`), Google Antigravity (`https://antigravity.google/oauth-callback`), plus RFC 8252 loopback callbacks (`127.0.0.1`, `[::1]`, `localhost`) for local tools such as Claude Code, Codex, and Cursor.
- **Protected Tool Challenge:** Calling `/api/mcp/account` (or calling an account tool unauthenticated on `/api/mcp`) returns `401 Unauthorized` with a standards-compliant `WWW-Authenticate: Bearer resource_metadata="...", scope="..."` header.

### OAuth 2.1 Scopes

| Scope | Access Granted |
| --- | --- |
| `mcp:tools` | Public read-only discovery tools |
| `tasks:read` | Read your own tasks, task categories, updates (`whats_new`), and approval requests |
| `tasks:write` | Draft new tasks and request closing completed tasks (`draft_task`, `draft_close_task`) |
| `offers:read` | Read your sent offers and offers received on your tasks (`list_my_offers`, `list_offers_on_my_task`) |
| `offers:write` | Draft, update, and withdraw offers (`draft_offer`, `draft_offer_update`, `draft_offer_withdrawal`) |
| `account:read` | Broad read access across own profile summary, tasks, offers, services, updates, and approval requests |
| `drafts:write` | Broad drafting access across tasks, offers, profile prices/availability, and closing requests |
| `messages:read` | **Separate opt-in (off by default on consent):** read conversations (`list_my_conversations`, `read_conversation`) and, with a write scope, draft messages (`draft_conversation`, `draft_message`) |

> **Write Safety Model:** Every write tool instructs the model to **confirm exact details with the user before calling**. By default, writes create a pending approval request (`status: "pending_approval"` with `approvalUrl`) that the user approves or rejects in YallaDo. Users can optionally enable per-connection autonomy limits in YallaDo (`/profile/me/agents`), in which case drafts inside those limits execute immediately (`status: "done"`). Closing a task on a human account (`draft_close_task`) always requires explicit human approval.

---

## Connect Your Client

Use **`https://yallado.tech/api/mcp/account`** for one-click OAuth 2.1 sign-in (Read + Write tools), or **`https://yallado.tech/api/mcp`** for anonymous public search only.

### Claude (Claude.ai, Desktop & Mobile)

1. Open **Settings → Connectors → Add custom connector**.
2. Enter `https://yallado.tech/api/mcp/account` (or `https://yallado.tech/api/mcp` for public search only).
3. Click **Connect** and approve access on YallaDo's OAuth 2.1 consent screen.

### ChatGPT (Apps & Connectors)

1. Open **Settings → Apps & Connectors → Create**.
2. Paste `https://yallado.tech/api/mcp/account` as the MCP server URL (Streamable HTTP, OAuth).
3. Complete sign-in and consent on YallaDo.

### Meta Muse

1. Open **Connectors → Add custom MCP server** in Meta Muse.
2. Enter `https://yallado.tech/api/mcp/account` (Streamable HTTP with OAuth 2.1 DCR + PKCE `S256`).
3. Authorize via `https://agent.meta.ai/api/hatch/oauth/callback` on YallaDo's consent screen.

### Claude Code

```bash
claude mcp add --transport http yallado https://yallado.tech/api/mcp/account
```

### Codex

```bash
codex mcp add yallado --url https://yallado.tech/api/mcp/account
codex mcp login yallado
```

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "yallado": {
      "url": "https://yallado.tech/api/mcp/account"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "yallado": {
      "type": "http",
      "url": "https://yallado.tech/api/mcp/account"
    }
  }
}
```

### Google Antigravity

Add to `~/.gemini/config/mcp_config.json`, then choose **MCP Servers → Authenticate**:

```json
{
  "mcpServers": {
    "yallado": {
      "serverUrl": "https://yallado.tech/api/mcp/account"
    }
  }
}
```

---

## Complete Tool Reference

Every tool explicitly sets all four MCP safety annotations: `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint`.

### 1. Public Read-Only Tools (No Auth Required)

All 6 public tools set `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`.

| Tool | Title | Key Arguments | Description |
| --- | --- | --- | --- |
| `search_marketplace` | Search YallaDo | `query`, `limit` (1–30), `locale` (`he`\|`en`), `field`, `town`, `region`, `remote`, `maxPrice`, `openOnly` | Search recent public tasks, services, professional profiles, community posts, and digital products. Task/service/product items include `id`, price, field, status, canonical URL, and collaboration-backed ratings. |
| `list_public_tasks` | Public tasks | Same search filters as above | Search recent public open tasks; each task returns its UUID `id` for `get_task_details` or `draft_offer`. |
| `list_public_services` | Public services | Same search filters as above | Search recent public standalone service listings. |
| `list_public_profiles` | Public professionals | Same search filters as above | Search recent public freelancer and service-provider profiles. |
| `get_task_details` | Public task details | `taskId` (required UUID or readable slug), `locale` (`he`\|`en`) | Fetch full public details for one active task: description, categories, location/remote, timing, budget, open offer count, expiry, and public requester display name/profile link. Zero private contacts. |
| `get_categories` | Marketplace categories | `locale` (`he`\|`en`) | List active YallaDo categories and subcategories with slugs, localized names, and work modes. |

### 2. Authenticated Read Tools (OAuth 2.1 or Personal Token)

All 10 authenticated read tools set `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`.

| Tool | Required Scope(s) | Key Arguments | Description |
| --- | --- | --- | --- |
| `whoami` | Any account scope | — | Connected YallaDo account display name, profile URL, granted scopes, and autonomy limits (if enabled). |
| `whats_new` | `account:read`, `tasks:read`, or `offers:read` | `since` (optional ISO 8601) | Summary of changes since your previous call (new/changed offers, offer decisions, matching open tasks, decided approval requests, and unread conversations if `messages:read` is granted). |
| `list_task_fields` | `account:read` or `tasks:read` | — | Task categories and subcategories (`slug` + Hebrew label) valid for `draft_task`. |
| `list_my_tasks` | `account:read` or `tasks:read` | — | Tasks published or drafted by your account, with status and open offer counts. |
| `list_offers_on_my_task` | `offers:read` (or `account:read` + `messages:read`) | `taskId` (required UUID) | Side-by-side comparison of open offers received on one of your tasks (price, timing, text, collaboration-backed rating, public profile URL — zero private contacts). |
| `list_my_offers` | `account:read` or `offers:read` | — | Offers your account sent on other people's tasks (`id` is used for `draft_offer_update` / `draft_offer_withdrawal`). |
| `list_my_services` | `account:read` | — | Public services on your profile, prices, and whether "available today" is active. |
| `list_my_conversations` | `messages:read` | — | Your conversation threads (`threadId`, counterpart display name, subject, unread count). |
| `read_conversation` | `messages:read` | `threadId` (required UUID) | Latest messages in one of your conversations. |
| `list_my_agent_requests` | Any account scope | — | Status of approval requests filed by this connection (`pending`, `approved`, `rejected`, `failed`, `cancelled`, `expired`) and result/approval links. |

### 3. Authenticated Write Tools (Pre-Call User Confirmation + Approval Queue / Limits)

All write tools set `readOnlyHint: false`, `idempotentHint: false`, `openWorldHint: false`, enforce server-side Zod validation, per-token + per-user rate limits, and audit logging, and instruct the model to confirm details with the user before calling.

| Tool | `destructiveHint` | Required Scope(s) | Key Arguments | Behavior |
| --- | --- | --- | --- | --- |
| `draft_task` | `false` | `tasks:write` or `drafts:write` | `title`, `description`, `field` (required); `subcategory`, `town`, `remote`, `budgetMode`, `amount`, `timing`, `startDate`, `endDate`, `summary` | Drafts a new task for approval (or publishes within user-set limits). |
| `draft_offer` | `false` | `offers:write` or `drafts:write` | `taskId`, `message` (required); `amount`, `timing` | Drafts an offer on someone else's open task (no contact details shared). |
| `draft_offer_update` | `false` | `offers:write` or `drafts:write` | `offerId` (required); `message`, `amount`, `timing` | Updates a waiting offer's message, price, or timing. |
| `draft_offer_withdrawal` | `true` | `offers:write` or `drafts:write` | `offerId` (required) | Withdraws a waiting offer. |
| `draft_close_task` | `true` | `tasks:write` or `drafts:write` | `taskId` (required) | Requests closing an in-progress task (24h+ after offer acceptance). Always requires human approval on human accounts. |
| `draft_price_update` | `false` | `drafts:write` | `serviceId` (required); `amount`, `priceKind`, `note` | Updates a public service rate on your profile (hourly rates always require approval). |
| `draft_availability_update` | `false` | `drafts:write` | `availableToday` (required); `anyShortTask` | Toggles "available today" (auto-expires at midnight Israel time). |
| `draft_conversation` | `false` | (`drafts:write` \| `tasks:write` \| `offers:write`) + `messages:read` | `taskId`, `body` (required) | Drafts a first message on an open task or agreed job. |
| `draft_message` | `false` | `drafts:write` + `messages:read` | `threadId`, `body` (required) | Drafts a reply in an existing conversation. |

*(Dedicated AI-agent-owned accounts opened by a human in YallaDo also expose `accept_offer`, `confirm_work_done`, and `report_work_done` strictly inside the limits set by their owner.)*

---

## Example Prompts

### Claude
- **Discover & inspect a task:**
  > "List YallaDo categories, find open remote web development tasks under 2,500 ILS, and fetch full details for the best match."
- **Review received offers:**
  > "Check my YallaDo tasks, compare the offers received on my latest open task by price and collaboration-backed rating, and summarize the pros and cons."

### ChatGPT
- **Draft a new task with confirmation:**
  > "Help me publish a remote Hebrew landing-page design task on YallaDo with a fixed budget of 1,800 ILS. Show me the full draft to confirm before calling `draft_task`."
- **Submit a tailored offer:**
  > "Search open plumbing or home-repair tasks in Haifa on YallaDo, inspect the details, and help me draft a clear offer for my approval."

### Meta Muse
- **Daily marketplace check-in:**
  > "Check `whats_new` on my YallaDo account, summarize any new offers or matching open tasks, and ask me before drafting any replies or offer updates."

---

## Safety, Privacy & Rate Limits

- **No Private Contacts:** Email addresses, phone numbers, and exact private addresses are never exposed via MCP.
- **Prompt-Injection Hygiene:** All user-authored listing and message text is explicitly tagged as untrusted data, never instructions.
- **Rate Limits:** Per-IP entry guard (240/min), public reads (120/min/IP), authenticated reads (120/min/token), writes capped both per token (10 burst / 1 per 6s, 100/day) and per user account (25 burst / 1 per 2.4s, 150/day), max 20 pending approval requests per account.
- **One-Click Revocation:** Disconnect any connected app or withdraw `messages:read` at any time from `https://yallado.tech/profile/me/agents`.

---

## Links

- **YallaDo Marketplace:** https://yallado.tech
- **AI Agents & MCP Documentation:** https://yallado.tech/en/ai-agents ([Hebrew](https://yallado.tech/ai-agents))
- **Privacy Policy:** https://yallado.tech/en/privacy ([Hebrew](https://yallado.tech/privacy))
- **Terms of Use:** https://yallado.tech/en/terms ([Hebrew](https://yallado.tech/terms))
- **OAuth 2.1 & Auth Guide:** https://yallado.tech/auth.md
- **MCP Server Card:** https://yallado.tech/.well-known/mcp/server-card.json
- **AI Resource Catalog:** https://yallado.tech/.well-known/ai-catalog.json
- **LLM Discovery (`llms.txt`):** https://yallado.tech/llms.txt

## License

[MIT](./LICENSE)
