<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Official Agent Skill &amp; 22 Keyless Read-Only MCP Tools" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Before you buy AI, check Mozhenzhen — Official Agent Skill & 22 Zero-Key Read-Only Public MCP Tools</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="README.zh-hant.md">繁體中文</a> ·
  <strong>English</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.id.md">Bahasa Indonesia</a>
</p>
<!-- mzz:lang-switcher:end -->

<p align="center">
  <a href="https://mozhenzhen.com/en/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/en/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="../../LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com/en">Website mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">GitHub Profile</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Public Pricing Data Repo</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill & MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">Verification CLI</a>
</p>

---

The official Agent Skill (`SKILL.md`) and public read-only MCP integration repository maintained by **[Mozhenzhen](https://mozhenzhen.com/en)**. Once installed, your coding assistant or chat AI can query Mozhenzhen's public data directly—no registration, no login, and no API keys required—with verifiable `mozhenzhen.com` source links attached to every conclusion.

> **Neutral Stance**: Free for users · We do not sell AI services · No paid rankings · Verifiable sources

---

## In 3 Seconds: What Your AI Can Query Once Installed

| Verification & Relay Pricing | Plans & Global Official Subscriptions | Daily Freebies & Free Relays | AI Startup & Compute Grants |
| :--- | :--- | :--- | :--- |
| Covers **10,900+** API relay providers and **1,300+** public model profiles. Check 30-day verification records, official vs. actual relay prices and cache prices, and see if you are overpaying for your current channel. | Compare **141** active monthly and coding plans (calculated by budget, monthly usage, and 0%/50%/95%/99% cache hit rates), and cross-compare official subscription and gift card prices across global regions. | Fetch **124** official free AI quotas and **102** free relays in real time, complete with refresh cycles, supported models, verification and expiration dates, and official claim links. | Covers **30** equity-free cloud startup credit programs from major providers, **6,900+** AI software tools, **22** startup qualification guides, nationwide OPC policy parks, and a first-year cost calculator. |

---

## Quick Start

### Option 1: Install the Official Agent Skill (Recommended for Coding Assistants)

Works with Claude Code, Cursor, Codex, OpenClaw, Windsurf, Antigravity, and other clients supporting the Agent Skills standard:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Option 2: Connect Directly to the Zero-Key Read-Only MCP (Streamable HTTP)

With MCP enabled, your AI assistant can automatically run live public queries during conversations without any authentication keys:

- **Public Read-Only Endpoint**: `https://mozhenzhen.com/api/mzz/mcp`
- **Interactive Setup & Zero-Install Online Playground**: <https://mozhenzhen.com/en/ai-assistant>

---

## Client Integration Setup (Copy & Paste)

### Claude Code

```bash
# 1. 安装 Agent Skill（或手动写入 ~/.claude/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Run `npx skills add mozhenzhen/mozhenzhen-skill` first, then add the following in Cursor's **Settings > Tools & MCP** (or your project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

### Codex

```bash
# 1. 安装 Agent Skill（也可 curl 下载至 ~/.codex/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
codex mcp add mozhenzhen --url https://mozhenzhen.com/api/mzz/mcp
```

If you prefer to edit `~/.codex/config.toml` manually:

```toml
[mcp_servers.mozhenzhen]
url = "https://mozhenzhen.com/api/mzz/mcp"
```

### OpenClaw

```bash
# 方式 A：通过标准 Skills CLI 安装
npx skills add mozhenzhen/mozhenzhen-skill

# 方式 B：直接从官网源写入本地技能目录
mkdir -p ~/.openclaw/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.openclaw/skills/mozhenzhen/SKILL.md
```

If the MCP client plugin is enabled in OpenClaw, simply point the remote Streamable HTTP endpoint to `https://mozhenzhen.com/api/mzz/mcp` (no authorization header required).

<details>
<summary>Other Clients (Cherry Studio / Generic Streamable HTTP / Everyday Chat AI / Non-MCP Fallback)</summary>

#### 1. Cherry Studio & Generic Streamable HTTP MCP Clients

Select **Streamable HTTP** in your client's MCP settings and enter `https://mozhenzhen.com/api/mzz/mcp` (no key needed). Clients supporting JSON import can use:

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. Everyday Chat AI (ChatGPT / Kimi / Doubao / Claude, etc.)

Download [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (or [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) from this repo) and upload it to your chat, or send the following prompt to any web-enabled AI:

> Please read the instructions at `https://mozhenzhen.com/SKILL.md` first. Whenever I ask about API relay provider authenticity, model pricing, monthly plans, official subscription comparisons, free AI quotas, or major cloud startup credits, follow these instructions to query Mozhenzhen's public data and attach the official source page link after each conclusion.

#### 3. Manual Skill Download & Non-MCP HTTP / Markdown Fallback

```bash
# 手动下载到 Claude Code（Codex 将 .claude 替换为 .codex）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# 未装 MCP 时可直接通过 JSON-RPC HTTP 试跑（单次 batch 上限 3 条）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

If your client only supports reading web pages, you can also access the plain-text Markdown companion pages and site indexes directly:

- Entity Companion Docs: `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Site Indexes: `https://mozhenzhen.com/llms.txt` and `https://mozhenzhen.com/llms-full.txt`

</details>

---

## How It Works

```mermaid
flowchart LR
    A["Your AI Assistant<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["SKILL.md Skill Spec<br/>Query workflow & objective criteria"]
    A --> C["Keyless MCP Endpoint<br/>POST /api/mzz/mcp"]
    B -. 引导按场景组合调用 .-> C
    C --> D["Mozhenzhen Public Read-Only Replica<br/>22 tools (15 core + 7 startup)"]
    D --> E["Structured results & source links<br/>https://mozhenzhen.com/..."]
```

---
## 22 Zero-Key Read-Only MCP Tools

Currently **22 read-only tools** are publicly available (protocol versions `2025-06-18` / `2025-03-26` / `2024-11-05`; `GET https://mozhenzhen.com/api/mzz/mcp` fetches the live JSON manifest directly):

| Category | Count | Coverage Summary |
| :--- | :---: | :--- |
| **Core Evaluation & Pricing Tools** | **15** | API relay provider filtering/profiles/verification, effective model pricing comparison, price-check self-test, relay market index, monthly & coding plan comparison, global official subscriptions & gift card comparison, daily free quotas, free relays, recent price drops & alerts, accounts & usage guides |
| **AI Startup & Compute Resource Tools** | **7** | Nationwide OPC policies & multi-city compute voucher comparison, OPC parks & rent-free desks, 30 equity-free cloud startup credits from major providers, 6,900+ AI software toolbox, 22 startup licensing & compliance guides, AI startup case studies, first-year cost & savings calculator |

<details>
<summary>Expand to view: Core Evaluation, Pricing, Free Quotas & Usage Guides (15 tools)</summary>

| Tool Name | Use Case | Key Parameters | Return Highlights |
| :--- | :--- | :--- | :--- |
| `search_providers` | Find reliable API relay providers | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Provider list, operational status, supported model count, verification pass rate, pricing reference, and homepage links |
| `get_provider_detail` | Check a single API relay profile | `query` (required), `price_limit?` | Operational status, verified official site, representative effective model quotes (group/channel/cache pricing/observation date), 30-day verification, reputation, and risk notes |
| `check_provider_verification` | Check API relay verification records | `query` (required) | 30-day and cumulative verification pass rates, identity mismatch count, and links to recent public verification reports |
| `compare_model_prices` | Compare effective model prices | `model` (required), `limit?` | Official reference price vs. effective prices from relays verified in the past 30 days (group, channel, cache read/write price, discount ratio, observation date) |
| `check_price_fairness` | Test if current channel is overpriced | `provider` (required), `model` (required) | Compares current price against the 30-day verified lowest price and official reference price; returns clear verdict and alternative links |
| `get_relay_market_prices` | Check API relay market trends | `brand?`, `model?`, `limit?` | Returns median discount vs. official price by brand or model, 7-day price change, and active seller count |
| `compare_subscription_plans` | Compare monthly & coding plans | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Reuses the exact dataset and composite score from the website; calculates monthly available tokens and cost per 100M tokens by model and cache hit rate (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Compare global official subscription prices by region | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Official subscription prices across countries and regions verified in the past 7 days (Official site / App Store / Google Play) ranked by RMB equivalent |
| `compare_gift_card_prices` | Compare global gift card prices | `brand?`, `region?`, `denomination?`, `limit?` | Apple / Google Play official top-ups and public channel face value, effective price, RMB equivalent, and payment methods |
| `list_daily_wool` | Claim daily official free quotas | `cycle?`, `api_only?`, `limit?` | Refresh cycle, estimated value, available models, verification & expiration dates, official claim links, and tutorial links |
| `list_free_relays` | Find free relays | `keyword?`, `open_only?`, `limit?` | Open registration status, available models, quota & limit details, and on-site detail page links |
| `get_daily_updates` | View recent price drops & alerts | `days?` (1–7), `kind?`, `limit?` | Public updates from the past 1–7 days: API relay provider price drops, detected identity mismatches, and outage/shutdown warnings |
| `search_account_guides` | Search account & usage guides | `keyword?`, `kind?`, `limit?` | Brand handbook & general glossary summaries, ban-prevention & compliance notes, verification date, and `/guides/{slug}` links |
| `get_account_guide` | Read a single usage guide | `slug` (required) | Key takeaways, plan tiers, route comparisons, common troubleshooting, and `.md` companion page links |
| `search_account_market` | Check public account & top-up market | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Publicly listed item prices, durations, warranty compliance status, or public provider profile links |

</details>

<details>
<summary>Expand to view: AI Startup, OPC Policies & Cloud Compute Grants (7 tools)</summary>

| Tool Name | Use Case | Key Parameters | Return Highlights |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Check nationwide OPC policies & compute vouchers | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Active local OPC support policies and compute/token vouchers, multi-city horizontal comparisons, official source texts, and attachment links |
| `search_opc_parks` | Check nationwide OPC parks & reviews | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Rent-free desks, desk registration support, compute infrastructure, exact locations, and authentic tenant reviews |
| `search_startup_cloud_credits` | Check equity-free cloud credits from major providers | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 official AI & cloud compute startup grant programs from domestic and global major providers (equity-free credits, bootstrapped direct-application thresholds, and official application portals) |
| `search_startup_toolbox` | Browse real-time AI startup toolbox | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Direct access to 6,900+ AI software entries; filter by 6 indie dev scenarios for live GitHub stars, open-source alternatives, and free options |
| `get_compliance_guide` | Check startup licensing & pitfall avoidance | `topic?`, `stage?`, `scenario?`, `category?` | 22 full-lifecycle practical guides: official fees vs. agency fees, DIY steps, document checklists, copyable self-check templates, and rejection avoidance |
| `search_startup_cases` | Explore AI startup case studies | `topic?`, `keyword?`, `limit?` | Aggregates frontline indie monetization, cost-reduction engineering practices, and risk-control post-mortems, with `/news/{slug}` source links |
| `estimate_startup_plan` | AI startup first-year cost calculator | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Real-time comparison of first-year total cash outlay, monthly burn rate, break-even order volume, and non-guaranteed policy/cloud credit reference pools between standard and cost-saving paths |

</details>

---
## What You Can Ask After Installation

Copy and paste any of the following prompts to an AI Assistant connected to the Mozhenzhen Skill or MCP:

1. **API Relay Verification & Price Comparison**
   > Check the official reference price for `Claude Opus 4.6`. Which API relay providers verified by Mozhenzhen in the past 30 days offer a lower effective price? Include links to the original pages.
2. **Check If You Are Overpaying**
   > I'm using `Claude Sonnet 4.6` through an API relay provider. Check their verification records from the past 30 days and see if my current price is higher than average.
3. **Pick a Monthly Coding Plan**
   > My monthly budget is under 100 CNY, I need direct purchase support in mainland China, and my monthly usage is around 500M tokens (assuming a 95% cache hit rate). Recommend a few cost-effective AI coding plans.
4. **Find Today's Free API Quotas & Free Relays**
   > Which official free AI quotas supporting API calls are available to claim today? Also, find a few free relays that are still open for registration.
5. **AI Startup Cost Breakdown & Cloud Free Credits**
   > I'm a solo founder building an AI SaaS in Hangzhou. Use Mozhenzhen to estimate my first-year costs, compare OPC compute voucher policies across Beijing, Hangzhou, and Wuhan, and list non-dilutive major cloud credits that a bootstrapped solo team can apply for directly.

---

## Privacy Boundaries, Verification Methodology & Sync

- **Zero-Credential Boundary**: This repository and the public MCP never ask for your API keys, tokens, or account passwords. If you need to test an API relay endpoint you have on hand, visit the web-based [Mozhenzhen Model Verification](https://mozhenzhen.com/en/verify) or use the standalone open-source CLI tool [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Objective Verification Methodology**: Mozhenzhen verification is based on **multi-round independent sampling** compared against **official reference baselines**. Results strictly distinguish between "No verification samples yet", "Inconclusive", and "Identity Mismatched". When an "Identity Mismatched" result is returned, only the public conclusion is presented—no unverified guesses are made about the underlying model, and latency or stability scores for API relay providers are not publicly displayed. Pricing comparisons involving Hong Kong, Macau, and Taiwan are labeled as regions of China.
- **Automatic Sync**: [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) syncs daily from the official source `https://mozhenzhen.com/SKILL.md` via `.github/workflows/sync-skill.yml` (no commit is made if there are no changes). Only a single skill file is kept at the standard path in this repository to ensure clean, conflict-free installation with `npx skills add mozhenzhen/mozhenzhen-skill`.

---

## Mozhenzhen Open-Source Ecosystem

| Repository / Entry | Role | Use Case |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Brand Homepage | Quick overview of Mozhenzhen's platform capabilities, live data scale, and open-source partner portal |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Daily Synced Public Pricing Repository | Browse or reference Markdown tables of coding plan comparisons, free quotas, free relays, cloud startup credits, and global official subscription pricing |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Zero-Dependency CLI Verification Tool | Run one-line terminal commands for model verification, hidden input and cache billing diagnostics, and side-by-side provider comparisons |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/en/ai-assistant)** | Visual Setup & Online Playground | Try live MCP queries online with zero installation and view step-by-step guides for different clients |

---

## Contributing & License

- Found documentation errors, client setup changes, or want to add a translation? Read the [Contributing Guide](../../CONTRIBUTING.md) or open a [Feedback Issue](../../.github/ISSUE_TEMPLATE/feedback.md).
- To report corrections or submit leads for public website data, go directly to [Mozhenzhen Feedback](https://mozhenzhen.com/en/feedback).
- The code and documentation in this repository are open-sourced under the [MIT License](../../LICENSE).
