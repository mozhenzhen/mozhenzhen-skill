<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Agent Skill officiel et 22 outils MCP en lecture seule sans clé" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Avant d'acheter une IA, consultez d'abord Mozhenzhen — Agent Skill officiel et 22 MCP publics en lecture seule sans clé</h3>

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
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Dépôt public de données de comparaison des prix</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill et MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">CLI de vérification en ligne de commande</a>
</p>

---

**[Mozhenzhen](https://mozhenzhen.com/fr)** est le dépôt d'intégration officiel de l'Agent Skill (`SKILL.md`) et du MCP public en lecture seule. Une fois installé, votre assistant de codage ou votre IA de chat peut interroger directement les données publiques de Mozhenzhen, sans inscription, sans connexion et sans jamais demander de clé API ; chaque conclusion inclut un lien vérifiable vers la page d'origine `mozhenzhen.com`.

> **Position neutre** : gratuit pour les utilisateurs · ne vend pas de services IA · classements non payants · sources vérifiables

---

## Comprendre en 3 secondes : ce que l'IA peut vérifier directement pour vous après installation

> **Données au · 2026-12-23** · [Tableaux mis à jour chaque jour](https://github.com/mozhenzhen/ai-pricing-and-free-quota/tree/main/data)

| Vérification de modèles et comparaison des Fournisseurs API | Forfaits et abonnements officiels mondiaux | Quotas gratuits quotidiens et relais gratuits | Startups IA et aides en puissance de calcul |
| :--- | :--- | :--- | :--- |
| Couvre **10,900+** Fournisseurs API et **1,300+** fiches de modèles publiques. Consultez les enregistrements de vérification des 30 derniers jours, comparez le prix officiel au prix réellement payé via un fournisseur API et au prix avec cache, et déterminez si le canal actuel est trop cher. | Comparez **143** forfaits mensuels et forfaits de codage en vente (selon le budget, l'usage mensuel et les taux de hit du cache de 0%/50%/95%/99%), et comparez les prix des abonnements officiels et des cartes cadeaux dans les différentes régions du monde. | Consultez **124** quotas IA gratuits officiels et **103** relais gratuits, avec cycle de rafraîchissement, modèles disponibles, dates de vérification et d'échéance, et point d'accès officiel pour en profiter. | Couvre **30** crédits cloud startup sans prise de participation des grands acteurs, **6,900+** logiciels IA dans la boîte à outils, **22** guides pour obtenir les qualifications de startup, les parcs de politiques OPC à l'échelle nationale et un calculateur de coût de la première année. |

---

## Prise en main en une étape

### Méthode 1 : installer l'Agent Skill officiel (recommandé pour les assistants de codage)

Compatible avec les clients prenant en charge la norme Agent Skills, tels que Claude Code, Cursor, Codex, OpenClaw, Windsurf, Antigravity, etc. :

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Méthode 2 : se connecter directement au MCP public en lecture seule sans clé (Streamable HTTP)

Avec MCP, votre assistant IA peut lancer automatiquement des requêtes publiques en temps réel dans la conversation, sans aucune clé d'authentification :

- **Point de terminaison public en lecture seule** : `https://mozhenzhen.com/api/mzz/mcp`
- **Guide graphique et essai en ligne sans installation** : <https://mozhenzhen.com/fr/ai-assistant>

---

## Configuration de connexion pour les principaux clients (à copier-coller)

### Claude Code

```bash
# 1. Installez l'Agent Skill (ou écrivez-le manuellement dans ~/.claude/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Ajoutez un serveur MCP en lecture seule sans clé
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Exécutez d'abord `npx skills add mozhenzhen/mozhenzhen-skill`, puis ajoutez ceci dans **Settings > Tools & MCP** de Cursor (ou dans le fichier `.cursor/mcp.json` du projet) :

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
# 1. Installez l'Agent Skill (vous pouvez aussi le télécharger avec curl vers ~/.codex/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Ajoutez un serveur MCP en lecture seule sans clé
codex mcp add mozhenzhen --url https://mozhenzhen.com/api/mzz/mcp
```

Si vous devez l'écrire manuellement dans `~/.codex/config.toml` :

```toml
[mcp_servers.mozhenzhen]
url = "https://mozhenzhen.com/api/mzz/mcp"
```

### OpenClaw

```bash
# Méthode A : installation via le CLI Skills standard
npx skills add mozhenzhen/mozhenzhen-skill

# Méthode B : écriture directe depuis la source officielle dans le répertoire local des skills
mkdir -p ~/.openclaw/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.openclaw/skills/mozhenzhen/SKILL.md
```

Si le plugin client MCP est activé dans OpenClaw, il suffit de pointer le point de terminaison Streamable HTTP distant vers `https://mozhenzhen.com/api/mzz/mcp` (aucun en-tête d'authentification à renseigner).

<details>
<summary>Autres clients (Cherry Studio / Streamable HTTP générique / IA de chat courante / repli sans MCP)</summary>

#### 1. Cherry Studio et clients MCP Streamable HTTP génériques

Dans les paramètres MCP du client, sélectionnez le type **Streamable HTTP**, saisissez l'adresse `https://mozhenzhen.com/api/mzz/mcp`, sans clé. Les clients prenant en charge l'import JSON peuvent l'utiliser directement :

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. IA de chat courante (ChatGPT / Kimi / Doubao / Claude, etc.)

Téléchargez [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (ou [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) de ce dépôt), importez-le dans la fenêtre de conversation, ou envoyez directement l'instruction ci-dessous à une IA connectée à Internet :

> Veuillez d'abord lire les instructions d'utilisation dans `https://mozhenzhen.com/SKILL.md`. Désormais, lorsque je vous interroge sur l'authenticité d'un fournisseur API, les tarifs des modèles, les forfaits mensuels, la comparaison des abonnements officiels, les quotas IA gratuits ou les crédits cloud pour startups des grands fournisseurs, aidez-moi à consulter les données publiques de Mozhenzhen selon ces instructions, et ajoutez un lien vers la page d'origine du site officiel après chaque conclusion.

#### 3. Téléchargement manuel du Skill et repli HTTP / Markdown sans MCP

```bash
# Téléchargement manuel vers Claude Code (pour Codex, remplacez .claude par .codex)
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# Sans MCP installé, testez directement via JSON-RPC HTTP (maximum 3 entrées par batch)
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

Si le client ne sait lire que des pages web, vous pouvez aussi accéder directement aux pages Markdown en texte brut associées et à l'index du site :

- Documents associés aux pages d'entité : `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Index du site : `https://mozhenzhen.com/llms.txt` et `https://mozhenzhen.com/llms-full.txt`

</details>

---

## Fonctionnement

```mermaid
flowchart LR
    A["Votre assistant IA<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["Description du skill SKILL.md<br/>Workflow de consultation et contraintes de formulation objective"]
    A --> C["Point de terminaison MCP sans clé<br/>POST /api/mzz/mcp"]
    B -.->|"Guide de combinaison des appels selon le scénario"| C
    C --> D["Réplique publique en lecture seule de Mozhenzhen<br/>22 outils (15 principaux + 7 startups)"]
    D --> E["Résultats structurés et liens vers les pages d'origine<br/>https://mozhenzhen.com/..."]
```

---
## Liste de 22 outils MCP en lecture seule sans clé

Actuellement, **22 outils en lecture seule** sont publics (versions de protocole `2025-06-18` / `2025-03-26` / `2024-11-05`, `GET https://mozhenzhen.com/api/mzz/mcp` permet de récupérer directement la liste JSON en temps réel) :

| Groupe | Nombre | Résumé du contenu couvert |
| :--- | :---: | :--- |
| **Outils principaux d'évaluation et de comparaison des prix** | **15 outils** | Filtrage/fiches/vérification des fournisseurs API, comparaison des prix réels payés pour les modèles, auto-évaluation du prix élevé ou non, indice du marché des fournisseurs API, comparaison des forfaits mensuels et de programmation, comparaison mondiale des abonnements officiels et des cartes cadeaux, quotas gratuits quotidiens, relais gratuits, baisses de prix récentes et alertes, guides de compte et d'utilisation |
| **Outils pour startups IA et ressources de calcul** | **7 outils** | Comparaison multi-villes des politiques OPC et coupons de calcul dans tout le pays, parcs OPC et postes de travail sans loyer, 30 crédits cloud de démarrage sans equity de grands groupes, boîte à outils de plus de 6 900 logiciels IA, 22 guides sur les qualifications pour créer une entreprise, cas pratiques de startups IA, calculateur de coût de première année et d'économies |

<details>
<summary>Déplier : évaluations principales, comparaison des prix, quotas gratuits et guides d'utilisation (15 outils)</summary>

| Nom de l'outil | Cas d'usage | Paramètres clés | Points de retour |
| :--- | :--- | :--- | :--- |
| `search_providers` | Trouver des fournisseurs API fiables | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Liste des sites, statut opérationnel, nombre de modèles couverts, taux de réussite de la vérification, référence de prix et lien vers la page d'accueil |
| `get_provider_detail` | Consulter la fiche d'un fournisseur API | `query` (obligatoire), `price_limit?` | Statut opérationnel, site officiel vérifié, tarifs réels de modèles représentatifs (groupe/canal/prix du cache/date d'observation), vérifications des 30 derniers jours, réputation et alertes de risque |
| `check_provider_verification` | Consulter l'historique de vérification d'un fournisseur API | `query` (obligatoire) | Taux de réussite de la vérification sur les 30 derniers jours et cumulé, nombre d'identités non concordantes et lien vers le dernier rapport de vérification public |
| `compare_model_prices` | Comparer les prix réels des modèles | `model` (obligatoire), `limit?` | Comparaison entre le prix de référence officiel et les prix réels des fournisseurs API vérifiés sur les 30 derniers jours (groupe, canal, prix de lecture/écriture du cache, remise équivalente, date d'observation) |
| `check_price_fairness` | Vérifier si le canal actuel est cher | `provider` (obligatoire), `model` (obligatoire) | Comparaison du prix actuel, du prix le plus bas vérifié sur les 30 derniers jours et du prix de référence officiel ; renvoie une conclusion intuitive et des liens alternatifs |
| `get_relay_market_prices` | Consulter le marché des fournisseurs API | `brand?`, `model?`, `limit?` | Renvoie, par marque ou par modèle, la médiane des remises par rapport au prix officiel pour chaque canal, l'évolution sur 7 jours et le nombre de sites actifs |
| `compare_subscription_plans` | Comparer les forfaits mensuels et de programmation | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Réutilise le même jeu de données et le score composite que le site officiel ; calcule les tokens mensuels disponibles et le coût par cent millions selon le modèle et le taux de succès du cache (0 %/50 %/95 %/99 %) |
| `compare_official_subscription_prices` | Comparer les abonnements officiels par région dans le monde | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Prix des abonnements officiels par pays et région vérifiés sur les 7 derniers jours (site officiel / App Store / Google Play) et classement en équivalent yuan |
| `compare_gift_card_prices` | Comparer les cartes cadeaux dans le monde | `brand?`, `region?`, `denomination?`, `limit?` | Recharge directe officielle Apple / Google Play et canaux publics : valeur nominale, prix réel payé, équivalent en yuan et moyens de paiement |
| `list_daily_wool` | Obtenir les quotas gratuits officiels quotidiens | `cycle?`, `api_only?`, `limit?` | Cycle de rafraîchissement, valeur estimée, modèles disponibles, dates de vérification et d'expiration, entrée officielle pour en bénéficier et lien vers le tutoriel |
| `list_free_relays` | Trouver des relais gratuits | `keyword?`, `open_only?`, `limit?` | Statut d'ouverture des inscriptions, modèles disponibles, quotas et limitations, lien vers la page de détail sur le site |
| `get_daily_updates` | Voir les baisses de prix récentes et les alertes | `days?` (1–7), `kind?`, `limit?` | Activité publique sur 1 à 7 jours : baisses de prix des fournisseurs API, non-concordances d'identité détectées et alertes d'arrêt de service |
| `search_account_guides` | Rechercher des guides de compte et d'utilisation | `keyword?`, `kind?`, `limit?` | Résumés des manuels de marque et des entrées génériques, points clés de conformité pour éviter les blocages, date de vérification et lien `/guides/{slug}` |
| `get_account_guide` | Lire un guide d'utilisation | `slug` (obligatoire) | Conclusion principale, niveaux de forfait, comparaison des parcours, dépannage courant et lien vers la page associée `.md` |
| `search_account_market` | Consulter les comptes publics et le marché de la recharge | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Prix des articles publics en vente, durée, conformité de la garantie ou lien vers la fiche publique du fournisseur |

</details>

<details>
<summary>Déplier : startups IA, politiques OPC et aides au calcul cloud (7 outils)</summary>

| Nom de l'outil | Cas d'usage | Paramètres clés | Points de retour |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Consulter les politiques OPC et les coupons de calcul dans tout le pays | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Politiques OPC en cours et coupons de calcul/tokens par région, comparaison entre plusieurs villes, texte officiel et liens vers les pièces jointes |
| `search_opc_parks` | Consulter les parcs OPC et leur réputation dans tout le pays | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Postes de travail sans loyer, accompagnement à l'enregistrement sur site, ressources de calcul associées, localisation précise et avis réels de résidents |
| `search_startup_cloud_credits` | Consulter les crédits cloud sans equity des grands groupes | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 programmes officiels d'aide à la création d'entreprise par de grands groupes nationaux et internationaux en IA et calcul cloud (crédits sans equity, conditions de candidature directe en autofinancement et entrées officielles de candidature) |
| `search_startup_toolbox` | Consulter la boîte à outils en temps réel pour startups IA | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Connexion directe à une bibliothèque de plus de 6 900 logiciels IA, avec filtrage par 6 grands scénarios de développement indépendant : étoiles en temps réel, alternatives open source et solutions gratuites |
| `get_compliance_guide` | Consulter les démarches de qualification pour créer une entreprise et éviter les pièges | `topic?`, `stage?`, `scenario?`, `category?` | 22 guides pratiques couvrant tout le cycle : frais officiels vs prix d'intermédiaires, étapes en autonomie, liste des documents, modèles d'auto-contrôle réutilisables et pièges liés aux rejets de dossier |
| `search_startup_cases` | Consulter des cas pratiques de startups IA | `topic?`, `keyword?`, `limit?` | Agrège des retours d'expérience de monétisation indépendante sur le terrain, des pratiques d'ingénierie pour réduire les coûts et des bilans de gestion des risques, avec le lien vers le texte original `/news/{slug}` |
| `estimate_startup_plan` | Calculateur de coût de première année pour une startup IA | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Compare en temps réel les dépenses totales en espèces de la première année entre un parcours classique et un parcours économe, le seuil de dépenses mensuelles, le nombre de commandes pour rentabiliser et un pool de référence de politiques non garanties/crédits cloud |

</details>

---
## Une fois installé, vous pouvez directement lui poser ces questions

Les questions suivantes peuvent être copiées directement dans un assistant IA déjà connecté au Skill / MCP Mozhenzhen :

1. **Vérification et comparaison de prix des fournisseurs API**
   > Aide-moi à vérifier le prix de référence officiel de `Claude Opus 4.6`. Parmi les fournisseurs API vérifiés par Mozhenzhen au cours des 30 derniers jours, lesquels proposent un prix réellement payé plus bas ? Joins le lien vers la page d'origine.
2. **Vérifier si le canal actuel est trop cher**
   > J'utilise `Claude Sonnet 4.6` chez un fournisseur API. Aide-moi à consulter les enregistrements de vérification de ce fournisseur sur les 30 derniers jours, et à évaluer si mon prix actuel est élevé.
3. **Choisir un forfait mensuel de programmation**
   > Mon budget mensuel est inférieur à 100 yuans, j'ai besoin d'un achat direct depuis la Chine et une consommation d'environ 500 millions de tokens par mois (avec un taux de succès du cache de 95 %). Aide-moi à sélectionner quelques forfaits de programmation IA avantageux.
4. **Trouver les quotas API gratuits du jour et les relais gratuits**
   > Quels quotas IA gratuits officiels permettant des appels API peut-on obtenir aujourd'hui ? Aide-moi aussi à trouver quelques relais gratuits encore ouverts aux inscriptions.
5. **Calculs pour une startup IA et puissance de calcul gratuite des grands acteurs**
   > Je lance un SaaS IA seul à Hangzhou. Aide-moi à calculer avec Mozhenzhen le coût de la première année, à comparer les politiques de coupons de puissance de calcul OPC de Pékin/Hangzhou/Wuhan, puis à lister les crédits cloud sans participation au capital des grands acteurs auxquels une équipe autofinancée peut postuler directement.

---

## Limites de confidentialité, méthodologie de vérification et synchronisation

- **Aucune credential requise** : ce dépôt et le MCP public ne demandent jamais votre clé API, votre token ou vos identifiants de compte. Si vous souhaitez tester en conditions réelles l'interface d'un fournisseur API que vous utilisez, rendez-vous directement sur la page web [Vérification de modèles Mozhenzhen](https://mozhenzhen.com/fr/verify) ou utilisez l'outil en ligne de commande open source indépendant [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Méthodologie de vérification objective** : la vérification Mozhenzhen repose sur un **échantillonnage indépendant multi-tours** comparé à des **échantillons de référence officiels**. Les résultats renvoyés distinguent strictement « aucun échantillon de vérification disponible », « impossible à déterminer » et « identité non concordante » ; en cas d'« identité non concordante », seul le constat public est présenté tel quel, sans supposition infondée sur le modèle sous-jacent, et les scores de latence ou de stabilité des fournisseurs API ne sont pas publiés. Les informations de comparaison de prix concernant Hong Kong, Macao et Taïwan sont toutes indiquées selon la région chinoise.
- **Mécanisme de synchronisation automatique** : [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) se synchronise chaque jour automatiquement depuis la source officielle `https://mozhenzhen.com/SKILL.md` via `.github/workflows/sync-skill.yml` (aucun commit en l'absence de changement). Le dépôt ne conserve qu'un seul fichier de skill dans le chemin standard, afin que l'installation de `npx skills add mozhenzhen/mozhenzhen-skill` reste propre et sans conflit.

---

## Écosystème open source Mozhenzhen

| Dépôt / Entrée | Positionnement | Cas d'usage |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Page d'accueil de la marque | Découvrir rapidement l'ensemble des capacités du site Mozhenzhen, l'échelle des données en temps réel et les points d'entrée de partenariat open source |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Dépôt de données publiques de comparaison de prix synchronisé quotidiennement | Consulter ou citer les comparaisons de forfaits de programmation, quotas gratuits, relais gratuits, soutiens cloud des grands acteurs et prix des abonnements officiels mondiaux au format Markdown |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Outil de vérification de modèles en ligne de commande sans dépendance | Lancer en une commande la vérification de modèles, le contrôle de saisie masquée et de facturation du cache, ainsi que la comparaison côte à côte de deux sites |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/fr/ai-assistant)** | Intégration graphique et test en ligne | Tester en ligne sans installation les requêtes MCP en temps réel et consulter les étapes illustrées selon les différents clients |

---

## Contribution et licence open source

- Vous avez repéré des erreurs ou omissions dans la documentation, un changement d'intégration client, ou vous souhaitez ajouter des traductions : consultez le [guide de contribution](../../CONTRIBUTING.md) ou soumettez une [issue de retour](../../.github/ISSUE_TEMPLATE/feedback.md).
- Pour corriger ou compléter les données publiques du site : rendez-vous directement sur [Retours sur Mozhenzhen](https://mozhenzhen.com/fr/feedback).
- Le code et la documentation de ce dépôt sont open source sous [MIT License](../../LICENSE).
