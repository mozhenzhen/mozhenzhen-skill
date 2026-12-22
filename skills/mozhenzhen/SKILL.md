---
name: mozhenzhen
description: 买 AI 服务前查模真真（mozhenzhen.com）：查中转站真假验真与避雷、比模型官方价与中转实付价、测当前中转站贵不贵、挑包月与编程套餐、查每日免费额度与公益站，以及查全国 OPC 一人公司政策算力券、OPC 园区、大厂云扶持额度、实时创业工具箱、创业资质模板与多题材 AI 创业实战避坑案例。Use when verifying an AI API relay/proxy (中转站), checking verification pass rates or downtime/scam alerts, comparing official vs relay model prices, checking price fairness, comparing AI subscriptions, finding free AI credits and public relays, or researching Chinese OPC one-person-company subsidies/compute vouchers, OPC parks, cloud startup credit grants, live startup AI toolbox, startup compliance guides/checklists, and grounded AI entrepreneurship case studies on 模真真.
---

# 模真真 AI 助手技能

模真真（`https://mozhenzhen.com`）是买 AI 服务前查价、看验真、找免费额度的公开平台。本技能只读公开数据，免注册、免登录、不收 API Key；客户端一键接入见 `https://mozhenzhen.com/ai-assistant`。

## 方式一：优先使用 `mozhenzhen` MCP

- 端点：`https://mozhenzhen.com/api/mzz/mcp`（Streamable HTTP，免密钥、只读从库）
- 协议：`2025-06-18` / `2025-03-26` / `2024-11-05`；`GET` 返回 JSON 工具清单；JSON-RPC batch 单次 ≤ 3 条；字符串参数 ≤ 100 字。
- 返回：`result.content[0].text` 为可读中文汇总（带原始链接），`result.structuredContent` 为结构化 JSON。

### 22 个只读工具速查

