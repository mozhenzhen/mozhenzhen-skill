<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Agent Skill oficial e 22 ferramentas MCP somente leitura sem chave" src="../../assets/hero-intl-light.png" width="100%" />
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
  <a href="https://github.com/mozhenzhen">Perfil no GitHub</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Repositório público de dados de comparação de preços</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill e MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">CLI de verificação de modelos</a>
</p>

---

**[Mozhenzhen](https://mozhenzhen.com/pt)** é o repositório oficial de Agent Skill (`SKILL.md`) e de integração com MCP público somente leitura. Depois de instalar, seu assistente de programação ou IA de chat pode consultar diretamente os dados públicos do Mozhenzhen, sem cadastro, sem login e sem nunca solicitar API Key; cada conclusão inclui um link verificável para a página original `mozhenzhen.com`.

> **Posição neutra**: gratuito para usuários · não vende serviços de IA · não recebe pagamento por rankings · fontes verificáveis

---

## Entenda em 3 segundos: o que a IA pode consultar diretamente para você após a instalação

> **Dados de · 2026-12-23** · [Tabelas atualizadas diariamente](https://github.com/mozhenzhen/ai-pricing-and-free-quota/tree/main/data)

| Verificação e comparação de provedores de API | Planos e assinaturas oficiais globais | Cotas gratuitas diárias e relays gratuitos | Startups de IA e incentivos de computação |
| :--- | :--- | :--- | :--- |
| Cobre **10,900+** provedores de API e **1,300+** perfis públicos de modelos. Verifica registros de verificação dos últimos 30 dias, preço oficial vs. preço efetivamente pago no provedor de API e preço com cache, para avaliar se o canal atual está caro. | Compara **143** planos mensais e planos de programação à venda (calculados por orçamento, uso mensal e taxas de acerto de cache de 0%/50%/95%/99%), com comparação entre assinaturas oficiais e preços de gift cards em diferentes regiões do mundo. | Consulta **124** cotas oficiais gratuitas de IA e **103** relays gratuitos, com ciclo de atualização, modelos disponíveis, datas de verificação e expiração e link oficial para resgate. | Abrange **30** cotas de nuvem para startups sem equity de grandes empresas, **6,900+** apps de IA na caixa de ferramentas, **22** guias para obtenção de qualificações de startup, polos de políticas OPC em todo o país e uma calculadora de custos do primeiro ano. |

---

## Comece em um único passo

### Opção 1: instalar o Agent Skill oficial (recomendado para assistentes de programação)

Compatível com clientes que suportam o padrão Agent Skills, como Claude Code, Cursor, Codex, OpenClaw, Windsurf e Antigravity:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Opção 2: conectar diretamente ao MCP público somente leitura sem chave (Streamable HTTP)

Com o MCP configurado, seu Assistente de IA pode iniciar automaticamente consultas públicas em tempo real durante a conversa, sem nenhuma chave de autenticação:

- **Endpoint público somente leitura**: `https://mozhenzhen.com/api/mzz/mcp`
- **Guia visual e teste online sem instalação**: <https://mozhenzhen.com/pt/ai-assistant>

---

## Configuração de conexão para clientes populares (copie e use)

### Claude Code

```bash
# 1. Instale o Agent Skill (ou grave manualmente em ~/.claude/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Adicione o servidor MCP somente leitura sem chave
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Primeiro execute `npx skills add mozhenzhen/mozhenzhen-skill` e depois adicione em **Settings > Tools & MCP** do Cursor (ou no arquivo `.cursor/mcp.json` do projeto):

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
# 1. Instale o Agent Skill (ou use curl para baixar em ~/.codex/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Adicione o servidor MCP somente leitura sem chave
codex mcp add mozhenzhen --url https://mozhenzhen.com/api/mzz/mcp
```

Se precisar gravar manualmente em `~/.codex/config.toml`:

```toml
[mcp_servers.mozhenzhen]
url = "https://mozhenzhen.com/api/mzz/mcp"
```

### OpenClaw

```bash
# Opção A: instalar via Skills CLI padrão
npx skills add mozhenzhen/mozhenzhen-skill

# Opção B: gravar direto da fonte oficial no diretório local de skills
mkdir -p ~/.openclaw/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.openclaw/skills/mozhenzhen/SKILL.md
```

Se o plugin de cliente MCP estiver habilitado no OpenClaw, basta apontar o endpoint remoto Streamable HTTP para `https://mozhenzhen.com/api/mzz/mcp` (não é necessário preencher cabeçalhos de autenticação).

<details>
<summary>Outros clientes (Cherry Studio / Streamable HTTP genérico / IA de chat do dia a dia / fallback sem MCP)</summary>

#### 1. Cherry Studio e clientes MCP Streamable HTTP genéricos

Nas configurações de MCP do cliente, selecione o tipo **Streamable HTTP**, informe o endereço `https://mozhenzhen.com/api/mzz/mcp` e não é necessário preencher chave. Clientes que suportam importação JSON podem usar diretamente:

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. IA de chat do dia a dia (ChatGPT / Kimi / Doubao / Claude etc.)

Baixe [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (ou o [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) deste repositório) e envie para a janela de conversa, ou envie diretamente o texto de orientação abaixo para uma IA com acesso à internet:

> Leia primeiro as instruções de uso em `https://mozhenzhen.com/SKILL.md`. Quando eu perguntar sobre a autenticidade de um Provedor de API, preços de modelos, planos mensais, comparação de preços de assinaturas oficiais, cotas gratuitas de IA ou incentivos de nuvem para startups de grandes empresas, consulte os dados públicos do Mozhenzhen conforme estas instruções e inclua o link da página original do site oficial após cada conclusão.

#### 3. Download manual do Skill e fallback HTTP / Markdown sem MCP

```bash
# Baixe manualmente para o Claude Code (no Codex, substitua .claude por .codex)
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# Sem MCP instalado, teste diretamente via JSON-RPC HTTP (limite de 3 itens por batch)
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

Se o cliente só conseguir ler páginas web, você também pode acessar diretamente as páginas Markdown em texto puro associadas e o índice de todo o site:

- Documentos associados às páginas de entidades: `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Índice do site: `https://mozhenzhen.com/llms.txt` e `https://mozhenzhen.com/llms-full.txt`

</details>

---

## Como funciona

```mermaid
flowchart LR
    A["Seu assistente de IA<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["Instruções da skill SKILL.md<br/>Fluxo de consulta e restrições de critérios objetivos"]
    A --> C["Endpoint MCP sem chave<br/>POST /api/mzz/mcp"]
    B -.->|"Guia para combinar chamadas por cenário"| C
    C --> D["Réplica pública somente leitura do Mozhenzhen<br/>22 ferramentas (15 principais + 7 para startups)"]
    D --> E["Resultados estruturados e link da página original<br/>https://mozhenzhen.com/..."]
```

---
## Lista de 22 ferramentas MCP somente leitura sem chave

Atualmente estão disponíveis publicamente **22 ferramentas somente leitura** (versão do protocolo `2025-06-18` / `2025-03-26` / `2024-11-05`; `GET https://mozhenzhen.com/api/mzz/mcp` permite obter diretamente a lista JSON em tempo real):

| Grupo | Quantidade | Resumo do conteúdo coberto |
| :--- | :---: | :--- |
| **Ferramentas principais de avaliação e comparação de preços** | **15 itens** | Filtro/perfil/verificação de Provedores de API, comparação de preços efetivamente pagos por modelo, autoteste de custo-benefício, índice de mercado de Provedores de API, comparação de planos mensais e planos de programação, comparação global de Assinaturas oficiais e Gift cards, Gratuidades Diárias de IA, Relays gratuitos, alertas de reduções de preço recentes e de armadilhas, contas e Guias de IA |
| **Ferramentas de Startups de IA e recursos de capacidade computacional** | **7 itens** | Comparação entre cidades de políticas OPC e vouchers de capacidade computacional em âmbito nacional, parques OPC e estações de trabalho sem aluguel, 30 créditos de nuvem para startups de grandes empresas sem participação acionária, caixa de ferramentas com 6.900+ Apps de IA, 22 guias de qualificação para startups, casos práticos de Startups de IA, calculadora de custos e economia do primeiro ano |

<details>
<summary>Expandir para ver: avaliação principal, comparação de preços, cotas gratuitas e Guias de IA (15 itens)</summary>

| Nome da ferramenta | Cenário de uso | Parâmetros principais | Principais retornos |
| :--- | :--- | :--- | :--- |
| `search_providers` | Encontrar Provedores de API confiáveis | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Lista de sites, status operacional, número de modelos cobertos, taxa de aprovação na Verificação de modelos, referência de preço e link da página inicial |
| `get_provider_detail` | Consultar o perfil de um Provedor de API | `query` (obrigatório), `price_limit?` | Status operacional, site oficial verificado, cotações de preço efetivamente pago de modelos representativos (grupo/canal/preço de cache/data de observação), Verificação de modelos dos últimos 30 dias, reputação e avisos de risco |
| `check_provider_verification` | Consultar o histórico de Verificação de modelos de um Provedor de API | `query` (obrigatório) | Taxa de aprovação na verificação dos últimos 30 dias e acumulada, número de casos de incompatibilidade de identidade e link do relatório de verificação público mais recente |
| `compare_model_prices` | Comparar preços efetivamente pagos por modelo | `model` (obrigatório), `limit?` | Comparação entre o preço de referência oficial e os preços efetivamente pagos de Provedores de API verificados nos últimos 30 dias (grupo, canal, preços de leitura/gravação de cache, desconto em relação ao oficial, data de observação) |
| `check_price_fairness` | Testar se o canal atual está caro | `provider` (obrigatório), `model` (obrigatório) | Compara o preço atual, o menor preço de Provedores de API verificados nos últimos 30 dias e o preço de referência oficial; retorna uma conclusão direta e links alternativos |
| `get_relay_market_prices` | Consultar o mercado de Provedores de API | `brand?`, `model?`, `limit?` | Retorna, por marca ou modelo, a mediana de cada canal em relação ao preço oficial, a variação dos últimos 7 dias e o número de sites com oferta ativa |
| `compare_subscription_plans` | Comparação de planos mensais e planos de programação | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Reutiliza o mesmo conjunto de dados e a pontuação abrangente do site oficial; calcula os Tokens mensais disponíveis e o custo por 100 milhões conforme o modelo e a taxa de acerto de cache (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Comparação global de Assinaturas oficiais por região | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Preços oficiais de Assinaturas por país e região verificados nos últimos 7 dias (site oficial / App Store / Google Play) e ranking convertido em RMB |
| `compare_gift_card_prices` | Comparação global de Gift cards | `brand?`, `region?`, `denomination?`, `limit?` | Recarga direta oficial da Apple / Google Play e valor nominal, preço efetivamente pago, conversão em RMB e formas de pagamento em canais públicos |
| `list_daily_wool` | Resgatar cotas gratuitas oficiais diárias | `cycle?`, `api_only?`, `limit?` | Ciclo de atualização, valor estimado, modelos disponíveis, data de verificação e prazo final, entrada oficial de resgate e link do tutorial |
| `list_free_relays` | Encontrar Relays gratuitos | `keyword?`, `open_only?`, `limit?` | Status de registro aberto, modelos disponíveis, descrição de cotas e limites e link da página de detalhes no site |
| `get_daily_updates` | Ver reduções de preço recentes e alertas de armadilhas | `days?` (1–7), `kind?`, `limit?` | Movimentações públicas dos últimos 1–7 dias: reduções de preço de Provedores de API, casos detectados de incompatibilidade de identidade e alertas de interrupção de serviço |
| `search_account_guides` | Pesquisar contas e Guias de IA | `keyword?`, `kind?`, `limit?` | Resumos de manuais de marcas e verbetes gerais, pontos de conformidade para evitar bloqueios, data de verificação e link `/guides/{slug}` |
| `get_account_guide` | Ler um Guia de IA individual | `slug` (obrigatório) | Conclusão principal, níveis de plano, comparação de rotas, solução de problemas comuns e link da página complementar `.md` |
| `search_account_market` | Consultar contas públicas e mercado de recargas | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Preços de produtos à venda publicamente, duração, conformidade da garantia ou link do perfil público do provedor de serviço |

</details>

<details>
<summary>Expandir para ver: Startups de IA, políticas OPC e incentivos de capacidade computacional em nuvem (7 itens)</summary>

| Nome da ferramenta | Cenário de uso | Parâmetros principais | Principais retornos |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Consultar políticas OPC e vouchers de capacidade computacional em âmbito nacional | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Políticas OPC vigentes em cada localidade e vouchers de capacidade computacional/Token, comparação entre várias cidades, texto oficial e links de anexos |
| `search_opc_parks` | Consultar parques OPC e reputação em âmbito nacional | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Estações de trabalho sem aluguel, suporte a registro de estação de trabalho, infraestrutura de capacidade computacional, localização precisa e avaliações reais de empresas instaladas |
| `search_startup_cloud_credits` | Consultar créditos de nuvem sem participação acionária de grandes empresas | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 pacotes oficiais de incentivo a Startups de IA e capacidade computacional em nuvem de grandes empresas nacionais e internacionais (créditos sem participação acionária, critérios para candidatura direta com recursos próprios e entrada oficial de candidatura) |
| `search_startup_toolbox` | Consultar a caixa de ferramentas em tempo real para Startups de IA | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Conexão direta com uma biblioteca de 6.900+ Apps de IA; filtra por 6 grandes cenários de desenvolvimento independente, com estrelas em tempo real, alternativas open source e soluções gratuitas |
| `get_compliance_guide` | Consultar processos de qualificação para startups e evitar armadilhas | `topic?`, `stage?`, `scenario?`, `category?` | 22 guias práticos para todo o ciclo: taxas oficiais vs. preço de intermediários, etapas de autoatendimento, lista de materiais, modelos de autoverificação reutilizáveis e como evitar armadilhas de rejeição |
| `search_startup_cases` | Consultar casos práticos de Startups de IA | `topic?`, `keyword?`, `limit?` | Reúne relatos práticos de monetização independente na linha de frente, redução de custos de engenharia e prevenção de riscos e armadilhas, com link para o texto original em `/news/{slug}` |
| `estimate_startup_plan` | Calculadora de custos do primeiro ano para Startups de IA | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Compara em tempo real o gasto total de caixa no primeiro ano entre o caminho convencional e o caminho econômico, a queima de caixa mensal, o volume de pedidos para retorno do investimento e o conjunto de referência de políticas não garantidas/créditos de nuvem |

</details>

---
## Depois de instalar, você pode perguntar diretamente assim

As perguntas abaixo podem ser copiadas diretamente para um Assistente de IA já conectado ao Skill / MCP do Mozhenzhen:

1. **Verificação e comparação de preços de Provedores de API**
   > Me ajude a consultar qual é o preço de referência oficial do `Claude Opus 4.6`? Nos últimos 30 dias, entre os Provedores de API verificados pelo Mozhenzhen, quais têm preço efetivamente pago menor, com o link da página original.
2. **Verificar se o canal atual está caro**
   > Estou usando `Claude Sonnet 4.6` em um Provedor de API; me ajude a conferir o histórico de verificação desta empresa nos últimos 30 dias e, de passagem, avalie se o preço que pago atualmente está caro.
3. **Escolher um plano mensal de programação**
   > Meu orçamento mensal é de até 100 yuans, preciso de suporte à compra direta no país e uso cerca de 500 milhões de tokens por mês (considerando 95% de taxa de acerto de cache). Me ajude a escolher alguns planos de programação com IA que valham a pena.
4. **Encontrar cotas gratuitas de API de hoje e Relays gratuitos**
   > Quais cotas oficiais gratuitas de IA com suporte a chamadas de API estão disponíveis hoje? De passagem, me ajude a encontrar alguns Relays gratuitos que ainda estão com cadastro aberto.
5. **Contas para Startups de IA e capacidade computacional gratuita de grandes empresas**
   > Estou sozinho em Hangzhou fazendo um SaaS de IA; me ajude a calcular com o Mozhenzhen um custo do primeiro ano, comparar lado a lado as políticas de vouchers de capacidade computacional OPC de Pequim/Hangzhou/Wuhan e listar as cotas de nuvem sem participação acionária de grandes empresas às quais uma equipe autofinanciada individual pode se candidatar diretamente.

---

## Limites de privacidade, critérios de verificação e sincronização

- **Limite de zero credenciais**: este repositório e o MCP público nunca solicitam sua API Key, Token ou senha de conta. Se você precisar testar na prática a interface de algum Provedor de API que tenha em mãos, acesse diretamente a página web [Verificação de modelos do Mozhenzhen](https://mozhenzhen.com/pt/verify) ou use a ferramenta de linha de comando open source independente [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Critérios objetivos de verificação**: a verificação do Mozhenzhen baseia-se em **amostragem independente em múltiplas rodadas** comparada com **amostras de referência oficiais**. Os resultados retornados distinguem rigorosamente entre "ainda sem amostras de verificação", "inconclusivo" e "identidade incompatível"; ao detectar "identidade incompatível", apenas apresenta a conclusão pública conforme os fatos, sem fazer suposições infundadas sobre o modelo subjacente, e também não exibe publicamente pontuações de latência ou estabilidade dos Provedores de API. As informações de comparação de preços envolvendo Hong Kong, Macau e Taiwan são todas indicadas conforme a região da China.
- **Mecanismo de sincronização automática**: [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) sincroniza diariamente via `.github/workflows/sync-skill.yml` automaticamente a partir da fonte oficial `https://mozhenzhen.com/SKILL.md` (sem commit quando não há alterações); o repositório mantém apenas uma única cópia do arquivo de skill no caminho padrão, garantindo que a instalação do `npx skills add mozhenzhen/mozhenzhen-skill` seja limpa e sem conflitos.

---

## Ecossistema open source do Mozhenzhen

| Repositório / Entrada | Posicionamento | Cenário de uso |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Página principal da marca | Conhecer rapidamente todos os recursos do site Mozhenzhen, a escala de dados em tempo real e o ponto de entrada para parcerias com o open source |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Repositório de dados públicos de comparação de preços com sincronização diária | Consultar ou citar comparações de planos de programação, cotas gratuitas, Relays gratuitos, incentivos de nuvem de grandes empresas e preços oficiais de assinaturas globais em versão Markdown |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Ferramenta de verificação de modelos por linha de comando sem dependências | Iniciar a verificação de modelos com um único comando no terminal, inspeção de entrada oculta e cobrança de cache, e comparação lado a lado de dois sites na mesma tela |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/pt/ai-assistant)** | Integração gráfica e teste online | Experimentar online consultas MCP em tempo real sem instalação e ver os passos ilustrados para diferentes clientes |

---

## Contribuição e licença open source

- Se encontrar erros ou omissões na documentação, mudanças na integração de clientes ou desejar complementar traduções: consulte o [Guia de contribuição](../../CONTRIBUTING.md) ou envie uma [Issue de feedback](../../.github/ISSUE_TEMPLATE/feedback.md).
- Para correções ou complementos de dados públicos do site: acesse diretamente o [Feedback de problemas do Mozhenzhen](https://mozhenzhen.com/pt/feedback).
- O código e a documentação deste repositório são open source com base na [MIT License](../../LICENSE).
