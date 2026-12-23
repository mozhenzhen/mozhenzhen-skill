<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-zh-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-zh-light.png" />
    <img alt="模真真 — 官方 Agent Skill 與 22 項免金鑰唯讀 MCP" src="../../assets/hero-zh-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">買 AI 前，先查模真真 — 官方 Agent Skill 與 22 項免金鑰唯讀公開 MCP</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <strong>繁體中文</strong> ·
  <a href="README.en.md">English</a> ·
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
  <a href="https://mozhenzhen.com/zh-hant/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/zh-hant/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="../../LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com/zh-hant">官網 mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">GitHub 首頁</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">公開比價資料庫</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill 與 MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">命令列驗真 CLI</a>
</p>

---

**[模真真（Mozhenzhen）](https://mozhenzhen.com/zh-hant)** 官方維護的 Agent Skill（`SKILL.md`）與公開唯讀 MCP 接入儲存庫。安裝後，你的程式設計助手或聊天 AI 可直接查詢模真真公開資料，免註冊、免登入、絕不索取 API Key，每條結論皆附可核對的 `mozhenzhen.com` 原頁連結。

> **中立立場**：對使用者免費 · 本身不販售 AI 服務 · 排名不收費 · 來源可核對

---

## 3 秒看懂：安裝後 AI 能直接幫你查什麼

| 驗真與中轉比價 | 方案與全球官方訂閱 | 每日免費額度與公益站 | AI 創業與算力扶持 |
| :--- | :--- | :--- | :--- |
| 覆蓋 **10,900+** 家中轉服務商與 **1,300+** 公開模型檔案。核查近 30 天驗真紀錄、官方價 vs 中轉實付價與快取價，判斷目前管道是否買貴。 | 對比 **141** 款在售包月與程式設計方案（按預算、月用量與 0%/50%/95%/99% 快取命中率核算），橫向比較全球各地區官方訂閱與禮品卡價格。 | 即時拉取 **124** 項官方免費 AI 額度與 **102** 個免費公益站，附更新週期、可用模型、核實與截止日期及官方領取入口。 | 涵蓋 **30** 項大廠無股權創業雲端額度、**6,900+** 款 AI 軟體工具箱、**22** 篇創業資質辦理指南、全國 OPC 政策園區與首年成本計算器。 |

---

## 一步上手

### 方式 1：安裝官方 Agent Skill（推薦程式設計助手使用）

適用於 Claude Code、Cursor、Codex、OpenClaw、Windsurf、Antigravity 等支援 Agent Skills 標準的客戶端：

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### 方式 2：直連免金鑰唯讀 MCP（Streamable HTTP）

搭配 MCP 後，你的 AI 助手可在對話中自動發起即時公開查詢，無需任何認證金鑰：

- **公開唯讀端點**：`https://mozhenzhen.com/api/mzz/mcp`
- **圖形化引導與免安裝線上試跑**：<https://mozhenzhen.com/zh-hant/ai-assistant>

---

## 主流客戶端接入設定（複製即用）

### Claude Code

```bash
# 1. 安装 Agent Skill（或手动写入 ~/.claude/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

先執行 `npx skills add mozhenzhen/mozhenzhen-skill`，再於 Cursor 的 **Settings > Tools & MCP**（或專案 `.cursor/mcp.json`）中加入：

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

如需手動寫入 `~/.codex/config.toml`：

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

若在 OpenClaw 中啟用了 MCP 客戶端外掛，直接將遠端 Streamable HTTP 端點指向 `https://mozhenzhen.com/api/mzz/mcp` 即可（無需填寫驗證標頭）。

<details>
<summary>其他客戶端（Cherry Studio / 通用 Streamable HTTP / 日常聊天 AI / 無 MCP 備援）</summary>

#### 1. Cherry Studio 與通用 Streamable HTTP MCP 客戶端

在客戶端 MCP 設定中選擇 **Streamable HTTP** 類型，填入網址 `https://mozhenzhen.com/api/mzz/mcp`，無需填寫金鑰。支援 JSON 匯入的客戶端可直接使用：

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

下載 [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md)（或本儲存庫 [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md)）上傳至對話視窗，或直接將下面這段引導詞傳送給支援連網的 AI：

> 請先閱讀 `https://mozhenzhen.com/SKILL.md` 裡的使用說明，以後我詢問 AI 中轉服務商真假、模型報價、包月方案、官方訂閱比價、免費 AI 額度或大廠創業雲端扶持時，請依這份說明幫我查詢模真真公開資料，並在每條結論後附上官網原頁連結。

#### 3. 手動下載 Skill 與無 MCP HTTP / Markdown 備援

```bash
# 手动下载到 Claude Code（Codex 将 .claude 替换为 .codex）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# 未装 MCP 时可直接通过 JSON-RPC HTTP 试跑（单次 batch 上限 3 条）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

若客戶端僅支援讀取網頁，也可直接存取純文字 Markdown 伴生頁與全站索引：

- 實體頁伴生文件：`/models/{slug}.md`、`/providers/{slug}.md`、`/relay-market/{brand}.md`、`/software/{slug}.md`、`/plans/{slug}.md`、`/wool/{slug}.md`、`/guides/{slug}.md`、`/ai-accounts/providers/{id}.md`、`/ai-accounts/official-prices/{product}/{plan}.md`、`/ai-accounts/gift-cards/{brand}/{region}.md`
- 站點索引：`https://mozhenzhen.com/llms.txt` 與 `https://mozhenzhen.com/llms-full.txt`

</details>

---

## 運作原理

```mermaid
flowchart LR
    A["你的 AI 助手<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["SKILL.md 技能說明<br/>查詢工作流程與客觀口徑約束"]
    A --> C["免金鑰 MCP 端點<br/>POST /api/mzz/mcp"]
    B -. 引导按场景组合调用 .-> C
    C --> D["模真真公開唯讀從庫<br/>22 項工具（15 核心 + 7 創業）"]
    D --> E["結構化結果與原頁連結<br/>https://mozhenzhen.com/..."]
```

---
## 22 項免金鑰唯讀 MCP 工具清單

目前公開開放 **22 項唯讀工具**（協定版本 `2025-06-18` / `2025-03-26` / `2024-11-05`，`GET https://mozhenzhen.com/api/mzz/mcp` 可直接拉取即時 JSON 清單）：

| 分組 | 數量 | 涵蓋內容摘要 |
| :--- | :---: | :--- |
| **核心評測與比價工具** | **15 項** | 中轉服務商篩選/檔案/驗真、模型實付比價、貴不貴自測、中轉行情指數、包月與程式設計方案比價、全球官方訂閱與禮品卡比價、每日免費額度、公益站、近期降價避雷、帳號與使用指南 |
| **AI 創業與算力資源工具** | **7 項** | 全國 OPC 政策與算力券多城橫向對比、OPC 園區與免租辦公位、30 項大廠無股權創業雲端額度、6,900+ AI 軟體工具箱、22 篇創業資質指南、AI 創業實戰案例、首年成本與省錢試算器 |

<details>
<summary>展開查看：核心評測、比價、免費額度與使用指南（15 項）</summary>

| 工具名稱 | 適用場景 | 關鍵輸入參數 | 回傳要點 |
| :--- | :--- | :--- | :--- |
| `search_providers` | 找靠譜中轉服務商 | `keyword?`、`brand?`、`operating?`、`min_pass_rate?`、`sort?`、`limit?` | 站點列表、營運狀態、涵蓋模型數、驗真通過率、價格參考與首頁連結 |
| `get_provider_detail` | 查單家中轉站檔案 | `query`（必填）、`price_limit?` | 營運狀態、已核實官網、代表模型實付報價（分組/通道/快取價/觀察日）、近 30 天驗真、口碑與風險提示 |
| `check_provider_verification` | 查中轉站驗真紀錄 | `query`（必填） | 近 30 天及累計驗真通過率、身分不符次數與最近公開驗真報告連結 |
| `compare_model_prices` | 比模型實付價 | `model`（必填）、`limit?` | 官方參考價對比近 30 天驗過真中轉站實付價（分組、通道、快取讀寫價、折合幾折、觀察日） |
| `check_price_fairness` | 測目前通道貴不貴 | `provider`（必填）、`model`（必填） | 對比現價、近 30 天驗過真最低價與官方參考價，回傳直覺結論與替代連結 |
| `get_relay_market_prices` | 查中轉市場行情 | `brand?`、`model?`、`limit?` | 依品牌或模型回傳各通道中位數折合官方幾折、近 7 天漲跌與在售站數 |
| `compare_subscription_plans` | 包月與程式設計方案比價 | `model?`、`keyword?`、`domestic_only?`、`max_price_cny?`、`monthly_yi?`、`cache_percent?`、`night_only?`、`include_team?`、`sort?`、`limit?` | 複用官網同一套資料與綜合評分，依模型與快取命中率（0%/50%/95%/99%）核算月可用 Token 與每億成本 |
| `compare_official_subscription_prices` | 全球官方訂閱各地區比價 | `product?`、`plan?`、`region?`、`channel?`、`limit?` | 近 7 天核實過的各國家及地區官方訂閱價（官網 / App Store / Google Play）與折合人民幣排行 |
| `compare_gift_card_prices` | 全球禮品卡比價 | `brand?`、`region?`、`denomination?`、`limit?` | Apple / Google Play 官方直充與公開通道面額、實付價、折合人民幣與支付方式 |
| `list_daily_wool` | 領每日官方免費額度 | `cycle?`、`api_only?`、`limit?` | 更新週期、預估價值、可用模型、核實與截止日期、官方領取入口與教學連結 |
| `list_free_relays` | 找免費公益站 | `keyword?`、`open_only?`、`limit?` | 開放註冊狀態、可用模型、額度與限制說明及站內詳情頁連結 |
| `get_daily_updates` | 看近期降價與避雷 | `days?`（1–7）、`kind?`、`limit?` | 近 1–7 天公開動態：中轉服務商降價、驗出身分不符與停運預警 |
| `search_account_guides` | 搜帳號與使用指南 | `keyword?`、`kind?`、`limit?` | 品牌手冊與通用詞條摘要、防封合規要點、核驗日期與 `/guides/{slug}` 連結 |
| `get_account_guide` | 讀單篇使用指南 | `slug`（必填） | 核心結論、方案檔位、路線對比、常見疑難排解與 `.md` 伴生頁連結 |
| `search_account_market` | 查公開帳號與儲值行情 | `kind?`、`brand?`、`keyword?`、`buy_method?`、`limit?` | 公開在售商品價格、時長、保固達標情況或公開服務商檔案連結 |

</details>

<details>
<summary>展開查看：AI 創業、OPC 政策與雲端算力扶持（7 項）</summary>

| 工具名稱 | 適用場景 | 關鍵輸入參數 | 回傳要點 |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | 查全國 OPC 政策與算力券 | `city?`、`policy_type?`、`keyword?`、`verified_only?`、`compare_cities?`、`limit?` | 各地在期 OPC 扶持政策與算力券/Token 券、多城橫向對比、官方原文與附件連結 |
| `search_opc_parks` | 查全國 OPC 園區與口碑 | `city?`、`keyword?`、`gov_only?`、`supports_desk_registration?`、`limit?` | 免租辦公位、辦公位登記支援、算力配套、精準位置與真實進駐評價 |
| `search_startup_cloud_credits` | 查大廠無股權雲端扶持額度 | `region?`、`category?`、`self_funded_only?`、`keyword?`、`limit?` | 30 項國內外大廠官方 AI 與雲端算力創業扶持包（免股權額度、自籌直申門檻與官方申請入口） |
| `search_startup_toolbox` | 查即時 AI 創業工具箱 | `scene?`、`open_source_only?`、`free_only?`、`keyword?`、`limit?` | 直連 6,900+ 款 AI 軟體庫，依 6 大獨立開發場景篩選即時星標、開源替代與免費方案 |
| `get_compliance_guide` | 查創業資質辦理與避坑 | `topic?`、`stage?`、`scenario?`、`category?` | 22 篇全週期實作指南：規費 vs 代辦費、自助步驟、文件清單、可複製自檢範本與退件避坑 |
| `search_startup_cases` | 查 AI 創業實戰案例 | `topic?`、`keyword?`、`limit?` | 彙整一線獨立變現、降本工程實作與風控避坑覆盤，附 `/news/{slug}` 原文連結 |
| `estimate_startup_plan` | AI 創業首年成本試算器 | `city?`、`business_model?`、`stage?`、`monthly_yi?`、`team_size?` | 即時對比常規路徑與省錢路徑的首年現金總支出、月燒錢線、回本單量與非保底政策/雲端額度參考池 |

</details>

---
## 裝好之後，你可以直接這樣問它

以下提問可直接複製給已接入模真真 Skill / MCP 的 AI 助手：

1. **中轉站驗真與比價**
   > 幫我查一下 `Claude Opus 4.6` 官方參考價是多少？最近 30 天在模真真驗過真的中轉服務商裡有哪些實付價更低，附帶原頁連結。
2. **檢測目前管道是否買貴**
   > 我在某中轉站用 `Claude Sonnet 4.6`，幫我核對這家近 30 天驗真紀錄，順便測測我現在的價格貴不貴。
3. **挑編程包月方案**
   > 我月預算 100 元以內、需要支援國內直購、每月用量約 5 億 Token（按 95% 快取命中率算），幫我挑幾款划算的 AI 編程方案。
4. **找今日免費 API 額度與公益站**
   > 今天有哪些支援 API 呼叫的官方免費 AI 額度可以領？順便幫我找幾個還在開放註冊的免費公益站。
5. **AI 創業算帳與大廠免費算力**
   > 我在杭州 1 個人做 AI SaaS，幫我用模真真算一筆首年成本、橫向比較一下北京/杭州/武漢的 OPC 算力券政策，再列出個人自籌團隊能直接申請的無股權大廠雲端額度。

---

## 隱私邊界、驗真口徑與同步說明

- **零憑證邊界**：本儲存庫與公開 MCP 絕不索要你的 API Key、Token 或帳號密碼。如果你需要實測手頭某個中轉站介面，請直接前往網頁端 [模真真模型驗真](https://mozhenzhen.com/zh-hant/verify) 或使用獨立開源命令列工具 [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)。
- **客觀驗真口徑**：模真真驗真基於**多輪獨立採樣**比對**官方基準樣本**。回傳結果嚴格區分「暫無驗真樣本」「無法判斷」與「身分不符」；驗出「身分不符」時僅如實呈現公開結論，不對底層型號作無依據猜測，亦不公開展示中轉服務商延遲或穩定性評分。涉及香港、澳門、台灣的比價資訊均按中國地區口徑標註。
- **自動同步機制**：[`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) 每日透過 `.github/workflows/sync-skill.yml` 自動從官網來源 `https://mozhenzhen.com/SKILL.md` 同步（無變動不提交），儲存庫僅在標準路徑保留單份技能檔案，確保 `npx skills add mozhenzhen/mozhenzhen-skill` 安裝乾淨無衝突。

---

## 模真真開源生態

| 儲存庫 / 入口 | 定位 | 適用情境 |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | 品牌首頁 | 快速了解模真真全站能力、即時資料規模與開源夥伴合作入口 |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | 每日同步公開比價資料庫 | 查閱或引用 Markdown 版編程方案比價、免費額度、公益站、大廠雲端扶持與全球官方訂閱價 |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | 零相依命令列驗真工具 | 在終端機一行指令發起模型驗真、隱藏輸入與快取計費健檢及雙站同螢幕對比 |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/zh-hant/ai-assistant)** | 圖形化接入與線上試跑 | 免安裝線上體驗即時 MCP 查詢，查看不同用戶端圖文步驟 |

---

## 參與貢獻與開源授權

- 發現文件錯漏、用戶端接入變化或希望補充翻譯：歡迎閱讀 [貢獻指南](../../CONTRIBUTING.md) 或提交 [回報 Issue](../../.github/ISSUE_TEMPLATE/feedback.md)。
- 網站公開資料糾錯或補充線索：請直接前往 [模真真問題回報](https://mozhenzhen.com/zh-hant/feedback)。
- 本儲存庫程式碼與文件基於 [MIT License](../../LICENSE) 開源。
