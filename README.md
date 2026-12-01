# Autoview MCP

Trade across [22+ exchanges and brokers](https://autoview.com/platforms/) from any MCP client. Autoview's MCP server is hosted, so there is nothing to install or run.

## Endpoint

```
https://api.autoview.com/mcp/
```

Transport: Streamable HTTP.

## Authentication

- **No account needed** for `sandbox_run`, `sandbox_results`, `pricing` and `send_feedback`.
- **OAuth clients** (claude.ai, Claude Desktop and others) connect with OAuth 2.1 and dynamic client registration. A call without a credential returns 401 with a `WWW-Authenticate` header pointing at the [protected resource metadata](https://api.autoview.com/.well-known/oauth-protected-resource/mcp/).
- **Personal access token:** generate one at [autoview.com/account/tokens/](https://autoview.com/account/tokens/) (Account menu, then MCP tokens). Pick a label, an expiry and the scopes you want; the token is shown once. Send it as an `Authorization: Bearer` header.

Orders are dry-run by default. A real order needs a token with the live scope and an exchange that allows live calls; `setup` tells you which exchanges your token can call and which of those can trade for real. `live_limits` shows the order size and daily caps on the token.

## Tools

| Tool | What it does |
|---|---|
| `setup` | Your account overview: token scopes, callable exchanges, live ones. Call it first. |
| `catalog` | Every exchange on Autoview, filterable by paper, free and name. |
| `connect` | Connect an exchange whose keys are already saved on your account to a webhook. |
| `link` | Save a paper or testnet exchange's API keys and link them to a webhook in one step. |
| `unlink` | Remove one of your webhooks and its exchange links. |
| `hooks` | List your webhook URLs. |
| `entry` | Place an order, or cancel orders and close positions on a symbol. |
| `events` | Read back what your orders did, by trace id or recent history. |
| `command` | Build an Autoview alert command from order fields or one line of the trade language. |
| `explain_command` | Explain in plain English what an existing command will do on a named exchange. |
| `alert` | Build the message and webhook a TradingView alert needs, in one call. |
| `sandbox_run` | Run one alert through the Alert Sandbox and see the parsed orders and simulated fills. |
| `sandbox_results` | Read the simulated fills stored for a sandbox id. |
| `paper_ledger` | Read a paper ledger: open positions, cash and recent fills. |
| `paper_reset` | Start a paper ledger over with a new balance. |
| `pricing` | What going live costs, per venue, from the published price list. |
| `live_limits` | The max order size and daily limit on your token. |
| `revoke_token` | Revoke the token the call is made with. |
| `send_feedback` | Send a feature request, bug report or question to the Autoview team. |
| `feedback_status` | Check where a feedback message stands. |

## Docs

- Agent guide: [autoview.com/mcp/agents/](https://autoview.com/mcp/agents/)
- Getting started, with a token walkthrough and request examples: [autoview.com/guides/mcp-getting-started/](https://autoview.com/guides/mcp-getting-started/)
- Server card: [autoview.com/.well-known/mcp.json](https://autoview.com/.well-known/mcp.json)

## About Autoview

[Autoview](https://autoview.com/) turns any webhook-driven signal (TradingView alerts, custom bots, AI agents) into live, automated execution across 22+ exchanges and brokers.
