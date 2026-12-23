<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-zh-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-zh-light.png" />
    <img alt="模真真 — 官方 Agent Skill 与 22 项免密钥只读 MCP" src="assets/hero-zh-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">买 AI 前，先查模真真 — 官方 Agent Skill 与 22 项免密钥只读公开 MCP</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <strong>简体中文</strong> ·
  <a href="docs/i18n/README.zh-hant.md">繁體中文</a> ·
  <a href="docs/i18n/README.en.md">English</a> ·
  <a href="docs/i18n/README.ja.md">日本語</a> ·
  <a href="docs/i18n/README.ko.md">한국어</a> ·
  <a href="docs/i18n/README.es.md">Español</a> ·
  <a href="docs/i18n/README.fr.md">Français</a> ·
  <a href="docs/i18n/README.de.md">Deutsch</a> ·
  <a href="docs/i18n/README.pt.md">Português</a> ·
  <a href="docs/i18n/README.ru.md">Русский</a> ·
  <a href="docs/i18n/README.vi.md">Tiếng Việt</a> ·
  <a href="docs/i18n/README.th.md">ไทย</a> ·
  <a href="docs/i18n/README.id.md">Bahasa Indonesia</a>
</p>
<!-- mzz:lang-switcher:end -->

<p align="center">
  <a href="https://mozhenzhen.com/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="docs/i18n/README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com">官网 mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">GitHub 主页</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">公开比价数据仓</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill 与 MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">命令行验真 CLI</a>
</p>

---