| 工具名 | 场景 | 关键入参 | 返回要点 |
| --- | --- | --- | --- |
| `search_providers` | 找靠谱中转站 | `keyword?`、`brand?`（`openai`/`anthropic`/`google`/`deepseek`）、`operating?`（`active`/`inactive`/`classifying`）、`min_pass_rate?`（0–100）、`sort?`（`recommended`/`verification`/`price`/`models`）、`limit?`（1–20，默认 8） | 站点列表、运营状态、模型数、验真通过率、价格参考与主页链接 |
| `get_provider_detail` | 查单站档案 | `query`（必填，站名/slug/域名）、`price_limit?`（1–15，默认 6） | 运营状态、已核实官网、品牌、模型数、代表模型实付报价（分组/渠道/缓存价/观察日）、近 30 天验真、点评均分与风险提示 |
| `check_provider_verification` | 查验真记录 | `query`（必填，站名/slug/域名） | 验真通过率、不符次数与最近公开验真报告链接 |
| `compare_model_prices` | 比模型实付价 | `model`（必填，模型名/slug/model_code）、`limit?`（1–15，默认 8） | 官方参考价、近 30 天验过真中转站实付价（分组、渠道、缓存读写价、折合几折、观察日）；模糊未精中返最多 5 个 `candidates` |
| `check_price_fairness` | 测我这家贵不贵 | `provider`（必填）、`model`（必填） | 该站现价对比「近 30 天验过真最低价」和「官方价」的结论与替代链接 |
| `compare_subscription_plans` | 包月/编程套餐比价 | `model?`（如 `deepseek-v4.1-flash`）、`keyword?`、`domestic_only?`、`max_price_cny?`（月预算上限）、`monthly_yi?`（目标月用量亿 Token，默认 5）、`cache_percent?`（`0`/`50`/`95`/`99`，默认 95）、`night_only?`、`include_team?`、`sort?`（`score`/`quota`/`unit_price`/`price`）、`limit?`（1–20，默认 10） | 复用官网套餐比价同一套数据与综合分，含按模型换算的每月约可用 Token、每亿成本、是否够用、官方 API 对照与 `/plans/{slug}` 链接 |
| `list_daily_wool` | 领每日免费额度 | `cycle?`（`day`/`month`/`new`/`limited`）、`api_only?`（默认 `false`）、`limit?`（1–30，默认 12） | 周期、预估价值、可用模型、核实与截止日、官方领取入口、教程与 `/wool/{slug}` 链接 |
| `list_free_relays` | 找免费公益站 | `keyword?`、`open_only?`（默认 `false`）、`limit?`（1–20，默认 10） | 开放注册状态、可用模型、额度与限制说明及 `/free-relays/{id}` 链接 |
| `get_daily_updates` | 看降价与避雷 | `days?`（1–7，默认 3）、`kind?`（`all`/`price_drop`/`identity_mismatch`/`stopped`）、`limit?`（1–30，默认 12） | 近期中转站降价、验出身份不符、停运预警 |
| `search_account_guides` | 搜账号与使用指南 | `keyword?`、`kind?`（`product`/`common`/`playbook`/`block`）、`limit?`（1–20，默认 8） | 优先返回新版品牌手册与通用词条（兼查历史指南），含核心结论、核验日期与 `/guides/{slug}` 链接 |
| `get_account_guide` | 读单篇使用指南 | `slug`（必填，指南英文短名或产品关键词，自动兼容旧 slug） | 单篇指南的核心结论、套餐档位、路线对比、常见排障与站内原链 / `.md` 链接 |
| `compare_official_subscription_prices` | 官方订阅各国比价 | `product?`、`plan?`、`region?`（支持中文名或两位国家码）、`channel?`（`web`/`apple_app_store`/`google_play`）、`limit?`（1–20，默认 10） | 近 7 天核实过的各地区官方订阅价与折合人民币最低排行，附 `/ai-accounts/official-prices/{product}/{plan}` 与 `.md` 链接 |
| `compare_gift_card_prices` | 全球礼品卡比价 | `brand?`（`apple`/`google_play`）、`region?`、`denomination?`、`limit?`（1–20，默认 10） | 官方直充与第三方在售礼品卡面值、实付价、折合人民币与支持支付方式，附 `/ai-accounts/gift-cards/{brand}/{region}` 与 `.md` 链接 |
| `get_relay_market_prices` | 中转市场行情 | `brand?`（如 `claude`/`openai`/`gemini`）、`model?`、`limit?`（1–20，默认 12） | 各渠道中位数相对官方价折扣、近 7 天涨跌与在卖站数（至少 5 家在售），附 `/relay-market/{brand}` 与 `.md` 链接 |
| `search_account_market` | 搜买号商品与店铺 | `kind?`（`products`/`providers`）、`brand?`、`keyword?`、`buy_method?`（`own`/`ready`/`seat`/`shared`）、`limit?`（1–15，默认 8） | 公开在售 AI 账号/代充商品（含价格与质保达标标识）或公开账号服务商档案链接 |
| `search_opc_policies` | 查全国 OPC 政策与算力券 | `city?`、`policy_type?`（`compute_voucher`/`opc_support`/`rent_subsidy`/`tax_benefit` 等）、`keyword?`、`verified_only?`、`compare_cities?`（如 `北京,杭州,武汉`）、`limit?`（1–20） | 各地在期 OPC 扶持与算力券/Token券（默认聚焦正式细则政策，兼可查动态通知）、多城横向对比、官方正文原文、官方附件与 `/startup/policies/{slug}` 链接 |
| `search_opc_parks` | 查全国 OPC 园区与口碑 | `city?`、`keyword?`、`gov_only?`、`supports_desk_registration?`、`limit?`（1–20） | 全国 OPC 园区免租工位、工位注册支持、算力配套、精准坐标位置、真实入驻口碑分与 `/startup/parks/{slug}` 链接 |
| `search_startup_cloud_credits` | 查大厂创业云扶持额度 | `region?`（`cn_domestic`/`global`）、`category?`（`cloud_compute`/`ai_model`/`infra_db`/`dev_collab`）、`self_funded_only?`、`keyword?`、`limit?`（1–20） | 30 项国内外官方云算力与模型 API 创业扶持计划（含免股权最高额度、自筹直申门槛、实操避坑与官方申请入口），附 `/startup/resources#credit-{slug}` 链接 |
| `search_startup_toolbox` | 查实时 AI 创业工具箱 | `scene?`（`coding`/`multimodal`/`automation`/`knowledge`/`infra`/`apps`）、`open_source_only?`、`free_only?`、`keyword?`、`limit?`（1–12） | 实时直连模真真 6,900+ 款公开 AI 软件库，按 6 大独立开发/一人公司场景筛选最新高分工具、开源替代与免费方案，附 `/software/{slug}` 详情链接 |
| `get_compliance_guide` | 查 22 篇创业资质办理、模板与防割避坑 | `topic?`（如 `软著`/`算力券`/`备案`/`ICP许可`/`等保`/`出海收款`/`FDE定制单`/`GDPR`/`发明专利`/`开源协议`）、`stage?`（`setup`/`launch`/`license`/`ip`/`subsidy`/`ai_legal`）、`scenario?`、`category?` | 官方规费 vs 中介常见价对比、自助难度、周期、分步流程、材料清单、可复制实操自检模板、核心城市网办入口差异、高频退件原因与 `/startup/compliance/{slug}` 链接 |
| `search_startup_cases` | 查 AI 创业实战、降本工程与避坑案例 | `topic?`（`monetize`/`delivery`/`risk`）、`keyword?`、`limit?`（1–15） | 聚合模真真站内「独立变现 · AI 搞钱」「降本与工程实操」「风控与避坑警示」一线真实文章与复盘，附 `/news/{slug}` 原文链接 |
| `estimate_startup_plan` | AI 创业首年成本与省钱算账器 | `city?`（默认 `杭州`）、`business_model?`（`saas_cn`/`fde_b2b`/`overseas_ai`/`ai_content`）、`stage?`（`pre_company`/`new_opc`/`launching`）、`monthly_yi?`（0.1–500，默认 2）、`team_size?`（1–20，默认 1） | 实时算出「常规/找代办花法」vs「省钱路径」的首年现金总支出、一次性办证官费与中介价立省明细、每月烧钱线与回本单量，并单列非保底的政策补贴与免股权云额度参考池，附 `/startup/calculator` 链接 |

