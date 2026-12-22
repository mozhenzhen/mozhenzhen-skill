# MoZhenZhen Agent Skill (`mozhenzhen`)

[简体中文](./README.zh-CN.md) | **English**

Official Agent Skill (`SKILL.md`) and read-only MCP setup guide for **[MoZhenZhen (模真真)](https://mozhenzhen.com/en)** (*Before you buy AI, check MoZhenZhen*).

Give your chat AI or coding agent direct access to live, read-only MoZhenZhen public data — verify AI API relays, compare official vs. actual-paid relay prices, check regional official subscription prices & gift cards, compare AI coding/monthly plans, find active official free AI quotas & community free relays, and look up equity-free AI/cloud startup credit grants and OPC resources.

- **No registration, no login, zero API keys required**
- **22 read-only public MCP tools** — every answer links back to `https://mozhenzhen.com/...`
- **Interactive setup & live sandbox**: <https://mozhenzhen.com/ai-assistant>

---

## Quick Install

### 1. One-Command CLI (`npx skills`) — Recommended for Coding Agents

Works with Claude Code, Cursor, Codex, Windsurf, Antigravity, and other Agent Skills clients:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### 2. Direct Download from Canonical URL (`curl`)

```bash
# Claude Code
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# Codex (replace .claude with .codex)
mkdir -p ~/.codex/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.codex/skills/mozhenzhen/SKILL.md
```

Restart your agent session after installing.

### 3. Chat AIs (ChatGPT / Kimi / Claude / Doubao, etc.)

Download **[`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md)** (or view [`skills/mozhenzhen/SKILL.md`](./skills/mozhenzhen/SKILL.md)) and upload it to your chat, or send this prompt to any web-enabled AI:

> Please read `https://mozhenzhen.com/SKILL.md` first. Whenever I ask about AI API relay verification, model prices, official subscription pricing, coding plans, free AI quotas, or startup cloud credits, follow it to query MoZhenZhen public data and attach the canonical `mozhenzhen.com` link for each finding.

### 4. Connect the Live MCP Server (Recommended Alongside the Skill)

Pairing the skill with MoZhenZhen's read-only Streamable HTTP MCP server lets your agent query live data automatically — no API key needed:

- **MCP Endpoint**: `https://mozhenzhen.com/api/mzz/mcp`
- **Claude Code**:
  ```bash
  claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
  ```
- **Cursor / Cherry Studio / Other MCP Clients**:
  ```json
  {
    "mcpServers": {
      "mozhenzhen": {
        "url": "https://mozhenzhen.com/api/mzz/mcp"
      }
    }
  }
  ```

Step-by-step client tabs and an interactive live tryout are available at **<https://mozhenzhen.com/ai-assistant>**.

---

## 22 Read-Only Public MCP Tools

### 1. Relay Verification & API Pricing (6 Tools)

| Tool | Use Case | What It Returns |
| --- | --- | --- |
| `search_providers` | Find reliable API relays | Operating status, model count, verification pass rate, price reference, and provider page link |
| `get_provider_detail` | Inspect one relay profile | Operating status, verified official site, supported brands, representative actual-paid prices (group/channel/cache/observed date), 30-day verification stats, user reviews, risk notices |
| `check_provider_verification` | Check verification records | 30-day & overall verification pass rates, identity-mismatch counts, and recent public verification report links |
| `compare_model_prices` | Compare actual-paid model prices | Official reference price vs. relays verified genuine in the last 30 days (group, channel, cache read/write price, discount vs. official, observation date) |
| `check_price_fairness` | Check if your relay is overpriced | Compares your current relay's price against the 30-day verified lowest price and official reference price, with alternative links |
| `get_relay_market_prices` | Daily relay market index | Median discount vs. official API by brand/model & channel (official API, subscription pool, cloud) + 7-day trend |

### 2. Coding Plans, Official Subscriptions & Free Quotas (7 Tools)

| Tool | Use Case | What It Returns |
| --- | --- | --- |
| `compare_subscription_plans` | Compare coding & monthly plans | Uses the exact live calculator formula: filters by model, budget, monthly token volume, cache ratio (0%/50%/95%/99%), and night discount |
| `compare_official_subscription_prices` | Global regional official pricing | Compares ChatGPT / Claude / Gemini / Cursor official subscription prices across countries & channels (Web, App Store, Google Play) |
| `compare_gift_card_prices` | Global gift card pricing | Compares Apple / Google Play official & third-party gift card prices by country & face value (crypto-only offers excluded) |
| `list_daily_wool` | Find official free AI quotas | Refresh cycle, estimated value, supported models, verification & end dates, official claim URL, and guide links |
| `list_free_relays` | Find community free relays | Open-registration status, supported models, quota/limit notes, and live status links |
| `get_daily_updates` | Track price drops & risk alerts | Public updates from the last 1–7 days: relay price drops, identity-mismatch findings, and suspected downtime alerts |
| `search_account_market` | Search public account listings | Search live public account/top-up market listings by keyword, brand, and delivery type (China market reference) |

### 3. Guides & AI Startup / Cloud Credits (9 Tools)

| Tool | Use Case | What It Returns |
| --- | --- | --- |
| `search_account_guides` | Search AI usage & billing guides | Core summaries, anti-ban/compliance guardrails, verification dates, and `/guides/{slug}` links |
| `get_account_guide` | Read a full guide | Condensed structured handbook: key takeaways, tier comparison, setup steps, troubleshooting, and `.md` link |
| `search_startup_cloud_credits` | Find equity-free cloud credits | 30 official global & China AI/cloud startup credit programs (Google Cloud, AWS, Azure, Cloudflare, NVIDIA, Anthropic, OpenAI, Alibaba Cloud, etc.) |
| `search_startup_toolbox` | Browse 6,900+ AI software tools | Live star counts, open-source & free status across 6 startup categories (coding, video/vision, automation, docs, gateways, AI clients) |
| `estimate_startup_plan` | First-year AI startup cost calculator | Compares standard vs. lean first-year cash burn, monthly burn line, break-even unit volume, plus separate non-guaranteed grants pool |
| `search_opc_policies` | China OPC policies & compute vouchers | Verified official city policies & compute/token vouchers with multi-city side-by-side comparison (`compare_cities`) |
| `search_opc_parks` | China OPC startup parks | Directory of OPC startup hubs with free desk quotas, compute subsidies, entry criteria, and resident reviews |
| `get_compliance_guide` | Startup compliance & licensing guides | 22 practical guides comparing official fees vs. agency quotes, step-by-step checklists, and common rejection pitfalls |
| `search_startup_cases` | Grounded AI startup case studies | First-hand monetization, cost-optimization engineering, and risk/pitfall postmortems |

Even without MCP installed, agents can fall back to direct HTTP `POST https://mozhenzhen.com/api/mzz/mcp` or read clean Markdown companion pages (`/models/{slug}.md`, `/providers/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/llms.txt`, `/llms-full.txt`).

---

## Privacy & Data Boundaries

- **Zero credentials collected**: Never asks for your API key, token, or account password. To run a self-check on an API endpoint, use <https://mozhenzhen.com/verify> directly.
- **Public read-only data only**: Returns the same public facts visible on `https://mozhenzhen.com`, with currency, unit, sample size, and observation/verification dates preserved.
- **Strict verification wording**: Clearly separates "no verification samples yet" from "identity mismatched", and never speculates which other model a mismatched endpoint resembles. Relay latency and stability scores are not published.
- **Verifiable links**: Every result includes its canonical `https://mozhenzhen.com/...` URL so you can verify the source directly.

---

## Repository Structure & Sync

```text
mozhenzhen-skill/
├── skills/
│   └── mozhenzhen/
│       └── SKILL.md               # Single skill file, synced daily from https://mozhenzhen.com/SKILL.md
├── .github/workflows/
│   └── sync-skill.yml             # Automated daily sync (no commit if unchanged)
├── README.md
├── README.zh-CN.md
└── LICENSE
```

Keeping a single `SKILL.md` under `skills/mozhenzhen/SKILL.md` avoids duplicate skill definitions and ensures `npx skills add mozhenzhen/mozhenzhen-skill` installs only the skill file cleanly.

## Related Repository

- **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** — Daily-synced open Markdown tables for AI Coding Plans (95% cache benchmark), verified official free AI quotas & all active community free relays, 30 equity-free AI/cloud startup credit grants, global regional official subscription prices, and LLM relay verification statistics.

## License

[MIT License](./LICENSE)
