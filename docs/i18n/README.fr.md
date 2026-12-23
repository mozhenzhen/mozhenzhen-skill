<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Agent Skill officiel et 22 outils MCP sans clé en lecture seule" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Avant d'acheter une IA, consultez d'abord Mozhenzhen — Agent Skill officiel et 22 outils MCP publics en lecture seule sans clé</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="README.zh-hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.id.md">Bahasa Indonesia</a>
</p>
<!-- mzz:lang-switcher:end -->

<p align="center">
  <a href="https://mozhenzhen.com/fr/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/fr/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="../../LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com/fr">Site officiel mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">Page GitHub</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Dépôt de données publiques de comparaison de prix</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill et MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">CLI de vérification en ligne de commande</a>
</p>

---

Dépôt officiel maintenu par **[Mozhenzhen](https://mozhenzhen.com/fr)** pour l'Agent Skill (`SKILL.md`) et l'accès MCP public en lecture seule. Une fois installé, votre assistant de programmation ou votre IA conversationnelle peut interroger directement les données publiques de Mozhenzhen — sans inscription, sans connexion et sans jamais demander de clé API, chaque conclusion étant accompagnée d'un lien vérifiable vers la page d'origine `mozhenzhen.com`.

> **Position neutre** : gratuit pour les utilisateurs · ne vend aucun service IA · classements non payants · sources vérifiables

---

## En 3 secondes : ce que votre IA peut vérifier directement pour vous

| Vérification et comparaison des fournisseurs API | Forfaits et abonnements officiels mondiaux | Quotas gratuits quotidiens et relais gratuits | Startups IA et soutien en calcul |
| :--- | :--- | :--- | :--- |
| Couvre **10 900+** fournisseurs API et **1 300+** fiches de modèles publiques. Consultez l'historique de vérification des 30 derniers jours, comparez les tarifs officiels aux tarifs réels et aux tarifs de cache des fournisseurs API, et évaluez si votre canal actuel est trop cher. | Comparez **141** forfaits mensuels et forfaits de programmation disponibles (calculés selon votre budget, votre consommation mensuelle et des taux de succès du cache de 0 %/50 %/95 %/99 %), et comparez les tarifs des abonnements officiels et des cartes cadeaux selon les régions du monde. | Récupérez en temps réel **124** quotas IA gratuits officiels et **102** relais gratuits, avec la fréquence de renouvellement, les modèles disponibles, les dates de vérification et d'expiration ainsi que les liens d'accès officiels. | Inclut **30** programmes de crédits cloud sans dilution pour startups des grands fournisseurs, une boîte à outils de **6 900+** logiciels IA, **22** guides sur les démarches et qualifications de création d'entreprise, les parcs de politiques OPC nationaux et un calculateur de coûts pour la première année. |

---

## Prise en main rapide

### Option 1 : Installer l'Agent Skill officiel (recommandé pour les assistants de programmation)

Compatible avec Claude Code, Cursor, Codex, OpenClaw, Windsurf, Antigravity et tout autre client prenant en charge le standard Agent Skills :

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Option 2 : Connexion directe au MCP public en lecture seule sans clé (Streamable HTTP)

Avec MCP, votre assistant IA peut lancer automatiquement des requêtes publiques en temps réel au fil de la conversation, sans aucune clé d'authentification :

- **Point de terminaison public en lecture seule** : `https://mozhenzhen.com/api/mzz/mcp`
- **Guide graphique et essai en ligne sans installation** : <https://mozhenzhen.com/fr/ai-assistant>

---

## Configuration des principaux clients (prête à copier)

### Claude Code

```bash
# 1. 安装 Agent Skill（或手动写入 ~/.claude/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Exécutez d'abord `npx skills add mozhenzhen/mozhenzhen-skill`, puis ajoutez dans Cursor sous **Settings > Tools & MCP** (ou dans le fichier `.cursor/mcp.json` du projet) :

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

Pour l'ajouter manuellement dans `~/.codex/config.toml` :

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

Si le plugin client MCP est activé dans OpenClaw, pointez simplement le point de terminaison Streamable HTTP distant vers `https://mozhenzhen.com/api/mzz/mcp` (aucun en-tête d'authentification requis).

<details>
<summary>Autres clients (Cherry Studio / Streamable HTTP générique / IA conversationnelles / solution de repli sans MCP)</summary>

#### 1. Cherry Studio et clients MCP Streamable HTTP génériques

Dans les paramètres MCP du client, sélectionnez le type **Streamable HTTP** et saisissez l'adresse `https://mozhenzhen.com/api/mzz/mcp` sans aucune clé. Les clients prenant en charge l'importation JSON peuvent utiliser directement :

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. IA conversationnelles du quotidien (ChatGPT / Kimi / Doubao / Claude, etc.)

Téléchargez [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (ou [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) depuis ce dépôt) et importez-le dans la fenêtre de conversation, ou envoyez directement l'invite suivante à une IA disposant d'un accès Web :

> Veuillez d'abord lire les instructions dans `https://mozhenzhen.com/SKILL.md`. Dorénavant, lorsque je vous interroge sur la fiabilité de fournisseurs API, les tarifs de modèles, les forfaits mensuels, la comparaison d'abonnements officiels, les quotas IA gratuits ou les programmes de soutien cloud pour startups, utilisez ces instructions pour consulter les données publiques de Mozhenzhen et joignez le lien vers la page officielle d'origine après chaque conclusion.

#### 3. Téléchargement manuel du Skill et solution de repli HTTP / Markdown sans MCP

```bash
# 手动下载到 Claude Code（Codex 将 .claude 替换为 .codex）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# 未装 MCP 时可直接通过 JSON-RPC HTTP 试跑（单次 batch 上限 3 条）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

Si votre client ne prend en charge que la lecture de pages Web, vous pouvez également accéder directement aux pages compagnes en Markdown brut et aux index complets du site :

- Documents compagnons des pages d'entités : `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Index du site : `https://mozhenzhen.com/llms.txt` et `https://mozhenzhen.com/llms-full.txt`

</details>

---

## Fonctionnement

```mermaid
flowchart LR
    A["Votre assistant IA<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["Spécifications SKILL.md<br/>Workflow de requête et contraintes d'objectivité"]
    A --> C["Endpoint MCP sans clé<br/>POST /api/mzz/mcp"]
    B -. 引导按场景组合调用 .-> C
    C --> D["Réplica public en lecture seule Mozhenzhen<br/>22 outils (15 principaux + 7 startups)"]
    D --> E["Résultats structurés et liens sources<br/>https://mozhenzhen.com/..."]
```

---
## Liste des 22 outils MCP en lecture seule sans clé

Actuellement, **22 outils en lecture seule** sont accessibles publiquement (versions de protocole `2025-06-18` / `2025-03-26` / `2024-11-05` ; `GET https://mozhenzhen.com/api/mzz/mcp` permet de récupérer directement la liste JSON en temps réel) :

| Groupe | Nombre | Résumé de la couverture |
| :--- | :---: | :--- |
| **Outils principaux d'évaluation et de comparaison** | **15 outils** | Filtrage / profil / vérification de fournisseurs API, comparaison des prix réels des modèles, auto-évaluation tarifaire, indice du marché des relais, comparaison des forfaits mensuels et de programmation, comparaison mondiale des abonnements officiels et cartes cadeaux, quotas gratuits quotidiens, relais gratuits, alertes de baisses de prix récentes et risques, comptes et guides d'utilisation |
| **Outils Startups IA et ressources de calcul** | **7 outils** | Comparaison multi-villes des politiques OPC nationales et bons de calcul, parcs OPC et postes de travail sans loyer, 30 crédits cloud sans prise de participation de grands groupes, boîte à outils de plus de 6 900 logiciels IA, 22 guides sur les licences de startup, cas pratiques de startups IA, calculateur de coûts et d'économies de la première année |

<details>
<summary>Déplier pour voir : Évaluation principale, comparaison, quotas gratuits et guides d'utilisation (15 outils)</summary>

| Nom de l'outil | Cas d'usage | Paramètres clés | Éléments retournés |
| :--- | :--- | :--- | :--- |
| `search_providers` | Trouver un fournisseur API fiable | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Liste des plateformes, statut opérationnel, nombre de modèles couverts, taux de réussite de vérification, référence tarifaire et lien vers la page d'accueil |
| `get_provider_detail` | Consulter le profil d'un fournisseur API | `query` (obligatoire), `price_limit?` | Statut opérationnel, site officiel vérifié, tarifs réels de modèles représentatifs (groupe / canal / prix cache / date d'observation), vérification sur les 30 derniers jours, réputation et alertes de risque |
| `check_provider_verification` | Consulter l'historique de vérification d'un fournisseur API | `query` (obligatoire) | Taux de réussite de vérification sur les 30 derniers jours et cumulé, nombre de non-conformités d'identité et lien vers le dernier rapport public de vérification |
| `compare_model_prices` | Comparer les prix réels des modèles | `model` (obligatoire), `limit?` | Prix de référence officiel comparé aux prix réels des fournisseurs API vérifiés sur les 30 derniers jours (groupe, canal, prix lecture/écriture du cache, ratio par rapport au tarif officiel, date d'observation) |
| `check_price_fairness` | Évaluer si le canal actuel est cher | `provider` (obligatoire), `model` (obligatoire) | Compare le prix actuel, le prix le plus bas vérifié sur les 30 derniers jours et le prix de référence officiel ; retourne une conclusion claire et des liens alternatifs |
| `get_relay_market_prices` | Consulter les tendances du marché des relais | `brand?`, `model?`, `limit?` | Retourne par marque ou modèle le ratio médian de chaque canal par rapport au tarif officiel, la variation sur 7 jours et le nombre de plateformes actives |
| `compare_subscription_plans` | Comparer les forfaits mensuels et de programmation | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Réutilise les mêmes données et le score global du site officiel ; calcule les tokens mensuels disponibles et le coût pour 100 millions de tokens selon le modèle et le taux de succès du cache (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Comparer les abonnements officiels mondiaux par région | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Tarifs d'abonnements officiels vérifiés au cours des 7 derniers jours par pays et région (site officiel / App Store / Google Play) et classement converti en CNY |
| `compare_gift_card_prices` | Comparer les cartes cadeaux mondiales | `brand?`, `region?`, `denomination?`, `limit?` | Valeur faciale, prix réel payé, équivalent en CNY et modes de paiement pour les recharges directes officielles Apple / Google Play et les canaux publics |
| `list_daily_wool` | Récupérer les quotas gratuits officiels quotidiens | `cycle?`, `api_only?`, `limit?` | Cycle de renouvellement, valeur estimée, modèles disponibles, dates de vérification et d'expiration, portail officiel de réclamation et lien vers le tutoriel |
| `list_free_relays` | Trouver des relais gratuits | `keyword?`, `open_only?`, `limit?` | Statut d'ouverture des inscriptions, modèles disponibles, détails des quotas et limites, et lien vers la page de détails sur le site |
| `get_daily_updates` | Consulter les baisses de prix récentes et alertes de risque | `days?` (1–7), `kind?`, `limit?` | Actualités publiques des 1–7 derniers jours : baisses de prix de fournisseurs API, non-conformités d'identité détectées et alertes d'arrêt de service |
| `search_account_guides` | Rechercher des guides de comptes et d'utilisation | `keyword?`, `kind?`, `limit?` | Résumés des manuels de marque et entrées générales, points clés de conformité anti-bannissement, date de vérification et lien `/guides/{slug}` |
| `get_account_guide` | Lire un guide d'utilisation spécifique | `slug` (obligatoire) | Conclusions principales, niveaux de forfaits, comparaison des approches, dépannage courant et lien vers la page associée `.md` |
| `search_account_market` | Consulter les prix publics des comptes et recharges | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Prix des produits publics en vente, durée, conformité de la garantie ou lien vers le profil public du fournisseur |

</details>

<details>
<summary>Déplier pour voir : Startups IA, politiques OPC et subventions de calcul cloud (7 outils)</summary>

| Nom de l'outil | Cas d'usage | Paramètres clés | Éléments retournés |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Consulter les politiques OPC nationales et bons de calcul | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Politiques de soutien OPC en vigueur et bons de calcul / bons de tokens par localité, comparaison multi-villes, textes officiels et liens vers les pièces jointes |
| `search_opc_parks` | Consulter les parcs OPC nationaux et avis | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Postes de travail sans loyer, aide à l'immatriculation de poste, ressources de calcul associées, localisation précise et avis vérifiés des résidents |
| `search_startup_cloud_credits` | Consulter les crédits cloud sans prise de participation de grands groupes | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 programmes officiels de soutien IA et cloud de grands groupes nationaux et internationaux pour startups (crédits sans prise de participation, conditions de candidature directe en autofinancement et portail officiel de demande) |
| `search_startup_toolbox` | Consulter la boîte à outils Startups IA en temps réel | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Accès direct au répertoire de plus de 6 900 logiciels IA, filtrage par 6 scénarios de développement indépendant : étoiles en temps réel, alternatives open source et solutions gratuites |
| `get_compliance_guide` | Consulter les démarches de licences startup et pièges à éviter | `topic?`, `stage?`, `scenario?`, `category?` | 22 guides pratiques couvrant tout le cycle : frais officiels vs tarifs d'intermédiaires, étapes en autonomie, liste des pièces, modèles d'auto-vérification copiables et prévention des rejets |
| `search_startup_cases` | Consulter les cas pratiques de startups IA | `topic?`, `keyword?`, `limit?` | Agrège des retours d'expérience de monétisation indépendante, d'ingénierie de réduction des coûts et de gestion des risques, avec le lien vers l'article original `/news/{slug}` |
| `estimate_startup_plan` | Calculateur des coûts de la première année pour startups IA | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Compare en temps réel la trajectoire standard et la trajectoire optimisée : dépenses totales en trésorerie sur la première année, taux de consommation mensuel, volume de commandes pour atteindre le seuil de rentabilité et vivier indicatif de politiques et crédits cloud non garantis |

</details>

---
## Une fois installé, vous pouvez lui poser directement ces questions

Les requêtes suivantes peuvent être copiées et collées directement dans votre assistant IA connecté au Skill / MCP Mozhenzhen :

1. **Vérification et comparaison de prix des fournisseurs API**
   > Peux-tu vérifier quel est le prix de référence officiel pour `Claude Opus 4.6` ? Parmi les fournisseurs API vérifiés sur Mozhenzhen au cours des 30 derniers jours, lesquels proposent un prix réel inférieur ? Merci d'inclure les liens vers les pages sources.
2. **Vérifier si vous payez trop cher votre canal actuel**
   > J'utilise `Claude Sonnet 4.6` via un fournisseur API. Peux-tu consulter ses résultats de vérification des 30 derniers jours et évaluer si mon tarif actuel est trop élevé ?
3. **Choisir un forfait mensuel de programmation**
   > Mon budget mensuel est inférieur à 100 RMB, j'ai besoin d'un achat direct en Chine continentale et ma consommation mensuelle est d'environ 500 millions de tokens (avec un taux de succès du cache de 95 %). Peux-tu me recommander quelques forfaits de programmation IA avantageux ?
4. **Trouver les quotas API gratuits du jour et les relais gratuits**
   > Quels quotas IA gratuits officiels prenant en charge les appels API peut-on réclamer aujourd'hui ? Peux-tu également me trouver quelques relais gratuits encore ouverts aux inscriptions ?
5. **Calculer les coûts d'une startup IA et trouver du calcul cloud gratuit des géants tech**
   > Je développe un SaaS IA en solo à Hangzhou. Peux-tu utiliser Mozhenzhen pour estimer mes coûts de première année, comparer les politiques de bons de calcul OPC entre Pékin, Hangzhou et Wuhan, et lister les crédits cloud sans prise de participation proposés par les grands acteurs auxquels une équipe autofinancée d'une personne peut postuler directement ?

---

## Confidentialité, méthodologie de vérification et synchronisation

- **Limite zéro identifiant** : Ce dépôt et le serveur MCP public ne vous demanderont jamais votre clé API, votre token ou vos identifiants de compte. Si vous devez tester directement le point de terminaison d'un fournisseur API que vous utilisez, rendez-vous sur la page web [Vérification de modèles Mozhenzhen](https://mozhenzhen.com/fr/verify) ou utilisez l'outil en ligne de commande open source indépendant [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Méthodologie de vérification objective** : La vérification Mozhenzhen repose sur un **échantillonnage indépendant en plusieurs tours** comparé à des **références officielles**. Les résultats distinguent strictement « Aucun échantillon de vérification », « Non concluant » et « Non-correspondance d'identité ». Lorsqu'une « Non-correspondance d'identité » est détectée, seule la conclusion publique est présentée telle quelle, sans spéculation infondée sur le modèle sous-jacent et sans publication de scores de latence ou de stabilité des fournisseurs API. Les informations de comparaison de prix concernant Hong Kong, Macao et Taïwan sont toutes indiquées selon la classification de région chinoise.
- **Mécanisme de synchronisation automatique** : [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) se synchronise automatiquement chaque jour via `.github/workflows/sync-skill.yml` depuis la source officielle `https://mozhenzhen.com/SKILL.md` (aucun commit en l'absence de modification). Le dépôt ne conserve qu'un seul fichier de skill au chemin standard afin de garantir une installation propre et sans conflit pour `npx skills add mozhenzhen/mozhenzhen-skill`.

---

## Écosystème open source Mozhenzhen

| Dépôt / Point d'accès | Positionnement | Cas d'usage |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Page d'accueil de la marque | Découvrir rapidement l'ensemble des capacités de Mozhenzhen, l'ampleur des données en temps réel et les opportunités de partenariat open source |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Dépôt de données publiques de comparaison synchronisé quotidiennement | Consulter ou citer au format Markdown les comparatifs de forfaits de programmation, quotas gratuits, relais gratuits, programmes de soutien cloud des géants tech et tarifs d'abonnements officiels mondiaux |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Outil CLI de vérification de modèles sans dépendance | Lancer en une commande dans le terminal une vérification de modèle, un audit des entrées cachées et de la facturation du cache, ainsi qu'une comparaison côte à côte de deux fournisseurs |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/fr/ai-assistant)** | Intégration graphique et essai en ligne | Tester des requêtes MCP en temps réel sans installation et consulter les guides illustrés par client |

---

## Contribution et licence open source

- Erreurs ou omissions dans la documentation, changements d'intégration client ou souhait de contribuer à la traduction : consultez le [Guide de contribution](../../CONTRIBUTING.md) ou ouvrez une [Issue](../../.github/ISSUE_TEMPLATE/feedback.md).
- Correction de données publiques du site ou ajout de pistes : rendez-vous directement sur [Signaler un problème sur Mozhenzhen](https://mozhenzhen.com/fr/feedback).
- Le code et la documentation de ce dépôt sont publiés sous licence open source [MIT License](../../LICENSE).
