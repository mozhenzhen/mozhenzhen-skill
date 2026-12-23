<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Agent Skill oficial e 22 MCPs somente leitura sem chave" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Antes de comprar IA, consulte o Mozhenzhen — Agent Skill oficial e 22 MCPs públicos somente leitura sem chave</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="README.zh-hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>Português</strong> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.id.md">Bahasa Indonesia</a>
</p>
<!-- mzz:lang-switcher:end -->

<p align="center">
  <a href="https://mozhenzhen.com/pt/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/pt/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="../../LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com/pt">Site oficial mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">Página inicial no GitHub</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Repositório de dados públicos de comparação</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill e MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">CLI de verificação</a>
</p>

---

Repositório oficial mantido pelo **[Mozhenzhen](https://mozhenzhen.com/pt)** para a Agent Skill (`SKILL.md`) e acesso público ao MCP somente leitura. Após a instalação, seu assistente de programação ou chat de IA pode consultar diretamente os dados públicos do Mozhenzhen, sem cadastro, sem login e sem nunca solicitar sua API Key; cada conclusão inclui um link verificável `mozhenzhen.com` para a página original.

> **Posição neutra**: Gratuito para usuários · Não vendemos serviços de IA · Rankings não são pagos · Fontes verificáveis

---

## Entenda em 3 segundos: o que a IA pode consultar diretamente para você após a instalação

| Verificação e comparação de Provedores de API | Planos e Assinaturas oficiais globais | Cotas gratuitas diárias e Relays gratuitos | Startups de IA e apoio de computação |
| :--- | :--- | :--- | :--- |
| Cobre **10,900+** Provedores de API e **1,300+** perfis públicos de modelos. Verifique registros de verificação dos últimos 30 dias, preços oficiais vs. preços reais pagos em provedores e preços de cache para avaliar se o canal atual está caro. | Compare **141** planos mensais e de programação à venda (calculados por orçamento, uso mensal e taxas de acerto de cache de 0%/50%/95%/99%), além de comparar preços de Assinaturas oficiais e Gift cards por região em todo o mundo. | Obtenha em tempo real **124** cotas gratuitas oficiais de IA e **102** Relays gratuitos, com ciclo de renovação, modelos disponíveis, datas de verificação e vencimento, além dos links oficiais de resgate. | Abrange **30** programas de créditos em nuvem sem participação societária para startups, caixa de ferramentas com **6,900+** Apps de IA, **22** guias de formalização para startups, parques de políticas OPC na China e calculadora de custos do primeiro ano. |

---

## Comece em um passo

### Opção 1: Instalar a Agent Skill oficial (recomendado para assistentes de programação)

Compatível com Claude Code, Cursor, Codex, OpenClaw, Windsurf, Antigravity e outros clientes que suportam o padrão Agent Skills:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Opção 2: Conexão direta ao MCP somente leitura sem chave (Streamable HTTP)

Com o MCP, seu Assistente de IA pode realizar consultas públicas em tempo real automaticamente durante a conversa, sem nenhuma chave de autenticação:

- **Endpoint público somente leitura**: `https://mozhenzhen.com/api/mzz/mcp`
- **Guia gráfico e teste online sem instalação**: <https://mozhenzhen.com/pt/ai-assistant>

---

## Configuração para os principais clientes (copie e use)

### Claude Code

```bash
# 1. 安装 Agent Skill（或手动写入 ~/.claude/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Primeiro execute `npx skills add mozhenzhen/mozhenzhen-skill` e, em seguida, adicione em **Settings > Tools & MCP** no Cursor (ou no arquivo `.cursor/mcp.json` do projeto):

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

Para editar manualmente o arquivo `~/.codex/config.toml`:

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

Se o plugin de cliente MCP estiver ativado no OpenClaw, basta apontar o endpoint remoto Streamable HTTP para `https://mozhenzhen.com/api/mzz/mcp` (sem necessidade de preencher cabeçalhos de autenticação).

<details>
<summary>Outros clientes (Cherry Studio / Streamable HTTP genérico / Chat de IA diário / Fallback sem MCP)</summary>

#### 1. Cherry Studio e clientes MCP Streamable HTTP genéricos

Nas configurações de MCP do cliente, selecione o tipo **Streamable HTTP** e insira o endereço `https://mozhenzhen.com/api/mzz/mcp`, sem precisar informar chave. Clientes com suporte a importação de JSON podem usar diretamente:

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. Chat de IA diário (ChatGPT / Kimi / Doubao / Claude, etc.)

Baixe [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (ou [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) deste repositório) e envie na janela de conversa, ou envie diretamente o prompt abaixo para uma IA com acesso à internet:

> Leia primeiro as instruções em `https://mozhenzhen.com/SKILL.md`. Sempre que eu perguntar sobre a autenticidade de um Provedor de API de IA, cotações de modelos, planos mensais, comparação de preços de Assinaturas oficiais, cotas gratuitas de IA ou incentivos em nuvem para startups de grandes empresas, siga essas instruções para consultar os dados públicos do Mozhenzhen e inclua o link da página original do site oficial após cada conclusão.

#### 3. Download manual da Skill e fallback HTTP / Markdown sem MCP

```bash
# 手动下载到 Claude Code（Codex 将 .claude 替换为 .codex）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# 未装 MCP 时可直接通过 JSON-RPC HTTP 试跑（单次 batch 上限 3 条）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

Se o cliente suportar apenas a leitura de páginas web, também é possível acessar diretamente as páginas complementares em Markdown puro e o índice do site:

- Documentos complementares de entidades: `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Índice do site: `https://mozhenzhen.com/llms.txt` e `https://mozhenzhen.com/llms-full.txt`

</details>

---

## Como funciona

```mermaid
flowchart LR
    A["Seu assistente de IA<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["Instruções da skill SKILL.md<br/>Fluxo de consulta e restrições de critérios objetivos"]
    A --> C["Endpoint MCP sem chave<br/>POST /api/mzz/mcp"]
    B -. 引导按场景组合调用 .-> C
    C --> D["Réplica pública somente leitura do Mozhenzhen<br/>22 ferramentas (15 principais + 7 para startups de IA)"]
    D --> E["Resultados estruturados e links para a página original<br/>https://mozhenzhen.com/..."]
```

---
## Lista de 22 ferramentas MCP somente leitura sem chave

Atualmente, estão disponíveis publicamente **22 ferramentas somente leitura** (versões de protocolo `2025-06-18` / `2025-03-26` / `2024-11-05`; `GET https://mozhenzhen.com/api/mzz/mcp` permite obter diretamente a lista JSON em tempo real):

| Grupo | Quantidade | Resumo do conteúdo coberto |
| :--- | :---: | :--- |
| **Ferramentas principais de avaliação e comparação de preços** | **15 itens** | Filtragem/perfil/verificação de Provedores de API, comparação de preços efetivos de modelos, autoteste de custo-benefício, índice de mercado de Provedores de API, comparação de planos mensais e de programação, comparação global de Assinaturas oficiais e Gift cards, cotas gratuitas diárias, Relays gratuitos, reduções de preço recentes e riscos a evitar, contas e Guias de IA |
| **Ferramentas de Startups de IA e recursos de computação** | **7 itens** | Comparação entre cidades de políticas nacionais de OPC e vouchers de computação, parques OPC e estações de trabalho sem aluguel, 30 créditos de nuvem para startups de grandes empresas sem participação acionária, caixa de ferramentas com 6.900+ Apps de IA, 22 guias de qualificação para startups, casos práticos de Startups de IA, calculadora de custos do primeiro ano e de economia |

<details>
<summary>Expandir para ver: avaliação principal, comparação de preços, cotas gratuitas e Guias de IA (15 itens)</summary>

| Nome da ferramenta | Cenário de uso | Parâmetros principais | Pontos retornados |
| :--- | :--- | :--- | :--- |
| `search_providers` | Encontrar Provedores de API confiáveis | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Lista de sites, status operacional, número de modelos cobertos, taxa de aprovação na Verificação de modelos, referência de preços e link da página inicial |
| `get_provider_detail` | Consultar o perfil de um Provedor de API | `query` (obrigatório), `price_limit?` | Status operacional, site oficial verificado, preços efetivos de modelos representativos (grupo/canal/preço de cache/data de observação), Verificação de modelos dos últimos 30 dias, reputação e alertas de risco |
| `check_provider_verification` | Consultar o histórico de Verificação de modelos de um Provedor de API | `query` (obrigatório) | Taxa de aprovação na Verificação de modelos nos últimos 30 dias e acumulada, número de casos de identidade divergente e link do relatório de verificação pública mais recente |
| `compare_model_prices` | Comparar preços efetivos de modelos | `model` (obrigatório), `limit?` | Preço de referência oficial comparado ao preço efetivo de Provedores de API verificados nos últimos 30 dias (grupo, canal, preço de leitura/gravação de cache, equivalência percentual do preço oficial, data de observação) |
| `check_price_fairness` | Testar se o canal atual está caro | `provider` (obrigatório), `model` (obrigatório) | Compara o preço atual, o menor preço entre Provedores de API verificados nos últimos 30 dias e o preço de referência oficial, retornando uma conclusão direta e links alternativos |
| `get_relay_market_prices` | Consultar o mercado de Provedores de API | `brand?`, `model?`, `limit?` | Por marca ou modelo, retorna a mediana dos canais como percentual do preço oficial, variação nos últimos 7 dias e número de sites que oferecem o serviço |
| `compare_subscription_plans` | Comparação de planos mensais e de programação | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Reutiliza o mesmo conjunto de dados e a pontuação composta do site oficial; calcula tokens mensais disponíveis e custo por 100 milhões com base no modelo e na taxa de acerto de cache (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Comparação global de Assinaturas oficiais por região | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Preços de Assinaturas oficiais verificados nos últimos 7 dias por país e região (site oficial / App Store / Google Play) e ranking convertido em RMB |
| `compare_gift_card_prices` | Comparação global de Gift cards | `brand?`, `region?`, `denomination?`, `limit?` | Recarga direta oficial e canais públicos da Apple / Google Play: valor nominal, preço efetivo, conversão para RMB e formas de pagamento |
| `list_daily_wool` | Resgatar cotas oficiais gratuitas diárias | `cycle?`, `api_only?`, `limit?` | Ciclo de atualização, valor estimado, modelos disponíveis, data de verificação e prazo final, entrada oficial de resgate e link do tutorial |
| `list_free_relays` | Encontrar Relays gratuitos | `keyword?`, `open_only?`, `limit?` | Status de registro aberto, modelos disponíveis, descrição de cotas e limites e link da página de detalhes no site |
| `get_daily_updates` | Ver reduções de preço recentes e alertas de risco | `days?` (1–7), `kind?`, `limit?` | Movimentações públicas dos últimos 1–7 dias: reduções de preço de Provedores de API, casos de identidade divergente detectados e alertas de descontinuação |
| `search_account_guides` | Pesquisar contas e Guias de IA | `keyword?`, `kind?`, `limit?` | Resumos de manuais de marcas e verbetes gerais, pontos de conformidade para evitar bloqueios, data de verificação e link `/guides/{slug}` |
| `get_account_guide` | Ler um Guia de IA específico | `slug` (obrigatório) | Conclusão principal, níveis de plano, comparação de rotas, solução de problemas comuns e link da página complementar `.md` |
| `search_account_market` | Consultar o mercado de contas públicas e recargas | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Preços de produtos anunciados publicamente, duração, conformidade da garantia ou link do perfil público do provedor |

</details>

<details>
<summary>Expandir para ver: Startups de IA, políticas de OPC e incentivos de computação em nuvem (7 itens)</summary>

| Nome da ferramenta | Cenário de uso | Parâmetros principais | Pontos retornados |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Consultar políticas nacionais de OPC e vouchers de computação | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Políticas vigentes de incentivo a OPC em diferentes localidades e vouchers de computação/tokens, comparação entre cidades, textos oficiais e links de anexos |
| `search_opc_parks` | Consultar parques OPC e reputação nacional | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Estações de trabalho sem aluguel, suporte para registro no endereço da estação de trabalho, infraestrutura de computação, localização precisa e avaliações reais de residentes |
| `search_startup_cloud_credits` | Consultar créditos de nuvem de grandes empresas sem participação acionária | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 pacotes oficiais de incentivo a Startups de IA e computação em nuvem de grandes empresas nacionais e internacionais (créditos sem participação acionária, critérios para candidatura direta com recursos próprios e entrada oficial de candidatura) |
| `search_startup_toolbox` | Consultar a caixa de ferramentas em tempo real para Startups de IA | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Conexão direta com uma biblioteca de 6.900+ Apps de IA; filtra por 6 principais cenários de desenvolvimento independente, com estrelas em tempo real, alternativas de código aberto e soluções gratuitas |
| `get_compliance_guide` | Consultar processo de qualificação para startups e evitar armadilhas | `topic?`, `stage?`, `scenario?`, `category?` | 22 guias práticos de todo o ciclo: taxas oficiais vs preços de intermediários, etapas de autoatendimento, lista de materiais, modelos de autoverificação reutilizáveis e como evitar rejeições |
| `search_startup_cases` | Consultar casos práticos de Startups de IA | `topic?`, `keyword?`, `limit?` | Reúne relatos práticos de monetização independente, engenharia de redução de custos e análises de risco e armadilhas, com link do texto original `/news/{slug}` |
| `estimate_startup_plan` | Calculadora de custos do primeiro ano para Startups de IA | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Compara em tempo real o gasto total em dinheiro no primeiro ano, o burn mensal, o número de pedidos para retorno e o pool de referência de políticas não garantidas/créditos de nuvem entre o caminho convencional e o caminho econômico |

</details>

---
## Depois de instalar, você pode perguntar diretamente assim

As perguntas abaixo podem ser copiadas diretamente para um Assistente de IA já conectado ao Skill / MCP do Mozhenzhen:

1. **Verificação e comparação de preços de Provedores de API**
   > Me ajude a consultar qual é o preço de referência oficial do `Claude Opus 4.6`? Nos últimos 30 dias, entre os Provedores de API verificados pelo Mozhenzhen, quais têm preço efetivo pago menor? Inclua o link da página original.
2. **Verificar se o canal atual está caro**
   > Estou usando o `Claude Sonnet 4.6` em um Provedor de API. Me ajude a conferir o histórico de verificação desta empresa nos últimos 30 dias e, de passagem, avaliar se o preço que estou pagando está caro.
3. **Escolher um plano mensal de programação**
   > Meu orçamento mensal é de até 100 yuans, preciso de suporte a compra direta no país e meu uso mensal é de cerca de 500 milhões de Tokens (calculado com 95% de taxa de acerto de cache). Me ajude a escolher alguns planos de programação com IA que valham a pena.
4. **Encontrar cotas gratuitas de API do dia e Relays gratuitos**
   > Quais cotas oficiais gratuitas de IA com suporte a chamadas de API estão disponíveis para resgate hoje? De passagem, me ajude a encontrar alguns Relays gratuitos que ainda estão com cadastro aberto.
5. **Contas para Startups de IA e poder de computação gratuito de grandes empresas**
   > Estou sozinho em Hangzhou fazendo um SaaS de IA. Me ajude a calcular com o Mozhenzhen um custo do primeiro ano, comparar as políticas de cupom de poder de computação OPC de Pequim/Hangzhou/Wuhan e listar as cotas de nuvem sem participação acionária de grandes empresas às quais uma equipe autofinanciada individual pode se candidatar diretamente.

---

## Limites de privacidade, critérios de verificação e notas de sincronização

- **Limite de zero credenciais**: este repositório e o MCP público nunca solicitam sua API Key, Token ou senha de conta. Se você precisar testar de fato a interface de algum Provedor de API que possui, acesse diretamente a página web [Verificação de modelos do Mozhenzhen](https://mozhenzhen.com/pt/verify) ou use a ferramenta de linha de comando open source independente [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Critérios objetivos de verificação**: a verificação do Mozhenzhen é baseada em **amostragem independente em múltiplas rodadas** comparada com **amostras de referência oficiais**. Os resultados retornados distinguem estritamente entre "sem amostras de verificação no momento", "inconclusivo" e "identidade incompatível"; quando é detectado "identidade incompatível", apenas a conclusão pública é apresentada fielmente, sem suposições infundadas sobre o modelo subjacente, e também não são divulgadas publicamente pontuações de latência ou estabilidade dos Provedores de API. Informações de comparação de preços envolvendo Hong Kong, Macau e Taiwan são todas marcadas conforme o critério de região da China.
- **Mecanismo de sincronização automática**: [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) sincroniza diariamente de forma automática a partir da fonte oficial `https://mozhenzhen.com/SKILL.md` via `.github/workflows/sync-skill.yml` (sem commit quando não há alterações). O repositório mantém apenas um único arquivo de skill no caminho padrão, garantindo que a instalação do `npx skills add mozhenzhen/mozhenzhen-skill` seja limpa e sem conflitos.

---

## Ecossistema open source do Mozhenzhen

| Repositório / Entrada | Posicionamento | Cenário de uso |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Página principal da marca | Conhecer rapidamente as capacidades de todo o site do Mozhenzhen, a escala de dados em tempo real e o ponto de entrada para parcerias open source |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Repositório de dados públicos de comparação de preços com sincronização diária | Consultar ou citar a comparação de preços de planos de programação em versão Markdown, cotas gratuitas, Relays gratuitos, incentivos de nuvem de grandes empresas e preços oficiais de assinaturas globais |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Ferramenta de linha de comando para verificação sem dependências | Iniciar verificação de modelos com um comando no terminal, diagnóstico de entrada oculta e cobrança de cache, e comparação lado a lado entre dois sites |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/pt/ai-assistant)** | Integração gráfica e teste online | Experimentar online consultas em tempo real via MCP sem instalação e ver os passos ilustrados para diferentes clientes |

---

## Contribuição e licença open source

- Encontrou erros ou omissões na documentação, mudanças na integração de clientes ou deseja adicionar traduções: consulte o [Guia de contribuição](../../CONTRIBUTING.md) ou envie uma [Issue de feedback](../../.github/ISSUE_TEMPLATE/feedback.md).
- Para corrigir ou complementar informações nos dados públicos do site: acesse diretamente o [Feedback de problemas do Mozhenzhen](https://mozhenzhen.com/pt/feedback).
- O código e a documentação deste repositório são open source sob a [MIT License](../../LICENSE).