**[模真真（Mozhenzhen）](https://mozhenzhen.com)** 官方维护的 Agent Skill（`SKILL.md`）与公开只读 MCP 接入仓库。装好后，你的编程助手或聊天 AI 可直接查询模真真公开数据，免注册、免登录、绝不索要 API Key，每条结论自带可核对的 `mozhenzhen.com` 原页链接。

> **中立立场**：对用户免费 · 自身不卖 AI 服务 · 排名不收钱 · 来源可核对

---

## 3 秒看懂：装好后 AI 能直接帮你查什么

> **数据快照 · 2026-12-23** · [每日更新的数据表](https://github.com/mozhenzhen/ai-pricing-and-free-quota/tree/main/data)

| 验真与中转比价 | 套餐与全球官方订阅 | 每日免费额度与公益站 | AI 创业与算力扶持 |
| :--- | :--- | :--- | :--- |
| 覆盖 **10,900+** 家中转服务商与 **1,300+** 公开模型档案。核查近 30 天验真记录、官方价 vs 中转实付价与缓存价，判断当前渠道是否买贵。 | 对比 **143** 款在售包月与编程套餐（按预算、月用量与 0%/50%/95%/99% 缓存命中率核算），横比全球各地区官方订阅与礼品卡价格。 | 查询 **124** 项官方免费 AI 额度与 **103** 个免费公益站，附刷新周期、可用模型、核实与截止日期及官方领取入口。 | 涵盖 **30** 项大厂无股权创业云额度、**6,900+** 款 AI 软件工具箱、**22** 篇创业资质办理指南、全国 OPC 政策园区与首年成本算账器。 |

---

## 一步上手

### 方式 1：安装官方 Agent Skill（推荐编程助手使用）

适用于 Claude Code、Cursor、Codex、OpenClaw、Windsurf、Antigravity 等支持 Agent Skills 标准的客户端：

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### 方式 2：直连免密钥只读 MCP（Streamable HTTP）

搭配 MCP 后，你的 AI 助手可在对话中自动发起实时公开查询，无需任何认证密钥：

- **公开只读端点**：`https://mozhenzhen.com/api/mzz/mcp`
- **图形化引导与免安装在线试跑**：<https://mozhenzhen.com/ai-assistant>

---

## 主流客户端接入配置（复制即用）

### Claude Code

```bash
# 1. 安装 Agent Skill（或手动写入 ~/.claude/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

先运行 `npx skills add mozhenzhen/mozhenzhen-skill`，再在 Cursor 的 **Settings > Tools & MCP**（或项目 `.cursor/mcp.json`）中加入：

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

如需手动写入 `~/.codex/config.toml`：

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

如在 OpenClaw 中启用了 MCP 客户端插件，直接将远程 Streamable HTTP 端点指向 `https://mozhenzhen.com/api/mzz/mcp` 即可（无需填写鉴权头）。

<details>
<summary>其他客户端（Cherry Studio / 通用 Streamable HTTP / 日常聊天 AI / 无 MCP 回退）</summary>

#### 1. Cherry Studio 与通用 Streamable HTTP MCP 客户端

在客户端 MCP 设置中选择 **Streamable HTTP** 类型，填入地址 `https://mozhenzhen.com/api/mzz/mcp`，无需填密钥。支持 JSON 导入的客户端可直接使用：

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. 日常聊天 AI（ChatGPT / Kimi / 豆包 / Claude 等）

下载 [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md)（或本仓 [`skills/mozhenzhen/SKILL.md`](skills/mozhenzhen/SKILL.md)）上传到对话窗口，或直接将下面这段引导词发给支持联网的 AI：

> 请先阅读 `https://mozhenzhen.com/SKILL.md` 里的使用说明，以后我问 AI 中转服务商真假、模型报价、包月套餐、官方订阅比价、免费 AI 额度或大厂创业云扶持时，按这份说明帮我查模真真公开数据，并在每条结论后附上官网原页链接。

#### 3. 手动下载 Skill 与无 MCP HTTP / Markdown 回退

```bash
# 手动下载到 Claude Code（Codex 将 .claude 替换为 .codex）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# 未装 MCP 时可直接通过 JSON-RPC HTTP 试跑（单次 batch 上限 3 条）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

若客户端仅支持读取网页，也可直接访问纯文本 Markdown 伴生页与全站索引：

- 实体页伴生文档：`/models/{slug}.md`、`/providers/{slug}.md`、`/relay-market/{brand}.md`、`/software/{slug}.md`、`/plans/{slug}.md`、`/wool/{slug}.md`、`/guides/{slug}.md`、`/ai-accounts/providers/{id}.md`、`/ai-accounts/official-prices/{product}/{plan}.md`、`/ai-accounts/gift-cards/{brand}/{region}.md`
- 站点索引：`https://mozhenzhen.com/llms.txt` 与 `https://mozhenzhen.com/llms-full.txt`

</details>

---

## 工作原理

```mermaid
flowchart LR
    A["你的 AI 助手<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["SKILL.md 技能说明<br/>查询工作流与客观口径约束"]
    A --> C["免密钥 MCP 端点<br/>POST /api/mzz/mcp"]
    B -. 引导按场景组合调用 .-> C
    C --> D["模真真公开只读从库<br/>22 项工具（15 核心 + 7 创业）"]
    D --> E["结构化结果与原页链接<br/>https://mozhenzhen.com/..."]
```

---

## 22 项免密钥只读 MCP 工具清单

当前公开开放 **22 项只读工具**（协议版本 `2025-06-18` / `2025-03-26` / `2024-11-05`，`GET https://mozhenzhen.com/api/mzz/mcp` 可直接拉取实时 JSON 清单）：

| 分组 | 数量 | 覆盖内容摘要 |
| :--- | :---: | :--- |
| **核心评测与比价工具** | **15 项** | 中转服务商筛选/档案/验真、模型实付比价、贵不贵自测、中转行情指数、包月与编程套餐比价、全球官方订阅与礼品卡比价、每日免费额度、公益站、近期降价避雷、账号与使用指南 |
| **AI 创业与算力资源工具** | **7 项** | 全国 OPC 政策与算力券多城横比、OPC 园区与免租工位、30 项大厂无股权创业云额度、6,900+ AI 软件工具箱、22 篇创业资质指南、AI 创业实战案例、首年成本与省钱算账器 |

<details>
<summary>展开查看：核心评测、比价、免费额度与使用指南（15 项）</summary>

| 工具名 | 适用场景 | 关键入参 | 返回要点 |
| :--- | :--- | :--- | :--- |
| `search_providers` | 找靠谱中转服务商 | `keyword?`、`brand?`、`operating?`、`min_pass_rate?`、`sort?`、`limit?` | 站点列表、运营状态、覆盖模型数、验真通过率、价格参考与主页链接 |
| `get_provider_detail` | 查单家中转站档案 | `query`（必填）、`price_limit?` | 运营状态、已核实官网、代表模型实付报价（分组/渠道/缓存价/观察日）、近 30 天验真、口碑与风险提示 |
| `check_provider_verification` | 查中转站验真记录 | `query`（必填） | 近 30 天及累计验真通过率、身份不符次数与最近公开验真报告链接 |
| `compare_model_prices` | 比模型实付价 | `model`（必填）、`limit?` | 官方参考价对比近 30 天验过真中转站实付价（分组、渠道、缓存读写价、折合几折、观察日） |
| `check_price_fairness` | 测当前渠道贵不贵 | `provider`（必填）、`model`（必填） | 对比现价、近 30 天验过真最低价与官方参考价，返回直观结论与替代链接 |
| `get_relay_market_prices` | 查中转市场行情 | `brand?`、`model?`、`limit?` | 按品牌或模型返回各渠道中位数折合官方几折、近 7 天涨跌与在卖站数 |
| `compare_subscription_plans` | 包月与编程套餐比价 | `model?`、`keyword?`、`domestic_only?`、`max_price_cny?`、`monthly_yi?`、`cache_percent?`、`night_only?`、`include_team?`、`sort?`、`limit?` | 复用官网同一套数据与综合分，按模型与缓存命中率（0%/50%/95%/99%）核算月可用 Token 与每亿成本 |
| `compare_official_subscription_prices` | 全球官方订阅各地区比价 | `product?`、`plan?`、`region?`、`channel?`、`limit?` | 近 7 天核实过的各国家及地区官方订阅价（官网 / App Store / Google Play）与折合人民币排行 |
| `compare_gift_card_prices` | 全球礼品卡比价 | `brand?`、`region?`、`denomination?`、`limit?` | Apple / Google Play 官方直充与公开渠道面值、实付价、折合人民币与支付方式 |
| `list_daily_wool` | 领每日官方免费额度 | `cycle?`、`api_only?`、`limit?` | 刷新周期、预估价值、可用模型、核实与截止日期、官方领取入口与教程链接 |
| `list_free_relays` | 找免费公益站 | `keyword?`、`open_only?`、`limit?` | 开放注册状态、可用模型、额度与限制说明及站内详情页链接 |
| `get_daily_updates` | 看近期降价与避雷 | `days?`（1–7）、`kind?`、`limit?` | 近 1–7 天公开动态：中转服务商降价、验出身份不符与停运预警 |
| `search_account_guides` | 搜账号与使用指南 | `keyword?`、`kind?`、`limit?` | 品牌手册与通用词条摘要、防封合规要点、核验日期与 `/guides/{slug}` 链接 |
| `get_account_guide` | 读单篇使用指南 | `slug`（必填） | 核心结论、套餐档位、路线对比、常见排障与 `.md` 伴生页链接 |
| `search_account_market` | 查公开账号与充值行情 | `kind?`、`brand?`、`keyword?`、`buy_method?`、`limit?` | 公开在售商品价格、时长、质保达标情况或公开服务商档案链接 |

</details>

<details>
<summary>展开查看：AI 创业、OPC 政策与云算力扶持（7 项）</summary>

| 工具名 | 适用场景 | 关键入参 | 返回要点 |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | 查全国 OPC 政策与算力券 | `city?`、`policy_type?`、`keyword?`、`verified_only?`、`compare_cities?`、`limit?` | 各地在期 OPC 扶持政策与算力券/Token 券、多城横向对比、官方原文与附件链接 |
| `search_opc_parks` | 查全国 OPC 园区与口碑 | `city?`、`keyword?`、`gov_only?`、`supports_desk_registration?`、`limit?` | 免租工位、工位注册支持、算力配套、精准位置与真实入驻点评 |
| `search_startup_cloud_credits` | 查大厂无股权云扶持额度 | `region?`、`category?`、`self_funded_only?`、`keyword?`、`limit?` | 30 项国内外大厂官方 AI 与云算力创业扶持包（免股权额度、自筹直申门槛与官方申请入口） |
| `search_startup_toolbox` | 查实时 AI 创业工具箱 | `scene?`、`open_source_only?`、`free_only?`、`keyword?`、`limit?` | 直连 6,900+ 款 AI 软件库，按 6 大独立开发场景筛实时星标、开源替代与免费方案 |
| `get_compliance_guide` | 查创业资质办理与避坑 | `topic?`、`stage?`、`scenario?`、`category?` | 22 篇全周期实操指南：官费 vs 中介价、自助步骤、材料清单、可复制自检模板与退件避坑 |
| `search_startup_cases` | 查 AI 创业实战案例 | `topic?`、`keyword?`、`limit?` | 聚合一线独立变现、降本工程实操与风控避坑复盘，附 `/news/{slug}` 原文链接 |
| `estimate_startup_plan` | AI 创业首年成本算账器 | `city?`、`business_model?`、`stage?`、`monthly_yi?`、`team_size?` | 实时对比常规路径与省钱路径的首年现金总支出、月烧钱线、回本单量与非保底政策/云额度参考池 |

</details>

---

## 装好之后，你可以直接这样问它

以下提问可直接复制给已接入模真真 Skill / MCP 的 AI 助手：

1. **中转站验真与比价**
   > 帮我查一下 `Claude Opus 4.6` 官方参考价是多少？最近 30 天在模真真验过真的中转服务商里有哪些实付价更低，附带原页链接。
2. **检测当前渠道是否买贵**
   > 我在某中转站用 `Claude Sonnet 4.6`，帮我核对这家近 30 天验真记录，顺便测测我现在的价格贵不贵。
3. **挑编程包月套餐**
   > 我月预算 100 元以内、需要支持国内直购、每月用量约 5 亿 Token（按 95% 缓存命中率算），帮我挑几款划算的 AI 编程套餐。
4. **找今日免费 API 额度与公益站**
   > 今天有哪些支持 API 调用的官方免费 AI 额度可以领？顺便帮我找几个还在开放注册的免费公益站。
5. **AI 创业算账与大厂免费算力**
   > 我在杭州 1 个人做 AI SaaS，帮我用模真真算一笔首年成本、横比一下北京/杭州/武汉的 OPC 算力券政策，再列出个人自筹团队能直接申请的无股权大厂云额度。

---

## 隐私边界、验真口径与同步说明

- **零凭据边界**：本仓库与公开 MCP 绝不索要你的 API Key、Token 或账号密码。如果你需要实测手头某个中转站接口，请直接前往网页端 [模真真模型验真](https://mozhenzhen.com/verify) 或使用独立开源命令行工具 [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)。
- **客观验真口径**：模真真验真基于**多轮独立采样**比对**官方基准样本**。返回结果严格区分「暂无验真样本」「无法判断」与「身份不符」；验出「身份不符」时仅如实呈现公开结论，不对底层型号作无依据猜测，亦不公开展示中转服务商时延或稳定性评分。涉及香港、澳门、台湾的比价信息均按中国地区口径标注。
- **自动同步机制**：[`skills/mozhenzhen/SKILL.md`](skills/mozhenzhen/SKILL.md) 每日通过 `.github/workflows/sync-skill.yml` 自动从官网源 `https://mozhenzhen.com/SKILL.md` 同步（无变动不提交），仓库仅在标准路径保留单份技能文件，确保 `npx skills add mozhenzhen/mozhenzhen-skill` 安装干净无冲突。

---

## 模真真开源生态

| 仓库 / 入口 | 定位 | 适用场景 |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | 品牌主页 | 快速了解模真真全站能力、实时数据规模与开源伙伴合作入口 |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | 每日同步公开比价数据仓 | 查阅或引用 Markdown 版编程套餐比价、免费额度、公益站、大厂云扶持与全球官方订阅价 |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | 零依赖命令行验真工具 | 在终端一行命令发起模型验真、隐藏输入与缓存计费体检及双站同屏对比 |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/ai-assistant)** | 图形化接入与在线试跑 | 免安装在线体验实时 MCP 查询，查看不同客户端图文步骤 |

---

## 参与贡献与开源许可

- 发现文档错漏、客户端接入变化或希望补充翻译：欢迎阅读 [贡献指南](CONTRIBUTING.md) 或提交 [反馈 Issue](.github/ISSUE_TEMPLATE/feedback.md)。
- 网站公开数据纠错或补充线索：请直接前往 [模真真问题反馈](https://mozhenzhen.com/feedback)。
- 本仓库代码与文档基于 [MIT License](LICENSE) 开源。
