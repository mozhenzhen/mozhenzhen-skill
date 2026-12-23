<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="模真真 — 公式Agent Skillと22項目のキー不要読み取り専用MCP" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">AIを購入する前に、まずは模真真でチェック — 公式Agent Skillと22項目のキー不要・読み取り専用公開MCP</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="README.zh-hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a> ·
  <strong>日本語</strong> ·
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
  <a href="https://mozhenzhen.com/ja/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/ja/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="../../LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com/ja">公式サイト mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">GitHubプロフィール</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">公開価格比較データリポジトリ</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent SkillとMCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">コマンドライン検証CLI</a>
</p>

---

**[模真真（Mozhenzhen）](https://mozhenzhen.com/ja)** が公式に維護するAgent Skill（`SKILL.md`）と公開読み取り専用MCP接続リポジトリです。インストールすると、コーディングアシスタントやチャットAIから模真真の公開データを直接照会できます。登録・ログイン不要、APIキーを求めることは一切なく、各結論には照合可能な `mozhenzhen.com` 原本ページへのリンクが付きます。

> **中立的な立場**：ユーザーに無料 · 自身ではAIサービスを販売しない · ランキングは有料化しない · 出典は照合可能

---

## 3秒でわかる：インストール後にAIが直接調べてくれること

> **集計時点 · 2026-12-23** · [毎日更新のデータ表](https://github.com/mozhenzhen/ai-pricing-and-free-quota/tree/main/data)

| 検証とAPIプロバイダー比較 | プランと世界各地域の公式サブスク | 毎日の無料枠と無料リレー | AI起業と計算リソース支援 |
| :--- | :--- | :--- | :--- |
| **10,900+** 社のAPIプロバイダー（リレー）と **1,300+** 件の公開モデルアーカイブを収録。直近30日間の検証記録、公式価格 vs リレー実支払価格・キャッシュ価格を照合し、現在の経路が割高かどうかを判断できます。 | **143** 件の販売中月額プラン・コーディングプランを比較（予算、月間使用量、0%/50%/95%/99% のキャッシュヒット率で試算）。世界各地域の公式サブスクとギフト券価格も横断比較できます。 | **124** 件の公式無料AI枠と **103** 件の無料リレーを取得。更新周期、利用可能モデル、確認日・期限、公式の受取入口を併記します。 | **30** 件の大手クラウドによる株式非取得型の起業向けクレジット、**6,900+** 件のAIソフトツールボックス、**22** 編の起業資格・手続きガイド、全国のOPC政策パーク、初年度コスト計算ツールをカバーします。 |

---

## すぐに始める

### 方法1：公式Agent Skillをインストール（コーディングアシスタントに推奨）

Claude Code、Cursor、Codex、OpenClaw、Windsurf、Antigravity など、Agent Skills標準に対応するクライアントで利用できます：

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### 方法2：キー不要の読み取り専用MCPへ直接接続（Streamable HTTP）

MCPを組み込むと、AIアシスタントが会話中にリアルタイムの公開クエリを自動実行できます。認証キーは一切不要です：

- **公開読み取り専用エンドポイント**：`https://mozhenzhen.com/api/mzz/mcp`
- **GUIガイドとインストール不要のオンライン試用**：<https://mozhenzhen.com/ja/ai-assistant>

---

## 主要クライアントの接続設定（コピーしてすぐ使える）

### Claude Code

```bash
# 1. Agent Skillをインストール（または手動で ~/.claude/skills/mozhenzhen/SKILL.md に書き込み）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. キー不要の読み取り専用MCPサーバーを追加
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

まず `npx skills add mozhenzhen/mozhenzhen-skill` を実行し、Cursorの **Settings > Tools & MCP**（またはプロジェクトの `.cursor/mcp.json`）に以下を追加します：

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
# 1. Agent Skillをインストール（curlで ~/.codex/skills/mozhenzhen/SKILL.md にダウンロードも可能）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. キー不要の読み取り専用MCPサーバーを追加
codex mcp add mozhenzhen --url https://mozhenzhen.com/api/mzz/mcp
```

`~/.codex/config.toml` に手動で書き込む場合：

```toml
[mcp_servers.mozhenzhen]
url = "https://mozhenzhen.com/api/mzz/mcp"
```

### OpenClaw

```bash
# 方法A：標準Skills CLIでインストール
npx skills add mozhenzhen/mozhenzhen-skill

# 方法B：公式サイトのソースからローカルスキルディレクトリへ直接書き込み
mkdir -p ~/.openclaw/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.openclaw/skills/mozhenzhen/SKILL.md
```

OpenClawでMCPクライアントプラグインを有効にしている場合は、リモートのStreamable HTTPエンドポイントを `https://mozhenzhen.com/api/mzz/mcp` に向けるだけです（認証ヘッダーの記入は不要）。

<details>
<summary>その他のクライアント（Cherry Studio / 汎用Streamable HTTP / 日常チャットAI / MCPなしのフォールバック）</summary>

#### 1. Cherry Studioと汎用Streamable HTTP MCPクライアント

クライアントのMCP設定で **Streamable HTTP** タイプを選び、アドレス `https://mozhenzhen.com/api/mzz/mcp` を入力します。キーの記入は不要です。JSONインポートに対応したクライアントでは以下をそのまま利用できます：

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. 日常使いのチャットAI（ChatGPT / Kimi / 豆包 / Claude など）

[`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md)（または本リポジトリの [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md)）をダウンロードして対話ウィンドウにアップロードするか、以下のガイド文をそのままネット接続対応のAIに送ってください：

> まず `https://mozhenzhen.com/SKILL.md` の利用説明をお読みください。今後、私がAPIプロバイダーの真偽、モデル料金、月額プラン、公式サブスクの価格比較、無料AI枠、大手クラウドの起業支援について尋ねたときは、この説明に従って模真真の公開データを調べ、各結論の後に公式サイトの原本ページへのリンクを付けてください。

#### 3. Skillの手動ダウンロードとMCPなしのHTTP / Markdownフォールバック

```bash
# Claude Codeへ手動ダウンロード（Codexでは .claude を .codex に置換）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# MCP未導入時はJSON-RPC HTTPで直接試行可能（1回のbatch上限は3件）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

クライアントがWebページの読み取りのみに対応している場合は、プレーンテキストのMarkdown併設ページとサイト全体のインデックスに直接アクセスできます：

- エンティティページの併設ドキュメント：`/models/{slug}.md`、`/providers/{slug}.md`、`/relay-market/{brand}.md`、`/software/{slug}.md`、`/plans/{slug}.md`、`/wool/{slug}.md`、`/guides/{slug}.md`、`/ai-accounts/providers/{id}.md`、`/ai-accounts/official-prices/{product}/{plan}.md`、`/ai-accounts/gift-cards/{brand}/{region}.md`
- サイトインデックス：`https://mozhenzhen.com/llms.txt` と `https://mozhenzhen.com/llms-full.txt`

</details>

---

## 仕組み

```mermaid
flowchart LR
    A["あなたのAIアシスタント<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["SKILL.md スキル説明<br/>照会ワークフローと客観的基準の制約"]
    A --> C["キー不要のMCPエンドポイント<br/>POST /api/mzz/mcp"]
    B -.->|"シナリオに応じた組み合わせ呼び出しを案内"| C
    C --> D["模真真公開読み取り専用レプリカ<br/>22ツール（15コア + 7起業）"]
    D --> E["構造化結果と元ページリンク<br/>https://mozhenzhen.com/..."]
```

---
## 22 項のキー不要・読み取り専用 MCP ツール一覧

現在、**22 項の読み取り専用ツール**を一般公開しています（プロトコルバージョン `2025-06-18` / `2025-03-26` / `2024-11-05`、`GET https://mozhenzhen.com/api/mzz/mcp` からリアルタイム JSON 一覧を直接取得できます）：

| グループ | 数量 | カバー内容の概要 |
| :--- | :---: | :--- |
| **コア評価・価格比較ツール** | **15 項** | APIプロバイダーの絞り込み/プロフィール/モデル検証、モデル実支払い価格比較、高いかどうかのセルフチェック、リレー相場指数、月額プランとコーディングプランの比較、世界の公式サブスクとギフト券の比較、毎日の無料枠、無料リレー、最近の値下げ・注意情報、アカウントと利用ガイド |
| **AI起業・計算資源ツール** | **7 項** | 全国 OPC 政策と計算資源券の複数都市横断比較、OPC パークと無償工位、30 項の大手企業による株式非取得型起業クラウド枠、6,900+ の AIソフトツールボックス、22 篇の起業資格ガイド、AI起業の実践事例、初年度コストと節約計算ツール |

<details>
<summary>展開して表示：コア評価、価格比較、無料枠、利用ガイド（15 項）</summary>

| ツール名 | 利用シーン | 主な入力パラメータ | 返却内容の要点 |
| :--- | :--- | :--- | :--- |
| `search_providers` | 信頼できるAPIプロバイダーを探す | `keyword?`、`brand?`、`operating?`、`min_pass_rate?`、`sort?`、`limit?` | サイト一覧、運営状況、対応モデル数、モデル検証合格率、価格参考とホームページリンク |
| `get_provider_detail` | 単一のAPIプロバイダーのプロフィールを調べる | `query`（必須）、`price_limit?` | 運営状況、確認済み公式サイト、代表モデルの実支払い見積もり（グループ/チャネル/キャッシュ価格/観測日）、直近 30 日のモデル検証、評判とリスク提示 |
| `check_provider_verification` | APIプロバイダーのモデル検証記録を調べる | `query`（必須） | 直近 30 日および累計のモデル検証合格率、同一性不一致の回数、直近の公開モデル検証レポートへのリンク |
| `compare_model_prices` | モデルの実支払い価格を比較する | `model`（必須）、`limit?` | 公式参考価格と、直近 30 日にモデル検証済みのAPIプロバイダーの実支払い価格を比較（グループ、チャネル、キャッシュ読み書き価格、割引率、観測日） |
| `check_price_fairness` | 現在のチャネルが高いかどうかをチェックする | `provider`（必須）、`model`（必須） | 現在価格、直近 30 日にモデル検証済みの最安値、公式参考価格を比較し、分かりやすい結論と代替リンクを返却 |
| `get_relay_market_prices` | リレー市場の相場を調べる | `brand?`、`model?`、`limit?` | ブランドまたはモデル別に、各チャネルの中位値が公式価格の何割かを返却、直近 7 日の騰落と販売中サイト数 |
| `compare_subscription_plans` | 月額プランとコーディングプランを比較する | `model?`、`keyword?`、`domestic_only?`、`max_price_cny?`、`monthly_yi?`、`cache_percent?`、`night_only?`、`include_team?`、`sort?`、`limit?` | 公式サイトと同じデータセットと総合スコアを再利用し、モデル別・キャッシュヒット率（0%/50%/95%/99%）別に月間利用可能 Token と 1 億あたりコストを算出 |
| `compare_official_subscription_prices` | 世界の公式サブスクを地域別に比較する | `product?`、`plan?`、`region?`、`channel?`、`limit?` | 直近 7 日以内に確認済みの各国・地域の公式サブスク価格（公式サイト / App Store / Google Play）と人民元換算ランキング |
| `compare_gift_card_prices` | 世界のギフト券を比較する | `brand?`、`region?`、`denomination?`、`limit?` | Apple / Google Play 公式直接チャージと公開チャネルの額面、実支払い価格、人民元換算、支払い方法 |
| `list_daily_wool` | 毎日の公式無料枠を受け取る | `cycle?`、`api_only?`、`limit?` | 更新周期、推定価値、利用可能モデル、確認日と期限、公式受取入口とチュートリアルリンク |
| `list_free_relays` | 無料リレーを探す | `keyword?`、`open_only?`、`limit?` | 公開登録状況、利用可能モデル、枠と制限の説明、サイト内詳細ページリンク |
| `get_daily_updates` | 最近の値下げと注意情報を見る | `days?`（1〜7）、`kind?`、`limit?` | 直近 1〜7 日の公開動向：APIプロバイダーの値下げ、同一性不一致の検出、サービス停止の予警報 |
| `search_account_guides` | アカウントと利用ガイドを検索する | `keyword?`、`kind?`、`limit?` | ブランドマニュアルと汎用用語の要約、アカウント停止防止・コンプライアンスの要点、確認日、`/guides/{slug}` リンク |
| `get_account_guide` | 利用ガイドを 1 篇読む | `slug`（必須） | 核心となる結論、プラン階層、ルート比較、よくあるトラブルシューティング、`.md` 伴生ページリンク |
| `search_account_market` | 公開アカウントとチャージ相場を調べる | `kind?`、`brand?`、`keyword?`、`buy_method?`、`limit?` | 公開販売中の商品価格、期間、保証達成状況、または公開プロバイダープロフィールリンク |

</details>

<details>
<summary>展開して表示：AI起業、OPC 政策、クラウド計算資源支援（7 項）</summary>

| ツール名 | 利用シーン | 主な入力パラメータ | 返却内容の要点 |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | 全国の OPC 政策と計算資源券を調べる | `city?`、`policy_type?`、`keyword?`、`verified_only?`、`compare_cities?`、`limit?` | 各地の有効期間内 OPC 支援政策と計算資源券/Token 券、複数都市の横断比較、公式原文と添付リンク |
| `search_opc_parks` | 全国の OPC パークと評判を調べる | `city?`、`keyword?`、`gov_only?`、`supports_desk_registration?`、`limit?` | 無償工位、工位登録サポート、計算資源の付帯、正確な所在地、実際の入居レビュー |
| `search_startup_cloud_credits` | 大手企業の株式非取得型クラウド支援枠を調べる | `region?`、`category?`、`self_funded_only?`、`keyword?`、`limit?` | 30 項の国内外大手企業による公式 AI・クラウド計算資源起業支援パッケージ（株式非取得型枠、自己資金による直接申請の要件、公式申請入口） |
| `search_startup_toolbox` | リアルタイム AI起業ツールボックスを調べる | `scene?`、`open_source_only?`、`free_only?`、`keyword?`、`limit?` | 6,900+ 款の AIソフトライブラリに直結し、6 大の独立開発シーン別にリアルタイムのスター数、オープンソース代替、無料プランを絞り込み |
| `get_compliance_guide` | 起業資格の手続きと注意点を調べる | `topic?`、`stage?`、`scenario?`、`category?` | 22 篇の全ライフサイクル実践ガイド：公的費用 vs 仲介価格、セルフ手続き手順、必要書類一覧、再利用可能なセルフチェックテンプレート、返戻時の注意点 |
| `search_startup_cases` | AI起業の実践事例を調べる | `topic?`、`keyword?`、`limit?` | 一線の独立マネタイズ、コスト削減エンジニアリングの実践、リスク管理の振り返りを集約し、`/news/{slug}` 原文リンクを付記 |
| `estimate_startup_plan` | AI起業の初年度コスト計算ツール | `city?`、`business_model?`、`stage?`、`monthly_yi?`、`team_size?` | 通常ルートと節約ルートの初年度現金総支出、月次バーンレート、回収に必要な販売件数、非保証政策/クラウド枠の参考プールをリアルタイム比較 |

</details>

---
## インストール後は、そのまま次のように質問できます

以下の質問は、模真真 Skill / MCP を接続済みの AI アシスタントに直接コピーして送信できます：

1. **APIプロバイダー（リレー）のモデル検証と価格比較**
   > `Claude Opus 4.6` の公式参考価格はいくらか調べてください。過去 30 日間に模真真で検証済みの APIプロバイダーの中で、実支払価格がより安いものはどれか、元ページのリンク付きで教えてください。
2. **現在のチャネルで割高になっていないか確認**
   > ある APIプロバイダー（リレー）で `Claude Sonnet 4.6` を使っています。このプロバイダーの直近 30 日間の検証記録を照合し、あわせて現在の価格が割高かどうかも測ってください。
3. **コーディング向け月額プランを選ぶ**
   > 月予算 100 元以内、中国国内からの直接購入に対応、月間使用量は約 5 億 Token（キャッシュヒット率 95% で計算）です。コストパフォーマンスの良い AI コーディングプランをいくつか選んでください。
4. **本日の無料 API クォータと無料リレーを探す**
   > 本日、API 呼び出しに対応した公式の無料 AI クォータで受け取れるものはどれですか？あわせて、まだ登録受付中の無料リレーをいくつか探してください。
5. **AI起業のコスト試算と大手の無料計算資源**
   > 杭州で 1 人で AI SaaS を開発しています。模真真で初年度コストを試算し、北京／杭州／武漢の OPC 計算資源クーポン政策を横並びで比較したうえで、個人で自己調達するチームが直接申請できる非株式型の大手クラウドクレジットを挙げてください。

---

## プライバシーの境界、検証の基準、同期について

- **ゼロクレデンシャルの境界**：本リポジトリおよび公開 MCP は、お客様の API Key、Token、アカウントパスワードを一切要求しません。手元の APIプロバイダー（リレー）のインターフェースを実測する必要がある場合は、Web 版 [模真真モデル検証](https://mozhenzhen.com/ja/verify) に直接アクセスするか、独立したオープンソースのコマンドラインツール [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli) をご利用ください。
- **客観的な検証基準**：模真真の検証は、**複数回の独立サンプリング**により**公式基準サンプル**と比較する方式です。返却結果は「検証サンプルなし」「判定不能」「識別情報の不一致」を厳密に区別します。「識別情報の不一致」が検出された場合は、公開されている結論をありのままに提示するのみで、基盤となるモデルについて根拠のない推測は行わず、APIプロバイダーのレイテンシや安定性のスコアも公開しません。香港、マカオ、台湾に関する価格比較情報は、いずれも中国の地区区分に基づいて表記します。
- **自動同期の仕組み**：[`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) は毎日、`.github/workflows/sync-skill.yml` を介して公式ソース `https://mozhenzhen.com/SKILL.md` から自動的に同期します（変更がなければコミットしません）。リポジトリは標準パスにスキルファイルを 1 部のみ保持し、`npx skills add mozhenzhen/mozhenzhen-skill` のインストールがクリーンで競合しないことを保証します。

---

## 模真真オープンソースエコシステム

| リポジトリ / 入口 | 位置づけ | 想定される利用シーン |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | ブランドメインページ | 模真真のサイト全体の機能、リアルタイムなデータ規模、オープンソースパートナーの協業窓口を手早く把握 |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | 毎日同期する公開価格比較データリポジトリ | Markdown 版のコーディングプラン比較、無料クォータ、無料リレー、大手クラウド支援、世界の公式サブスク価格を閲覧・引用 |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | 依存ゼロのコマンドライン検証ツール | ターミナルで 1 行のコマンドからモデル検証、秘匿入力とキャッシュ課金のヘルスチェック、2 サイトの同一画面比較を実行 |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/ja/ai-assistant)** | グラフィカルな接続とオンライン試行 | インストール不要でリアルタイム MCP クエリをオンライン体験し、クライアントごとの図解手順を確認 |

---

## コントリビューションとオープンソースライセンス

- ドキュメントの誤り・漏れ、クライアント接続の変更、翻訳の追加希望を見つけた場合：[コントリビューションガイド](../../CONTRIBUTING.md) をご覧いただくか、[フィードバック Issue](../../.github/ISSUE_TEMPLATE/feedback.md) を送信してください。
- Web サイトの公開データの訂正や追加情報の提供：[模真真フィードバック](https://mozhenzhen.com/ja/feedback) に直接アクセスしてください。
- 本リポジトリのコードとドキュメントは [MIT License](../../LICENSE) に基づいてオープンソース化されています。
