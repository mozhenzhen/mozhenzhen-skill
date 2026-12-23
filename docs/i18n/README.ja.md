<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="模真真 — 公式 Agent Skill と 22 種類のキー不要読み取り専用 MCP" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">AIを購入する前に、まずは模真真でチェック — 公式 Agent Skill と 22 項目のキー不要・読み取り専用公開 MCP</h3>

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
  <a href="https://github.com/mozhenzhen">GitHub ホーム</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">公開価格比較データリポジトリ</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill と MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">コマンドライン検証 CLI</a>
</p>

---

**[模真真（Mozhenzhen）](https://mozhenzhen.com/ja)** が公式にメンテナンスしている Agent Skill（`SKILL.md`）および公開・読み取り専用 MCP 連携リポジトリです。導入すると、お使いのコーディングアシスタントやチャット AI から模真真の公開データを直接照会できます。登録・ログイン不要で API Key を要求することも一切なく、すべての回答に検証可能な `mozhenzhen.com` の元ページリンクが付与されます。

> **中立的な立場**：ユーザー無料 · 自社で AI サービスを販売しない · ランキングに広告費を受け取らない · 情報源を検証可能

---

## 3 秒でわかる：導入後に AI が直接調べられること

| 検証とAPIプロバイダー価格比較 | プランと世界各地域の公式サブスク | 毎日の無料枠と無料リレー | AI起業と計算資源支援 |
| :--- | :--- | :--- | :--- |
| **10,900+** 社のAPIプロバイダーと **1,300+** の公開モデルプロファイルをカバーしています。直近 30 日間の検証記録、公式価格とリレー実質支払額およびキャッシュ価格を比較し、現在の利用ルートが割高でないか判断できます。 | 販売中の **141** 種類の月額・コーディングプランを比較し（予算、月間利用量、0%/50%/95%/99% のキャッシュヒット率に応じて試算）、世界各地域の公式サブスクとギフト券価格を横断比較します。 | **124** 件の公式無料 AI 枠と **102** 件の無料リレーをリアルタイムで取得し、更新サイクル、利用可能モデル、確認日・締切日、公式取得ページへのリンクを提供します。 | 大手クラウドによる **30** 件のエクイティ不要のスタートアップ向けクラウドクレジット、**6,900+** 本のAIソフトツールボックス、**22** 本の起業許認可手続きガイド、全国の OPC 政策パーク情報および初年度コスト計算ツールを網羅しています。 |

---

## かんたんスタート

### 方法 1：公式 Agent Skill をインストール（コーディングアシスタント推奨）

Claude Code、Cursor、Codex、OpenClaw、Windsurf、Antigravity など、Agent Skills 標準に対応するクライアントで利用できます：

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### 方法 2：キー不要・読み取り専用 MCP に直接接続（Streamable HTTP）

MCP と連携すると、AIアシスタントが会話中に自動でリアルタイムの公開データ照会を実行できます。認証キーは一切不要です：

- **公開・読み取り専用エンドポイント**：`https://mozhenzhen.com/api/mzz/mcp`
- **GUI ガイドとインストール不要のオンライン試用**：<https://mozhenzhen.com/ja/ai-assistant>

---

## 主要クライアントの接続設定（コピーしてすぐ利用可能）

### Claude Code

```bash
# 1. 安装 Agent Skill（或手动写入 ~/.claude/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

まず `npx skills add mozhenzhen/mozhenzhen-skill` を実行し、次に Cursor の **Settings > Tools & MCP**（またはプロジェクトの `.cursor/mcp.json`）に以下を追加します：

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

`~/.codex/config.toml` に手動で書き込む場合：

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

OpenClaw で MCP クライアントプラグインを有効にしている場合は、リモート Streamable HTTP エンドポイントに `https://mozhenzhen.com/api/mzz/mcp` を指定するだけで利用できます（認証ヘッダーの入力は不要です）。

<details>
<summary>その他のクライアント（Cherry Studio / 汎用 Streamable HTTP / 日常のチャット AI / MCP なしフォールバック）</summary>

#### 1. Cherry Studio および汎用 Streamable HTTP MCP クライアント

クライアントの MCP 設定で **Streamable HTTP** タイプを選択し、アドレスに `https://mozhenzhen.com/api/mzz/mcp` を入力します（キーの入力は不要です）。JSON インポートに対応しているクライアントでは以下をそのまま使用できます：

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. 日常のチャット AI（ChatGPT / Kimi / Doubao / Claude など）

[`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md)（または本リポジトリの [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md)）をダウンロードしてチャット画面にアップロードするか、Web 検索に対応した AI に以下のプロンプトをそのまま送信してください：

> まず `https://mozhenzhen.com/SKILL.md` に記載されている利用ガイドを読んでください。今後、私が AI のAPIプロバイダーの信頼性、モデル料金、月額プラン、公式サブスクの価格比較、無料 AI 枠、または大手クラウドのスタートアップ支援について質問した際は、このガイドに従って模真真の公開データを調べ、各回答の末尾に公式サイトの元ページリンクを添えてください。

#### 3. Skill の手動ダウンロードと MCP なし HTTP / Markdown フォールバック

```bash
# 手动下载到 Claude Code（Codex 将 .claude 替换为 .codex）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# 未装 MCP 时可直接通过 JSON-RPC HTTP 试跑（单次 batch 上限 3 条）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

クライアントが Web ページの読み取りのみに対応している場合は、プレーンテキストの Markdown コンパニオンページやサイト全体インデックスに直接アクセスすることもできます：

- エンティティページのコンパニオンドキュメント：`/models/{slug}.md`、`/providers/{slug}.md`、`/relay-market/{brand}.md`、`/software/{slug}.md`、`/plans/{slug}.md`、`/wool/{slug}.md`、`/guides/{slug}.md`、`/ai-accounts/providers/{id}.md`、`/ai-accounts/official-prices/{product}/{plan}.md`、`/ai-accounts/gift-cards/{brand}/{region}.md`
- サイトインデックス：`https://mozhenzhen.com/llms.txt` と `https://mozhenzhen.com/llms-full.txt`

</details>

---

## 仕組み

```mermaid
flowchart LR
    A["お使いの AIアシスタント<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["SKILL.md スキル説明<br/>クエリワークフローと客観基準の制約"]
    A --> C["キー不要 MCP エンドポイント<br/>POST /api/mzz/mcp"]
    B -. 引导按场景组合调用 .-> C
    C --> D["模真真 公開読み取り専用レプリカ<br/>22 ツール（コア 15 + 起業 7）"]
    D --> E["構造化結果と元ページリンク<br/>https://mozhenzhen.com/..."]
```

---
## 22件のキー不要・読み取り専用 MCP ツール一覧

現在、**22件の読み取り専用ツール**を公開しています（プロトコルバージョン `2025-06-18` / `2025-03-26` / `2024-11-05`、`GET https://mozhenzhen.com/api/mzz/mcp` からリアルタイムの JSON リストを直接取得できます）：

| カテゴリ | 件数 | 対象内容の概要 |
| :--- | :---: | :--- |
| **コア検証・価格比較ツール** | **15件** | APIプロバイダーの絞り込み/プロフィール/検証、モデル実質価格比較、割高セルフチェック、リレー相場指数、月額・コーディングプラン比較、グローバル公式サブスク・ギフト券比較、毎日の無料枠、無料リレー、最近の値下げ・リスク回避、アカウント・利用ガイド |
| **AI起業・計算リソースツール** | **7件** | 全国の OPC 政策・計算バウチャーの複数都市横断比較、OPC パーク・賃料無料デスク、大手30社の株式希薄化なし起業向けクラウド枠、6,900+ AIソフトツールボックス、22本の起業許認可・資格ガイド、AI起業実践ケース、初年度コスト・節約シミュレーター |

<details>
<summary>展開して表示：コア検証、価格比較、無料枠、利用ガイド（15件）</summary>

| ツール名 | 利用シーン | 主な入力パラメータ | 返却データの要点 |
| :--- | :--- | :--- | :--- |
| `search_providers` | 信頼できるAPIプロバイダーを探す | `keyword?`、`brand?`、`operating?`、`min_pass_rate?`、`sort?`、`limit?` | サイト一覧、稼働ステータス、対応モデル数、検証通過率、参考価格、ホームページリンク |
| `get_provider_detail` | 単一のAPIプロバイダー（リレー）プロフィールを調べる | `query`（必須）、`price_limit?` | 稼働ステータス、確認済み公式サイト、代表モデルの実質見積り（グループ/チャネル/キャッシュ価格/観測日）、直近30日間の検証、評判とリスク注記 |
| `check_provider_verification` | APIプロバイダー（リレー）の検証記録を調べる | `query`（必須） | 直近30日間および累計の検証通過率、ID不一致回数、最新の公開検証レポートリンク |
| `compare_model_prices` | モデルの実質価格を比較する | `model`（必須）、`limit?` | 公式参考価格と直近30日間の検証済みAPIプロバイダー（リレー）実質価格の比較（グループ、チャネル、キャッシュ読込/書込価格、公式比割引率、観測日） |
| `check_price_fairness` | 現在のチャネルが割高かチェックする | `provider`（必須）、`model`（必須） | 現在価格、直近30日間の検証済み最安値、公式参考価格を比較し、分かりやすい判定と代替リンクを返却 |
| `get_relay_market_prices` | リレー市場相場を調べる | `brand?`、`model?`、`limit?` | ブランドまたはモデル別に各チャネルの中央値（公式比割引率）、直近7日間の騰落率、販売サイト数を返却 |
| `compare_subscription_plans` | 月額・コーディングプランの価格比較 | `model?`、`keyword?`、`domestic_only?`、`max_price_cny?`、`monthly_yi?`、`cache_percent?`、`night_only?`、`include_team?`、`sort?`、`limit?` | 公式サイトと同一のデータおよび総合スコアを再利用し、モデルとキャッシュヒット率（0%/50%/95%/99%）別に月間利用可能トークン数と1億トークンあたりコストを算出 |
| `compare_official_subscription_prices` | グローバル公式サブスクの地域別比較 | `product?`、`plan?`、`region?`、`channel?`、`limit?` | 直近7日間に確認された各国・地域の公式サブスク価格（公式サイト / App Store / Google Play）と人民元換算ランキング |
| `compare_gift_card_prices` | グローバルギフト券の価格比較 | `brand?`、`region?`、`denomination?`、`limit?` | Apple / Google Play 公式チャージおよび公開チャネルの額面、実質支払額、人民元換算、支払い方法 |
| `list_daily_wool` | 毎日の公式無料枠を受け取る | `cycle?`、`api_only?`、`limit?` | 更新周期、推定価値、利用可能モデル、確認日と締切日、公式受取入口、チュートリアルリンク |
| `list_free_relays` | 無料リレーを探す | `keyword?`、`open_only?`、`limit?` | 新規登録受付状況、利用可能モデル、利用枠と制限事項の説明、サイト内詳細ページリンク |
| `get_daily_updates` | 最近の値下げとリスク回避を見る | `days?`（1–7）、`kind?`、`limit?` | 直近1–7日間の公開動向：APIプロバイダーの値下げ、検証でのID不一致検出、サービス停止警告 |
| `search_account_guides` | アカウント・利用ガイドを検索する | `keyword?`、`kind?`、`limit?` | ブランドマニュアルと汎用用語集の要約、BAN対策・コンプライアンス要点、検証日、`/guides/{slug}` リンク |
| `get_account_guide` | 単一の利用ガイドを読む | `slug`（必須） | 要点まとめ、プラン構成、ルート比較、よくあるトラブルシューティング、`.md` 関連ページリンク |
| `search_account_market` | 公開アカウント・チャージ相場を調べる | `kind?`、`brand?`、`keyword?`、`buy_method?`、`limit?` | 公開販売中の商品価格、利用期間、保証達成状況、または公開プロバイダープロフィールリンク |

</details>

<details>
<summary>展開して表示：AI起業、OPC 政策、クラウド計算力支援（7件）</summary>

| ツール名 | 利用シーン | 主な入力パラメータ | 返却データの要点 |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | 全国の OPC 政策と計算バウチャーを調べる | `city?`、`policy_type?`、`keyword?`、`verified_only?`、`compare_cities?`、`limit?` | 各地で実施中の OPC 支援政策と計算バウチャー/Tokenバウチャー、複数都市横断比較、公式原文・添付資料リンク |
| `search_opc_parks` | 全国の OPC パークと評判を調べる | `city?`、`keyword?`、`gov_only?`、`supports_desk_registration?`、`limit?` | 賃料無料デスク、デスク登記サポート、計算力環境、正確な所在地、実際の入居者レビュー |
| `search_startup_cloud_credits` | 大手企業の株式希薄化なしクラウド支援枠を調べる | `region?`、`category?`、`self_funded_only?`、`keyword?`、`limit?` | 国内外大手30社の公式 AI・クラウド計算力起業支援パッケージ（株式希薄化なし枠、自己資金直接申請の条件、公式申請入口） |
| `search_startup_toolbox` | リアルタイム AI起業ツールボックスを調べる | `scene?`、`open_source_only?`、`free_only?`、`keyword?`、`limit?` | 6,900+ 款の AIソフトデータベースに直結し、6大個人開発シーン別にリアルタイムのスター数、オープンソース代替、無料プランを絞り込み |
| `get_compliance_guide` | 起業許認可・資格手続きと注意点を確認する | `topic?`、`stage?`、`scenario?`、`category?` | 全ライフサイクル対応の実践ガイド22本：公定費用 vs 仲介料金、自力申請手順、必要書類リスト、コピー可能な自己点検テンプレート、差し戻し回避ポイント |
| `search_startup_cases` | AI起業の実践ケースを調べる | `topic?`、`keyword?`、`limit?` | 第一線の個人マネタイズ、コスト削減エンジニアリング実践、リスク管理・失敗回避の振り返りを集約し、`/news/{slug}` 原文リンクを付記 |
| `estimate_startup_plan` | AI起業初年度コストシミュレーター | `city?`、`business_model?`、`stage?`、`monthly_yi?`、`team_size?` | 通常ルートと節約ルートの初年度総現金支出、月間バーンレート、損益分岐件数、非保証型の政策・クラウド枠参考プールをリアルタイム比較 |

</details>

---
## インストール後、このようにそのまま質問できます

以下のプロンプトは、模真真 Skill / MCP を連携済みの AIアシスタントにそのままコピーして使用できます：

1. **APIプロバイダー（リレー）の検証と価格比較**
   > `Claude Opus 4.6` の公式参考価格を調べてください。また、過去30日間に模真真で検証を通過したAPIプロバイダーの中で、実質支払額がより安いところはどこか、元ページのリンク付きで教えてください。
2. **現在の利用ルートが割高でないかチェック**
   > あるAPIプロバイダー（リレー）で `Claude Sonnet 4.6` を利用しています。この事業者の過去30日間の検証記録を確認し、現在の私の利用料金が割高かどうかもあわせて診断してください。
3. **コーディング月額プランの選定**
   > 月額予算100元以内、中国国内からの直接購入に対応、月間使用量約5億トークン（キャッシュヒット率95%で換算）という条件で、コストパフォーマンスの良い AI コーディングプランをいくつか選んでください。
4. **本日の無料 API クォータと無料リレーを探す**
   > 本日受け取れる、API呼び出しに対応した公式の無料 AI クォータにはどのようなものがありますか？あわせて、現在も新規登録を受け付けている無料リレーをいくつか探してください。
5. **AI起業のコスト試算と大手クラウドの無料計算資源**
   > 杭州で1人で AI SaaS を開発しています。模真真を使って初年度コストを試算し、北京・杭州・武漢の OPC コンピューティングクーポン政策を横並びで比較してください。さらに、自己資金の個人チームが直接申請できる、株式希薄化なしの大手クラウド無料枠をリストアップしてください。

---

## プライバシー境界・検証基準・同期について

- **認証情報ゼロの境界**：本リポジトリおよび公開 MCP が、お客様の API Key、Token、またはアカウントのパスワードを要求することは一切ありません。お手元のAPIプロバイダー（リレー）のエンドポイントを実測したい場合は、Web版の [模真真モデル検証](https://mozhenzhen.com/ja/verify) に直接アクセスするか、独立したオープンソースCLIツール [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli) をご利用ください。
- **客観的な検証基準**：模真真の検証は、**複数回の独立サンプリング**と**公式基準サンプル**との照合に基づいています。返却結果は「検証サンプルなし」「判定不可」「アイデンティティ不一致」を厳密に区別します。「アイデンティティ不一致」が検出された場合も、公開可能な結論のみを事実に基づいて提示し、基盤モデルに対する根拠のない推測や、APIプロバイダーの遅延・安定性スコアの公開表示は行いません。香港・マカオ・台湾に関する価格比較情報は、いずれも中国の地域基準に基づいて表記しています。
- **自動同期メカニズム**：[`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) は毎日 `.github/workflows/sync-skill.yml` 経由で公式サイトのソース `https://mozhenzhen.com/SKILL.md` から自動同期され（変更がない場合はコミットしません）、リポジトリの標準パスに単一のスキルファイルのみを保持することで、`npx skills add mozhenzhen/mozhenzhen-skill` のクリーンで競合のないインストールを保証します。

---

## 模真真オープンソースエコシステム

| リポジトリ / 入口 | 位置づけ | 適用シーン |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | ブランドホームページ | 模真真の全機能、リアルタイムデータ規模、オープンソースパートナー連携窓口を素早く把握 |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | 毎日同期される公開価格比較データリポジトリ | Markdown版のコーディングプラン比較、無料枠、無料リレー、大手クラウド支援策、グローバル公式サブスク価格の閲覧・引用 |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | 依存関係ゼロのCLI検証ツール | ターミナルから1行のコマンドでモデル検証、隠し入力・キャッシュ課金チェック、2サイトの同一画面比較を実行 |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/ja/ai-assistant)** | GUI連携・オンライン試用 | インストール不要でリアルタイム MCP クエリをオンライン体験し、各クライアント向けの図解手順を確認 |

---

## コントリビューションとオープンソースライセンス

- ドキュメントの誤りや漏れ、クライアント連携手順の変更を発見した場合、または翻訳の追加をご希望の場合は、[コントリビューションガイド](../../CONTRIBUTING.md) をご覧いただくか、[フィードバック Issue](../../.github/ISSUE_TEMPLATE/feedback.md) をご提出ください。
- サイト公開データの訂正や情報提供については、[模真真フィードバック](https://mozhenzhen.com/ja/feedback) へ直接お進みください。
- 本リポジトリのコードおよびドキュメントは [MIT License](../../LICENSE) のもとで公開されています。
