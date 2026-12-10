# smsbulk-mcp

smsbulk-mcp is a [Model Context Protocol](https://modelcontextprotocol.io) (MCP)
server for [SMSBulk](https://smsbulk.net), an SMS verification number service.
It lets an AI agent in Claude Desktop, Cursor or another MCP client look up
SMS verification number prices and stock by service and country, order a
number or a temporary email address, and read back the verification code.

- Catalog tools (prices, stock, services, countries) are read-only and need no API key.
- Ordering tools spend from your SMSBulk balance; an optional per-session spend
  cap (`MAX_SPEND_PER_SESSION`) blocks further orders once reached.
- Docs: [smsbulk.net/en/docs/mcp-server](https://smsbulk.net/en/docs/mcp-server) ·
  How receiving SMS online works: [smsbulk.net/en/receive-sms](https://smsbulk.net/en/receive-sms)

> This server exposes **both phone and email** OTP verification: the `email_*`
> tools order disposable addresses and read back the code, from the same
> account and balance as the SMS tools.

> **Status: experimental / v0.1.** The tool surface may change.

## Features

- 🔌 **Pure relay.** Forwards requests to the SMSBulk public API using *your*
  API key. No secrets stored, no other backend touched.
- 📖 **Keyless catalog browsing.** List services and countries without a key.
- 📱 **SMS verification.** Order numbers and read SMS codes.
- 📧 **Email verification.** Order disposable addresses and read OTP/HTML.
- 🛟 **Best-effort retry guard** and an optional **soft spend cap** (see
  [Safety & limitations](#safety--limitations) — honestly scoped, not magic).

## Prerequisites

- **Node.js 18+**
- A **SMSBulk API key** — create one at
  [smsbulk.net/en/dashboard/api-keys](https://smsbulk.net/en/dashboard/api-keys).
  (The catalog tools work without a key; everything else needs one.)

## Installation

The server is published on npm as `smsbulk-mcp`. Your MCP client starts it
with `npx` (see the client examples below), so there is nothing to clone or
build. To run it once from a terminal:

```bash
npx -y smsbulk-mcp
```

To build from source instead, see [From source](#from-source).

## Configuration

Set these via your MCP client's `env` block (below) or a local `.env` (copy
`.env.example`):

| Variable                | Required          | Default                        | Description                                                  |
| ----------------------- | ----------------- | ------------------------------ | ------------------------------------------------------------ |
| `SMSBULK_API_KEY`       | for paid actions  | —                              | Your personal API key. Catalog tools work without it.       |
| `SMSBULK_BASE_URL`      | no                | `https://smsbulk.net/api/v1`   | API base URL. Override only if self-hosting.                |
| `MAX_SPEND_PER_SESSION` | no                | _(disabled)_                   | Soft USD spend cap per session. Blank/`0` disables it.       |

> The `.env` file is git-ignored — **never commit your API key.**

### Claude Desktop

Edit your config file:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "smsbulk": {
      "command": "npx",
      "args": ["-y", "smsbulk-mcp"],
      "env": {
        "SMSBULK_API_KEY": "your_api_key_here",
        "MAX_SPEND_PER_SESSION": "5"
      }
    }
  }
}
```

Restart Claude Desktop. The SMSBulk tools appear in the tools menu.

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per-project):

```json
{
  "mcpServers": {
    "smsbulk": {
      "command": "npx",
      "args": ["-y", "smsbulk-mcp"],
      "env": {
        "SMSBULK_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### From source

```bash
git clone https://github.com/0xtolgadegen/smsbulk-mcp.git
cd smsbulk-mcp
npm install && npm run build
```

This produces `dist/index.js`, the executable MCP server. In the client
examples above, use `"command": "node"` and
`"args": ["/absolute/path/to/smsbulk-mcp/dist/index.js"]` instead of `npx`.

> Replace `/absolute/path/to/smsbulk-mcp` with the real path where you cloned the
> repo. On Windows, use a full path like
> `C:\\Users\\you\\smsbulk-mcp\\dist\\index.js`.

## Tool reference

18 tools. Catalog tools need no key; all others send your `x-api-key`.

### Catalog — no API key required

| Tool                    | Parameters | Description                                                       |
| ----------------------- | ---------- | ----------------------------------------------------------------- |
| `list_services`         | —          | All active services with stock and minimum-price summaries.       |
| `list_countries`        | —          | All supported countries with flags and ISO codes.                 |
| `get_service`           | `slug`     | One service by SEO slug or service code.                          |
| `get_service_countries` | `slug`     | In-stock countries for a service, with prices, stock, speed tiers.|

### SMS verification — API key required

| Tool              | Parameters                                                | Description                                                                 |
| ----------------- | --------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request_number`  | `serviceCode`, `countryIso`, `operator?`, `idempotency_token?` | **Spends.** Reserve a number for SMS verification. Retry-guarded.       |
| `get_status`      | `id`                                                      | Status + SMS code (once received) for one activation.                       |
| `complete`        | `id`                                                      | Mark an activation complete (final).                                        |
| `cancel`          | `id`                                                      | Cancel; refunds the wallet if no SMS arrived.                               |
| `request_resend`  | `id`                                                      | Ask the provider to send another SMS to the same number.                    |
| `list_activations`| `limit?`, `cursor?`, `status?`                            | Your activations, cursor-paginated, newest first.                           |

### Wallet — API key required

| Tool                | Parameters         | Description                                          |
| ------------------- | ------------------ | ---------------------------------------------------- |
| `get_balance`       | —                  | Current wallet balance.                              |
| `list_transactions` | `limit?`, `cursor?`| Recent deposits, debits, and refunds.                |

### Email verification — API key required

| Tool                | Parameters                              | Description                                                            |
| ------------------- | --------------------------------------- | ---------------------------------------------------------------------- |
| `email_get_domains` | `site`                                  | Available email provider domains for a target site, with prices/stock. |
| `email_request`     | `site`, `domain`, `idempotency_token?`  | **Spends.** Reserve a disposable email address. Retry-guarded.         |
| `email_list`        | `limit?`                                | Your recent email activations (newest first, up to 100; no cursor).    |
| `email_get_status`  | `id`                                    | Status, parsed OTP, and raw HTML body (once received).                 |
| `email_reorder`     | `id`                                    | **Spends.** Re-open the same address for another OTP.                  |
| `email_cancel`      | `id`                                    | Cancel; refunds the wallet if no OTP arrived.                          |

## Coming from SMS-Activate or DaisySMS?

Both services have closed (SMS-Activate states on its own site that it stopped
operating on 22 December 2025; DaisySMS states it shut down on 26 March 2026).
If you are moving an integration, you have two routes on SMSBulk:

- **AI agents and MCP clients:** use this server. `request_number` →
  `get_status` → `complete` covers the usual buy / poll / confirm loop.
- **Existing scripts written for the SMS-Activate protocol:** SMSBulk has a
  protocol-compatible endpoint for the balance, number, status, price, country
  and rental actions (any other action returns `WRONG_ACTION`). The `country`
  parameter accepts ISO codes or numeric IDs; the numeric IDs follow SMSBulk's
  own table, so read them from the country action or send ISO codes. Details:
  [SMS API docs](https://smsbulk.net/en/docs).

Before you pick a replacement, look at delivery rather than the price list:
SMSBulk publishes success rates by service and country at
[smsbulk.net/en/success-rates](https://smsbulk.net/en/success-rates). Past rates do
not determine future results. If no code arrives, the charge is refunded to
your balance automatically.

## Safety & limitations

Please read this — these guards are **convenience seatbelts, not guarantees.**

### Best-effort retry protection (not guaranteed idempotency)

`request_number` and `email_request` keep a small **in-memory** guard that catches
the common accidental case: the same order tool fired twice in one session with
identical arguments. The second call **replays the first result without charging
again.**

It is **not** guaranteed idempotency:

- It lives only in this process's memory and **resets on restart**.
- It does **not** coordinate across multiple clients or processes.
- It **cannot** prevent a true server-side race.

To safely retry one intended order, pass the **same** `idempotency_token`. To
deliberately place a **second** order with identical arguments, pass a
**different** `idempotency_token`.

### Soft spend cap (`MAX_SPEND_PER_SESSION`)

When set, the server tracks the **real** cost of each successful order and
**blocks the next order** once the running total reaches your cap.

- It's **soft and in-memory** — resets on restart, this session only.
- It blocks the **next** request; it does **not** split or pre-authorize a single
  request. An order made while still under the cap is allowed even if it pushes
  the total over.
- It's an **extra** layer — your account's authoritative limits (balance, daily
  quota, rate limits) are always enforced server-side.

## Troubleshooting

| Symptom                                   | Fix                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------ |
| `Authentication failed (401)`             | Check `SMSBULK_API_KEY` is set and valid. The key is sent as the `x-api-key` header. |
| `This action requires an API key`         | A paid/account tool was called with no key. Set `SMSBULK_API_KEY`.             |
| Out of stock / `503`                      | No numbers right now for that service+country. Try another country or service. |
| Insufficient balance / `400`              | Top up at [smsbulk.net/en/dashboard](https://smsbulk.net/en/dashboard).        |
| `Rate limit or daily quota exceeded (429)`| Slow down, or wait for the daily quota (UTC) to reset.                         |

## Links

- 🌐 Website: [smsbulk.net](https://smsbulk.net)
- 🤖 MCP server docs: [smsbulk.net/en/docs/mcp-server](https://smsbulk.net/en/docs/mcp-server)
- 📨 Receive SMS online: [smsbulk.net/en/receive-sms](https://smsbulk.net/en/receive-sms)
- 🔑 API keys: [smsbulk.net/en/dashboard/api-keys](https://smsbulk.net/en/dashboard/api-keys)
- 📱 SMS API docs: [smsbulk.net/en/docs](https://smsbulk.net/en/docs)
- 📧 Email API docs: [smsbulk.net/en/docs/email-api](https://smsbulk.net/en/docs/email-api)
- 📚 API documentation: [smsbulk.net/en/docs](https://smsbulk.net/en/docs)
- 📈 Success rates by service and country: [smsbulk.net/en/success-rates](https://smsbulk.net/en/success-rates)

## License

[MIT](./LICENSE)