### 推荐组合工作流

1. **买中转站前核查**：`get_provider_detail`（未定站点先 `search_providers` 筛 `operating: "active"`）+ `check_provider_verification` + `get_daily_updates`（`kind: "identity_mismatch"` 或 `"stopped"`）。
2. **挑便宜真站 / 测贵不贵**：`compare_model_prices`（若返 `candidates`，改用精确 `slug`/`model_code` 重查）；已知用户当前站名与模型时，直接调 `check_price_fairness`。
3. **找免费额度与套餐**：先 `list_daily_wool`（需 API 加 `api_only: true`）和 `list_free_relays`（可加 `open_only: true`）；重度编程按月用调 `compare_subscription_plans`（可传 `model`、`max_price_cny`、`monthly_yi`、`domestic_only` 按官网同一套换算与综合分筛选）。
4. **AI 一人公司（OPC）起步算账、选城、拿算力券与办资质**：先调 `estimate_startup_plan` 按城市、业务形态、创业阶段与月 Token 用量一次出完整起步方案；需要横比多城再调 `search_opc_policies`（可传 `compare_cities: "北京,杭州,武汉"`）、`search_opc_parks` 与 `get_compliance_guide`。
5. **凑大厂免费算力、配工具栈与看实战复盘**：调 `search_startup_cloud_credits` 查自筹团队能直申的国内外云算力与模型额度，调 `search_startup_toolbox` 按场景筛最新开源/免费 AI 工具，再调 `search_startup_cases` 查变现、降本工程与风控避坑实战复盘。

## 方式二：未安装 MCP 时的回退

- **能发 HTTP 请求**：直接 `POST https://mozhenzhen.com/api/mzz/mcp`（`Content-Type: application/json`，免密钥；遇 HTTP `429` 按 `Retry-After` 等待后再试）：

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}
```

- **只能读网页**：直接读取只读 Markdown 伴生页与全站索引：
  - `https://mozhenzhen.com/models/{slug}.md`（模型）、`/providers/{slug}.md`（中转站）、`/relay-market/{brand}.md`（中转行情）、`/software/{slug}.md`（AI 软件）、`/plans/{slug}.md`（套餐）、`/wool/{slug}.md`（羊毛）、`/guides/{slug}.md`（使用指南）、`/ai-accounts/providers/{id}.md`（账号店铺）、`/ai-accounts/official-prices/{product}/{plan}.md`（官方订阅比价）、`/ai-accounts/gift-cards/{brand}/{region}.md`（礼品卡比价）
  - `https://mozhenzhen.com/llms-full.txt`（全站索引）、`https://mozhenzhen.com/llms.txt`（简版目录）

## 回答必须遵守的模真真口径

1. **保留数据上下文**：写清币种、计价单位、样本量与观察/核实时间（`updated_at`/`verified_at`/`confirmed_at`），不编造未返回字段。
2. **区分「暂无验真样本」与「身份不符」**：没测过不能说成假站；验出「身份不符」按公开结论实述，不得臆测成「更像某型号」。
3. **热度不是质量排名**：热度仅代表关注度，不代表质量或推荐，不做「绝对首选」「永不翻车」等承诺。
4. **买号商品不点名店铺横评**：只说明与常见价位的差价，不点名具体店铺做对比。
5. **每条结论必附原始链接**：必须带上 `https://mozhenzhen.com/...` 原始链接供用户核对。
6. **绝不索要凭据**：严禁向用户索要 API Key、Token 或账号密码；需自测中转站请引导至 `https://mozhenzhen.com/verify`。
