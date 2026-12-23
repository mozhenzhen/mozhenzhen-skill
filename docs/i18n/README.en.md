<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Official Agent Skill and 22 keyless read-only MCP tools" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Before you buy AI, check Mozhenzhen — Official Agent Skill and 22 key-free read-only public MCP</h3>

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
  <a href="https://mozhenzhen.com/en">Official site mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">GitHub profile</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Public price comparison data repository</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill & MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">Command-line verification CLI</a>
</p>

---

**[Mozhenzhen](https://mozhenzhen.com/en)** is the officially maintained repository for the Agent Skill (`SKILL.md`) and public read-only MCP integration. Once installed, your coding assistant or chat AI can directly query Mozhenzhen public data — no registration, no login, and never asks for an API Key. Every conclusion comes with a checkable `mozhenzhen.com` original page link.

> **Neutral stance**: Free for users · Does not sell AI services itself · Rankings are not paid · Sources are checkable

---

## Understand in 3 seconds: what your AI can check for you after installation

> **Snapshot · 2026-12-23** · [Daily data tables](https://github.com/mozhenzhen/ai-pricing-and-free-quota/tree/main/data)

| Verification and API relay price comparison | Plans and global official subscriptions | Daily free quotas and free relays | AI Startup and compute support |
| :--- | :--- | :--- | :--- |
| Covers **10,900+** API relay providers and **1,300+** public model profiles. Checks verification records from the past 30 days, official price vs API relay actual paid price and cached price, and helps determine whether the current channel is overpriced. | Compares **143** on-sale monthly and coding plans (calculated by budget, monthly usage, and 0%/50%/95%/99% cache hit rates), and cross-compares official subscription and gift card prices across global regions. | Lists **124** official free AI quotas and **103** free relays, with refresh cycles, available models, verification and expiration dates, and official claim entry points. | Covers **30** no-equity startup cloud credits from major cloud providers, a **6,900+** AI software toolbox, **22** guides on handling startup qualifications, and a nationwide OPC policy park and first-year cost calculator. |

---

## Get started in one step

### Option 1: Install the official Agent Skill (recommended for coding assistants)

Works with clients that support the Agent Skills standard, such as Claude Code, Cursor, Codex, OpenClaw, Windsurf, and Antigravity:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Option 2: Connect directly to the key-free read-only MCP (Streamable HTTP)

With MCP configured, your AI assistant can automatically make real-time public queries in the conversation without any authentication key:

- **Public read-only endpoint**: `https://mozhenzhen.com/api/mzz/mcp`
- **Graphical guide and install-free online trial**: <https://mozhenzhen.com/en/ai-assistant>

---

## Mainstream client setup configurations (copy and use)

### Claude Code

```bash
# 1. Install Agent Skill (or manually write to ~/.claude/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Add a keyless read-only MCP server
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

First run `npx skills add mozhenzhen/mozhenzhen-skill`, then add it in Cursor under **Settings > Tools & MCP** (or the project `.cursor/mcp.json`):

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
# 1. Install Agent Skill (or download via curl to ~/.codex/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Add a keyless read-only MCP server
codex mcp add mozhenzhen --url https://mozhenzhen.com/api/mzz/mcp
```

If you need to write it manually into `~/.codex/config.toml`:

```toml
[mcp_servers.mozhenzhen]
url = "https://mozhenzhen.com/api/mzz/mcp"
```

### OpenClaw

```bash
# Option A: Install via standard Skills CLI
npx skills add mozhenzhen/mozhenzhen-skill

# Option B: Write directly from the official source into the local skills directory
mkdir -p ~/.openclaw/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.openclaw/skills/mozhenzhen/SKILL.md
```

If you have enabled the MCP client plugin in OpenClaw, simply point the remote Streamable HTTP endpoint to `https://mozhenzhen.com/api/mzz/mcp` (no authentication header required).

<details>
<summary>Other clients (Cherry Studio / generic Streamable HTTP / everyday chat AI / fallback without MCP)</summary>

#### 1. Cherry Studio and generic Streamable HTTP MCP clients

In the client's MCP settings, select the **Streamable HTTP** type and enter the address `https://mozhenzhen.com/api/mzz/mcp`; no key is required. Clients that support JSON import can use the following directly:

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. Everyday chat AI (ChatGPT / Kimi / Doubao / Claude, etc.)

Download [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (or [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) from this repository), upload it to the chat window, or send the following prompt directly to an AI with web access:

> Please first read the usage instructions in `https://mozhenzhen.com/SKILL.md`. From now on, when I ask about the authenticity of AI API relay providers, model pricing, monthly plans, official subscription price comparisons, free AI quotas, or startup cloud support from major cloud providers, use these instructions to help me query Mozhenzhen public data, and append the original official page link after each conclusion.

#### 3. Manual Skill download and HTTP / Markdown fallback without MCP

```bash
# Manually download to Claude Code (for Codex, replace .claude with .codex)
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# If MCP is not installed, test directly via JSON-RPC HTTP (up to 3 per batch)
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

If the client can only read web pages, you can also directly access the plain-text Markdown companion pages and site index:

- Entity page companion documents: `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Site index: `https://mozhenzhen.com/llms.txt` and `https://mozhenzhen.com/llms-full.txt`

</details>

---

## How it works

```mermaid
flowchart LR
    A["Your AI Assistant<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["SKILL.md skill description<br/>Query workflow and objective criteria constraints"]
    A --> C["Keyless MCP endpoint<br/>POST /api/mzz/mcp"]
    B -.->|"Guides combined calls by scenario"| C
    C --> D["Mozhenzhen public read-only replica<br/>22 tools (15 core + 7 startup)"]
    D --> E["Structured results and original page links<br/>https://mozhenzhen.com/..."]
```

---
## 22 Keyless Read-Only MCP Tools

Currently **22 read-only tools** are publicly available (protocol versions `2025-06-18` / `2025-03-26` / `2024-11-05`; `GET https://mozhenzhen.com/api/mzz/mcp` can directly fetch the live JSON list):

| Group | Count | Coverage summary |
| :--- | :---: | :--- |
| **Core evaluation and price comparison tools** | **15** | API relay provider filtering/profiles/verification, model actual-price comparison, self-check of whether current pricing is high, API relay market index, monthly and coding plan comparison, global official subscription and gift card comparison, daily free quotas, free relays, recent price cuts and risk alerts, account and usage guides |
| **AI Startup and compute resource tools** | **7** | Multi-city comparison of national OPC policies and compute vouchers, OPC parks and rent-free workstations, 30 big-tech non-equity startup cloud credits, 6,900+ AI software toolbox, 22 startup qualification guides, AI Startup case studies, first-year cost and savings calculator |

<details>
<summary>Expand to view: core evaluation, price comparison, free quotas, and usage guides (15 tools)</summary>

| Tool name | Use case | Key parameters | Return highlights |
| :--- | :--- | :--- | :--- |
| `search_providers` | Find reliable API relay providers | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Site list, operation status, number of covered models, verification pass rate, price reference, and homepage link |
| `get_provider_detail` | Check a single API relay profile | `query` (required), `price_limit?` | Operation status, verified official website, actual-price quotes for representative models (group/channel/cache price/observation date), verification over the last 30 days, reputation, and risk alerts |
| `check_provider_verification` | Check API relay verification records | `query` (required) | Verification pass rate over the last 30 days and cumulative, number of identity mismatches, and link to the latest public verification report |
| `compare_model_prices` | Compare model actual prices | `model` (required), `limit?` | Official reference price vs. actual prices of API relays verified in the last 30 days (group, channel, cache read/write price, equivalent discount, observation date) |
| `check_price_fairness` | Check whether the current channel is expensive | `provider` (required), `model` (required) | Compare the current price, the lowest verified price in the last 30 days, and the official reference price; return a clear conclusion and alternative links |
| `get_relay_market_prices` | Check API relay market conditions | `brand?`, `model?`, `limit?` | Return median discount vs. official for each channel by brand or model, 7-day price change, and number of sites selling |
| `compare_subscription_plans` | Monthly and coding plan comparison | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Reuses the same dataset and composite score as the official website; calculates monthly available Tokens and cost per 100M by model and cache hit rate (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Global official subscription comparison by region | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Official subscription prices by country and region verified in the last 7 days (official website / App Store / Google Play), ranked by CNY equivalent |
| `compare_gift_card_prices` | Global gift card comparison | `brand?`, `region?`, `denomination?`, `limit?` | Apple / Google Play official direct top-up and public-channel face value, actual price, CNY equivalent, and payment methods |
| `list_daily_wool` | Claim daily official free quotas | `cycle?`, `api_only?`, `limit?` | Refresh cycle, estimated value, available models, verification and expiration dates, official claim portal, and tutorial link |
| `list_free_relays` | Find free relays | `keyword?`, `open_only?`, `limit?` | Open registration status, available models, quota and limitation notes, and on-site detail page link |
| `get_daily_updates` | View recent price cuts and risk alerts | `days?` (1–7), `kind?`, `limit?` | Public updates from the last 1–7 days: API relay provider price cuts, detected identity mismatches, and shutdown warnings |
| `search_account_guides` | Search account and usage guides | `keyword?`, `kind?`, `limit?` | Brand manual and general entry summaries, anti-ban compliance points, verification date, and `/guides/{slug}` link |
| `get_account_guide` | Read a single usage guide | `slug` (required) | Key conclusions, plan tiers, route comparison, common troubleshooting, and `.md` companion page link |
| `search_account_market` | Check public account and top-up market conditions | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Prices of publicly listed products, duration, warranty compliance status, or public provider profile links |

</details>

<details>
<summary>Expand to view: AI Startup, OPC policies, and cloud compute support (7 tools)</summary>

| Tool name | Use case | Key parameters | Return highlights |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Check national OPC policies and compute vouchers | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Active OPC support policies and compute/Token vouchers by locality, multi-city comparison, official source text, and attachment links |
| `search_opc_parks` | Check national OPC parks and reputation | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Rent-free workstations, workstation registration support, compute facilities, precise location, and real tenant reviews |
| `search_startup_cloud_credits` | Check big-tech non-equity cloud support credits | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 official AI and cloud compute startup support packages from domestic and international big tech (non-equity credits, self-funded direct application thresholds, and official application entry points) |
| `search_startup_toolbox` | Check the live AI Startup toolbox | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Directly connects to a library of 6,900+ AI software tools; filters by six major indie development scenarios for live stars, open-source alternatives, and free options |
| `get_compliance_guide` | Check startup qualification processing and pitfalls | `topic?`, `stage?`, `scenario?`, `category?` | 22 full-cycle practical guides: official fees vs. agency prices, self-service steps, document checklist, copyable self-check templates, and rejection pitfalls |
| `search_startup_cases` | Check AI Startup case studies | `topic?`, `keyword?`, `limit?` | Aggregates frontline independent monetization, cost-reduction engineering practices, and risk-control pitfall retrospectives, with `/news/{slug}` source links |
| `estimate_startup_plan` | AI Startup first-year cost calculator | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Real-time comparison of first-year total cash spend, monthly burn rate, break-even order volume, and non-guaranteed policy/cloud credit reference pool between the standard path and the cost-saving path |

</details>

---
## After installation, you can ask it directly like this

The following prompts can be copied directly to an AI assistant that has connected to the Mozhenzhen Skill / MCP:

1. **API relay verification and price comparison**
   > Help me check the official reference price of `Claude Opus 4.6`. Among the API relay providers verified by Mozhenzhen in the last 30 days, which ones have a lower actual paid price? Include the original page links.
2. **Check whether the current channel is overpriced**
   > I'm using `Claude Sonnet 4.6` at a certain API relay. Help me review this provider's verification records over the last 30 days, and also check whether my current price is too high.
3. **Choose a monthly coding plan**
   > My monthly budget is under 100 CNY, I need support for direct purchase within China, and my monthly usage is about 500 million tokens (calculated at a 95% cache hit rate). Help me pick a few cost-effective AI coding plans.
4. **Find today's free API quotas and free relays**
   > What official free AI quotas that support API calls are available to claim today? Also help me find a few free relays that are still open for registration.
5. **AI startup cost calculation and big-tech free compute**
   > I'm a solo founder building an AI SaaS in Hangzhou. Help me use Mozhenzhen to calculate first-year costs, compare OPC compute voucher policies across Beijing/Hangzhou/Wuhan, and list non-dilutive big-tech cloud credits that a self-funded solo team can apply for directly.

---

## Privacy boundaries, verification criteria, and sync notes

- **Zero-credential boundary**: This repository and the public MCP never ask for your API Key, Token, or account password. If you need to test a specific API relay endpoint you have on hand, please go directly to the web-based [Mozhenzhen Model verification](https://mozhenzhen.com/en/verify) or use the independent open-source command-line tool [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Objective verification criteria**: Mozhenzhen verification is based on **multi-round independent sampling** compared against **official reference baselines**. Results strictly distinguish between "no verification samples yet," "Inconclusive," and "Identity Mismatched." When "Identity Mismatched" is detected, only the public conclusion is presented as-is; no unfounded guesses are made about the underlying model, and no latency or stability scores of API relay providers are publicly displayed. Price comparison information involving Hong Kong, Macau, and Taiwan is labeled according to the China region convention.
- **Automatic sync mechanism**: [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) automatically syncs daily from the official source `https://mozhenzhen.com/SKILL.md` via `.github/workflows/sync-skill.yml` (no commit if there are no changes). The repository keeps a single skill file at the standard path to ensure a clean, conflict-free installation for `npx skills add mozhenzhen/mozhenzhen-skill`.

---

## Mozhenzhen open-source ecosystem

| Repository / Entry | Positioning | Use cases |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Brand homepage | Quickly learn about Mozhenzhen's full-site capabilities, real-time data scale, and the partnership entry for open-source partners |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Daily-synced public price comparison data repository | Browse or cite Markdown versions of coding plan comparisons, free quotas, free relays, big-tech cloud support programs, and global official subscription prices |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Zero-dependency command-line verification tool | Launch model verification, hidden-input and cache-billing checks, and side-by-side dual-site comparisons with a single command in the terminal |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/en/ai-assistant)** | Graphical setup and online trial runs | Try real-time MCP queries online without installation, and view illustrated steps for different clients |

---

## Contributing and open-source license

- Found documentation errors or omissions, changes in client setup, or want to add translations? Please read the [Contributing Guide](../../CONTRIBUTING.md) or submit a [feedback Issue](../../.github/ISSUE_TEMPLATE/feedback.md).
- To correct public data on the website or provide additional clues: please go directly to [Mozhenzhen Issue Feedback](https://mozhenzhen.com/en/feedback).
- The code and documentation in this repository are open-sourced under the [MIT License](../../LICENSE).
