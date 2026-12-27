# I Hate Licking Envelopes

**Languages / 言語 / 语言 / Idiomas / Sprachen / Langues / اللغات:** [English](README.md) · [日本語](docs/README.ja.md) · [简体中文](docs/README.zh-CN.md) · [Español](docs/README.es.md) · [Deutsch](docs/README.de.md) · [Français](docs/README.fr.md) · [العربية](docs/README.ar.md)

**You write it, we mail it. No account, no licking envelopes.**

[I Hate Licking Envelopes](https://ihatelickingenvelopes.com) prints and mails real paper letters by **USPS** for people and AI agents in the United States. You (or your AI assistant) write the letter; we print it, put it in an envelope, add postage and drop it in the mail. It is **snail mail / physical postal mail**, a **print and mail** service with no account, no API key and no printer.

This repository holds the public documentation and specs for the remote MCP server and HTTP API. The server itself is hosted at `https://ihatelickingenvelopes.com/mcp`.

- Website: https://ihatelickingenvelopes.com
- MCP endpoint (Streamable HTTP, no authentication): `https://ihatelickingenvelopes.com/mcp`
- OpenAPI 3.1: https://ihatelickingenvelopes.com/openapi.json (copy in this repo: [`openapi.json`](openapi.json))
- MCP Registry metadata: [`server.json`](server.json) (registry name `com.ihatelickingenvelopes/mail`)
- llms.txt: https://ihatelickingenvelopes.com/llms.txt

## Prices

Flat prices, postage included, US addresses only.

| Service | Price | Pages | Notes |
| --- | --- | --- | --- |
| USPS First-Class letter | **$5** | 1–5 pages | Black and white or color. Mailed within 2 business days. No tracking. |
| USPS First-Class letter | **$10** | 6–40 pages | Black and white, sent flat in a 9x12 envelope ($20 color). |
| USPS Certified Mail with electronic Return Receipt | **$15** | 1–10 pages | Tracking number and PDF proof of delivery. |
| USPS Certified Mail with physical green card Return Receipt | **$20** | 1–10 pages | Tracking number; PS Form 3811 green card mailed back. |

Certified Mail is black and white and is mailed the next USPS business day after payment. An optional First-Class copy of the same letter is +$5.

Use Certified Mail when proof of mailing or delivery matters. Common uses: complaint letters to a company, refund demands, credit card billing-error disputes, written cancellations, security deposit demands, and landlord, tenant or HOA notices.

## Connect the remote MCP server

Server URL: `https://ihatelickingenvelopes.com/mcp`
Transport: Streamable HTTP. Authentication: none.

**Claude (claude.ai / Claude Desktop)**
1. Open **Settings → Connectors → Add custom connector**.
2. Name: `I Hate Licking Envelopes`. URL: `https://ihatelickingenvelopes.com/mcp`.
3. Save, then enable the connector in a chat.

Or use this one-click link: [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=I%20Hate%20Licking%20Envelopes&connectorUrl=https%3A%2F%2Fihatelickingenvelopes.com%2Fmcp)

**Claude Code**
```bash
claude mcp add --transport http ihateenvelopes https://ihatelickingenvelopes.com/mcp
```

**ChatGPT**
1. Turn on **Developer mode** (Settings → Apps & Connectors → Advanced settings).
2. Create a connector/app with the MCP server URL `https://ihatelickingenvelopes.com/mcp` and authentication **None**.

**Cursor**

Add to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`):
```json
{
  "mcpServers": {
    "i-hate-licking-envelopes": {
      "url": "https://ihatelickingenvelopes.com/mcp"
    }
  }
}
```

**VS Code (GitHub Copilot)**

Add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "i-hate-licking-envelopes": {
      "type": "http",
      "url": "https://ihatelickingenvelopes.com/mcp"
    }
  }
}
```

**Any other MCP client**

Point the client at the Streamable HTTP URL `https://ihatelickingenvelopes.com/mcp`. No API key or sign-in is needed. Quick check:
```bash
curl -sS -X POST https://ihatelickingenvelopes.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

| Tool | What it does |
| --- | --- |
| `get_mail_quote` | Returns the flat price, page limit and mailing time for a First-Class letter or Certified Mail. Pass `letter_text` to count pages. Creates nothing and charges nothing. |
| `create_letter_order` | Prepares a USPS First-Class letter ($5 for 1–5 pages, $10 for 6–40 pages). Takes the final `letter_text`, recipient address `to` and return address `from`. Returns `order_ref`, a watermarked `preview_url` and a `pay_url`. Charges nothing. |
| `create_certified_order` | Prepares a USPS Certified Mail letter with Return Receipt ($15 electronic, $20 physical green card, 1–10 pages). Same inputs, plus optional `return_receipt` and `first_class_copy`. Returns `order_ref`, `preview_url` and `pay_url`. Charges nothing. |
| `get_order_status` | Checks an order by `order_ref`: waiting for payment, under review, sent to print, refunded or expired, plus the USPS tracking number for Certified Mail. Read-only. |

**How payment works:** the MCP tools never charge. Creating an order returns a `pay_url` on ihatelickingenvelopes.com; the person opens it, checks the preview and pays by card. The letter is mailed only after payment. Both the recipient address and the sender's return address are required and must be US addresses.

## Machine Payments (MPP / HTTP 402)

For autonomous agents that pay per request, the HTTP API supports [Machine Payments Protocol (MPP)](https://mpp.dev) and x402 over HTTP 402:

- `POST https://ihatelickingenvelopes.com/api/v1/mail/letter`: First-Class letter, $5 (1–5 pages), $10 (6–40 pages, black and white), $20 (6–40 pages, color).
- `POST https://ihatelickingenvelopes.com/api/v1/mail/certified`: Certified Mail, $15 (electronic Return Receipt) or $20 (physical green card).

An unpaid request returns **HTTP 402 Payment Required** with a `WWW-Authenticate: Payment` challenge (MPP, Stripe Shared Payment Tokens, intent `charge`) and a `PAYMENT-REQUIRED` header (x402 v2, USDC on Base). After payment is verified, the letter is queued for USPS print and mail. Paid routes are described with `x-payment-info` in [`openapi.json`](openapi.json). There is also a Universal Commerce Protocol (UCP) checkout at `/.well-known/ucp`.

Letters that look like threats, harassment or impersonation of a court, agency or police are held for human review and refunded in full if not approved.

## HTTP API (human checkout, no charge on create)

- `GET /api/quote`: price quote
- `POST /api/orders/letter`: prepare a First-Class letter
- `POST /api/orders/certified`: prepare a Certified Mail letter
- `GET /api/orders/{order_ref}`: order status and USPS tracking

## Support

- Support: https://ihatelickingenvelopes.com/support
- Privacy: https://ihatelickingenvelopes.com/privacy · Terms: https://ihatelickingenvelopes.com/terms

## License

The documentation and specs in this repository are released under the [MIT License](LICENSE).

---

Vistar Ventures LLC · 1920 14th St NW, Washington, DC 20009

## All Vistar Ventures LLC Live MCP Servers

All servers below are operated by **Vistar Ventures LLC**, use **Streamable HTTP** with **no authentication required**, and are published in the [Official MCP Registry](https://registry.modelcontextprotocol.io):

| Service | Purpose | Live MCP Endpoint | Official Registry ID | Flat Pricing (USD) |
|---|---|---|---|---|
| **[I Hate Licking Envelopes](https://ihatelickingenvelopes.com)** | Multi-service USPS mailing hub (First-Class, Certified Mail, Priority, Express, Registered) | `https://ihatelickingenvelopes.com/mcp` | `com.ihatelickingenvelopes/mail` | First-Class $5/$10 · Certified $15/$20 · Priority $20/$40 · Express $45/$60 · Registered $35/$50 |
| **[OneTimeFirstClassMail](https://onetimefirstclassmail.com)** | Single-purpose USPS First-Class Mail (PDF upload + tracking) | `https://onetimefirstclassmail.com/mcp` | `com.ihatelickingenvelopes/first-class-mail` | $5 (1–5 pp, free Color) · $10 (6–40 pp B&W) |
| **[OneTimePriorityMail](https://onetimeprioritymail.com)** | Single-purpose USPS Priority Mail (1–3 business days, tracking) | `https://onetimeprioritymail.com/mcp` | `com.ihatelickingenvelopes/priority-mail` | $20 (1–10 pp) · $40 (11–100 pp) |
| **[OneTimeExpressMail](https://onetimeexpressmail.com)** | Single-purpose USPS Priority Mail Express (overnight / 1–2 days) | `https://onetimeexpressmail.com/mcp` | `com.ihatelickingenvelopes/express-mail` | $45 (1–10 pp) · $60 (11–50 pp) |
| **[OneTimeRegistered](https://onetimeregistered.com)** | Single-purpose USPS Registered Mail (highest chain-of-custody security) | `https://onetimeregistered.com/mcp` | `com.ihatelickingenvelopes/registered-mail` | $35 (1–10 pp) · $50 (11–60 pp) |
| **[WriteForYourRights](https://writeforyourrights.com)** | Mail U.S. Congress on paper (ZIP rep lookup + local office USPS First-Class) | `https://writeforyourrights.com/mcp` | `com.ihatelickingenvelopes/write-for-your-rights` | $4 (1 rep) · $8 (2 reps) · $10 (all 3 reps) · Bulk $120–$800 |
