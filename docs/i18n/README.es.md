<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Agent Skill oficial y 22 herramientas MCP de solo lectura sin clave" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Antes de comprar IA, consulta Mozhenzhen — Agent Skill oficial y 22 herramientas MCP públicas de solo lectura sin clave</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="README.zh-hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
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
  <a href="https://mozhenzhen.com/es/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/es/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="../../LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com/es">Sitio oficial mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">Página de GitHub</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Repositorio público de datos de comparación</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill y MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">CLI de verificación</a>
</p>

---

Repositorio oficial mantenido por **[Mozhenzhen](https://mozhenzhen.com/es)** para el Agent Skill (`SKILL.md`) y la integración MCP pública de solo lectura. Una vez instalado, tu asistente de programación o IA conversacional puede consultar directamente los datos públicos de Mozhenzhen, sin registro, sin inicio de sesión y sin solicitar jamás una API Key; cada resultado incluye un enlace verificable a la página original `mozhenzhen.com`.

> **Postura neutral**: Gratuito para los usuarios · No vende servicios de IA propios · Sin pagos por posicionamiento · Fuentes verificables

---

## En 3 segundos: qué puede consultar la IA por ti tras instalarlo

| Verificación y comparación de Proveedores API | Planes y suscripciones oficiales globales | Cuotas gratuitas diarias y relays gratuitos | Startups IA y créditos de cómputo |
| :--- | :--- | :--- | :--- |
| Cubre **10,900+** Proveedores API y **1,300+** perfiles públicos de modelos. Revisa los registros de verificación de los últimos 30 días, compara el precio oficial frente al precio real del Proveedor API y el precio en caché, y determina si estás pagando de más por tu canal actual. | Compara **141** planes mensuales y de programación disponibles (calculados según presupuesto, consumo mensual y tasas de acierto en caché del 0%/50%/95%/99%), y contrasta los precios de suscripciones oficiales y gift cards en cada región del mundo. | Obtén en tiempo real **124** cuotas gratuitas oficiales de IA y **102** relays gratuitos, con ciclo de renovación, modelos disponibles, fechas de verificación y vencimiento, y enlaces oficiales de acceso. | Incluye **30** programas de créditos en la nube sin dilución de capital para startups de grandes tecnológicas, un directorio de **6,900+** herramientas de Software IA, **22** guías de trámites y licencias para startups, parques de políticas OPC y calculadora de costos del primer año. |

---

## Primeros pasos

### Opción 1: Instalar el Agent Skill oficial (recomendado para asistentes de programación)

Compatible con Claude Code, Cursor, Codex, OpenClaw, Windsurf, Antigravity y otros clientes que admitan el estándar Agent Skills:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Opción 2: Conexión directa a MCP de solo lectura sin clave (Streamable HTTP)

Al conectar el MCP, tu asistente de IA puede realizar consultas públicas en tiempo real automáticamente durante la conversación, sin necesidad de claves de autenticación:

- **Endpoint público de solo lectura**: `https://mozhenzhen.com/api/mzz/mcp`
- **Guía visual y prueba en línea sin instalación**: <https://mozhenzhen.com/es/ai-assistant>

---

## Configuración para clientes principales (copiar y usar)

### Claude Code

```bash
# 1. 安装 Agent Skill（或手动写入 ~/.claude/skills/mozhenzhen/SKILL.md）
npx skills add mozhenzhen/mozhenzhen-skill

# 2. 添加免密钥只读 MCP 服务器
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Ejecuta primero `npx skills add mozhenzhen/mozhenzhen-skill` y luego añade lo siguiente en **Settings > Tools & MCP** de Cursor (o en el archivo `.cursor/mcp.json` del proyecto):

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

Si prefieres escribirlo manualmente en `~/.codex/config.toml`:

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

Si tienes habilitado el complemento de cliente MCP en OpenClaw, apunta directamente el endpoint remoto Streamable HTTP a `https://mozhenzhen.com/api/mzz/mcp` (no es necesario configurar cabeceras de autenticación).

<details>
<summary>Otros clientes (Cherry Studio / Streamable HTTP genérico / IA conversacional / alternativa sin MCP)</summary>

#### 1. Cherry Studio y clientes MCP genéricos con Streamable HTTP

En la configuración MCP del cliente, selecciona el tipo **Streamable HTTP** e introduce la dirección `https://mozhenzhen.com/api/mzz/mcp`, sin ingresar ninguna clave. Los clientes que admitan importación JSON pueden usar directamente:

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. IA conversacional de uso diario (ChatGPT / Kimi / Doubao / Claude, etc.)

Descarga [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (o [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) de este repositorio) y súbelo a la ventana de chat, o envía directamente el siguiente prompt guía a una IA con acceso a internet:

> Lee primero las instrucciones de uso en `https://mozhenzhen.com/SKILL.md`. A partir de ahora, cuando te pregunte sobre la autenticidad de Proveedores API de IA, precios de modelos, planes mensuales, comparación de suscripciones oficiales, cuotas gratuitas de IA o programas de créditos en la nube para startups, consulta los datos públicos de Mozhenzhen según estas instrucciones e incluye el enlace a la página oficial original después de cada conclusión.

#### 3. Descarga manual del Skill y alternativa HTTP / Markdown sin MCP

```bash
# 手动下载到 Claude Code（Codex 将 .claude 替换为 .codex）
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# 未装 MCP 时可直接通过 JSON-RPC HTTP 试跑（单次 batch 上限 3 条）
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

Si el cliente solo admite la lectura de páginas web, también puedes acceder directamente a las páginas complementarias en Markdown de texto plano y al índice del sitio:

- Documentos complementarios de entidades: `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Índices del sitio: `https://mozhenzhen.com/llms.txt` y `https://mozhenzhen.com/llms-full.txt`

</details>

---

## Cómo funciona

```mermaid
flowchart LR
    A["Tu Asistente de IA<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["Guía de skill SKILL.md<br/>Flujo de consulta y criterios objetivos"]
    A --> C["Endpoint MCP sin clave<br/>POST /api/mzz/mcp"]
    B -. 引导按场景组合调用 .-> C
    C --> D["Réplica pública de solo lectura de Mozhenzhen<br/>22 herramientas (15 principales + 7 de startups)"]
    D --> E["Resultados estructurados y enlaces de origen<br/>https://mozhenzhen.com/..."]
```

---
## Lista de 22 herramientas MCP de solo lectura sin clave

Actualmente están disponibles de forma pública **22 herramientas de solo lectura** (versiones de protocolo `2025-06-18` / `2025-03-26` / `2024-11-05`; `GET https://mozhenzhen.com/api/mzz/mcp` permite obtener directamente la lista JSON en tiempo real):

| Grupo | Cantidad | Resumen de cobertura |
| :--- | :---: | :--- |
| **Herramientas principales de evaluación y comparación de precios** | **15 herramientas** | Filtrado/perfil/verificación de proveedores API, comparación de precios reales de modelos, autoevaluación de precios altos, índice del mercado de relays, comparación de planes mensuales y de programación, comparación global de suscripciones oficiales y gift cards, cuotas gratuitas diarias, relays gratuitos, alertas de bajadas de precios y riesgos recientes, cuentas y guías de uso |
| **Herramientas de Startups IA y recursos de cómputo** | **7 herramientas** | Comparativa multiciudad de políticas OPC nacionales y cupones de cómputo, parques OPC y puestos sin renta, 30 créditos cloud sin capital accionario de grandes tecnológicas para startups, caja de herramientas de más de 6,900 programas de Software IA, 22 guías de requisitos para startups, casos prácticos de Startups IA, calculadora de costos del primer año y ahorro |

<details>
<summary>Desplegar para ver: evaluación principal, comparación de precios, cuotas gratuitas y guías de uso (15 herramientas)</summary>

| Nombre de herramienta | Caso de uso | Parámetros clave | Puntos principales devueltos |
| :--- | :--- | :--- | :--- |
| `search_providers` | Buscar proveedores API confiables | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Lista de sitios, estado operativo, número de modelos cubiertos, tasa de aprobación de verificación, referencia de precios y enlace a la página principal |
| `get_provider_detail` | Consultar el perfil de un proveedor API | `query` (obligatorio), `price_limit?` | Estado operativo, sitio web oficial verificado, cotización real de modelos representativos (grupo/canal/precio de caché/fecha de observación), verificación de los últimos 30 días, reputación y avisos de riesgo |
| `check_provider_verification` | Consultar registros de verificación del proveedor API | `query` (obligatorio) | Tasa de aprobación de verificación de los últimos 30 días y acumulada, número de discrepancias de identidad y enlace al informe público de verificación más reciente |
| `compare_model_prices` | Comparar precios reales de modelos | `model` (obligatorio), `limit?` | Precio oficial de referencia frente al precio real de proveedores API verificados en los últimos 30 días (grupo, canal, precio de lectura/escritura de caché, porcentaje sobre el precio oficial, fecha de observación) |
| `check_price_fairness` | Evaluar si el canal actual es caro | `provider` (obligatorio), `model` (obligatorio) | Compara el precio actual, el precio más bajo verificado de los últimos 30 días y el precio oficial de referencia; devuelve una conclusión clara y enlaces alternativos |
| `get_relay_market_prices` | Consultar la tendencia del mercado de relays | `brand?`, `model?`, `limit?` | Devuelve por marca o modelo la mediana de cada canal respecto al precio oficial, la variación de los últimos 7 días y el número de sitios con disponibilidad |
| `compare_subscription_plans` | Comparación de planes mensuales y de programación | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Reutiliza el mismo conjunto de datos y puntuación integral del sitio oficial; calcula los tokens mensuales disponibles y el costo por cada 100 millones según el modelo y la tasa de acierto de caché (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Comparación global de suscripciones oficiales por región | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Precios de suscripciones oficiales de cada país y región verificados en los últimos 7 días (sitio oficial / App Store / Google Play) y ranking convertido a RMB |
| `compare_gift_card_prices` | Comparación global de gift cards | `brand?`, `region?`, `denomination?`, `limit?` | Valor nominal, precio real, conversión a RMB y métodos de pago de recargas oficiales directas y canales públicos de Apple / Google Play |
| `list_daily_wool` | Obtener cuotas oficiales gratuitas diarias | `cycle?`, `api_only?`, `limit?` | Ciclo de renovación, valor estimado, modelos disponibles, fecha de verificación y fecha límite, enlace oficial de reclamo y enlace al tutorial |
| `list_free_relays` | Buscar relays gratuitos | `keyword?`, `open_only?`, `limit?` | Estado de registro abierto, modelos disponibles, explicación de cuotas y límites, y enlace a la página de detalles en el sitio |
| `get_daily_updates` | Ver bajadas de precios y alertas recientes | `days?` (1–7), `kind?`, `limit?` | Novedades públicas de los últimos 1–7 días: bajadas de precios de proveedores API, discrepancias de identidad detectadas y alertas de cierre |
| `search_account_guides` | Buscar cuentas y guías de uso | `keyword?`, `kind?`, `limit?` | Resumen de manuales de marca y glosario general, puntos clave de cumplimiento antibloqueo, fecha de verificación y enlace `/guides/{slug}` |
| `get_account_guide` | Leer una guía de uso individual | `slug` (obligatorio) | Conclusiones principales, niveles de planes, comparación de rutas, solución de problemas frecuentes y enlace a la página complementaria `.md` |
| `search_account_market` | Consultar precios públicos de cuentas y recargas | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Precio de productos públicos en venta, duración, cumplimiento de garantía o enlace al perfil público del proveedor |

</details>

<details>
<summary>Desplegar para ver: Startups IA, políticas OPC y apoyo de cómputo en la nube (7 herramientas)</summary>

| Nombre de herramienta | Caso de uso | Parámetros clave | Puntos principales devueltos |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Consultar políticas OPC nacionales y cupones de cómputo | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Políticas de apoyo OPC vigentes y cupones de cómputo/tokens por localidad, comparativa entre múltiples ciudades, texto oficial original y enlaces a anexos |
| `search_opc_parks` | Consultar parques OPC nacionales y reseñas | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Puestos sin renta, soporte de registro en puesto, infraestructura de cómputo, ubicación exacta y reseñas reales de residentes |
| `search_startup_cloud_credits` | Consultar créditos cloud sin capital accionario de grandes tecnológicas | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 paquetes oficiales de apoyo de IA y cómputo en la nube de grandes tecnológicas nacionales e internacionales (créditos sin cesión de capital, requisitos de solicitud directa autofinanciada y enlace oficial de solicitud) |
| `search_startup_toolbox` | Consultar la caja de herramientas en tiempo real para Startups IA | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Conexión directa al catálogo de más de 6,900 programas de Software IA; filtra estrellas en tiempo real, alternativas de código abierto y opciones gratuitas según 6 grandes escenarios de desarrollo independiente |
| `get_compliance_guide` | Consultar trámites de requisitos para startups y evitar errores | `topic?`, `stage?`, `scenario?`, `category?` | 22 guías prácticas de ciclo completo: tarifas oficiales vs. precios de intermediarios, pasos de autogestión, lista de documentos, plantillas de autoverificación copiables y prevención de rechazos |
| `search_startup_cases` | Consultar casos prácticos de Startups IA | `topic?`, `keyword?`, `limit?` | Agrega casos reales de monetización independiente, prácticas de ingeniería para reducir costos y análisis de control de riesgos y prevención de errores, con enlace al artículo original `/news/{slug}` |
| `estimate_startup_plan` | Calculadora de costos del primer año para Startups IA | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Compara en tiempo real el gasto total en efectivo del primer año entre la vía convencional y la vía de ahorro, la tasa de consumo mensual, el volumen de pedidos para el punto de equilibrio y el fondo de referencia de políticas/créditos cloud no garantizados |

</details>

---
## Una vez instalado, puedes preguntarle directamente así

Las siguientes consultas se pueden copiar directamente en tu asistente de IA conectado al Skill / MCP de Mozhenzhen:

1. **Verificación y comparación de precios de proveedores API**
   > ¿Cuál es el precio de referencia oficial de `Claude Opus 4.6`? Entre los proveedores API verificados en Mozhenzhen durante los últimos 30 días, ¿cuáles ofrecen un precio real pagado más bajo? Incluye los enlaces a las páginas originales.
2. **Comprobar si estás pagando de más en tu canal actual**
   > Estoy usando `Claude Sonnet 4.6` en un proveedor API; ayúdame a revisar sus registros de verificación de los últimos 30 días y comprueba si mi precio actual es caro.
3. **Elegir planes mensuales de programación**
   > Tengo un presupuesto mensual de hasta 100 CNY, necesito soporte para compra directa en China continental y un consumo mensual aproximado de 500 millones de tokens (calculado con una tasa de acierto de caché del 95 %); ayúdame a elegir algunos planes de programación de IA rentables.
4. **Buscar cuotas de API gratuitas de hoy y relays gratuitos**
   > ¿Qué cuotas gratuitas oficiales de IA compatibles con llamadas API se pueden reclamar hoy? De paso, búscame algunos relays gratuitos que sigan abiertos al registro.
5. **Cálculo de costos para startups IA y cómputo gratuito de grandes tecnológicas**
   > Estoy desarrollando un SaaS de IA en solitario desde Hangzhou; ayúdame a calcular con Mozhenzhen los costos del primer año, compara las políticas de vales de cómputo OPC de Pekín, Hangzhou y Wuhan, y enumera las cuotas en la nube sin cesión de capital de grandes tecnológicas que un equipo autofinanciado de una sola persona puede solicitar directamente.

---

## Límites de privacidad, criterios de verificación y sincronización

- **Límite de cero credenciales**: Este repositorio y el MCP público nunca solicitan tu API Key, token ni credenciales de cuenta. Si necesitas probar en vivo una interfaz de proveedor API que tengas a mano, dirígete directamente a la versión web de [Verificación de modelos de Mozhenzhen](https://mozhenzhen.com/es/verify) o utiliza la herramienta de línea de comandos independiente y de código abierto [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Criterios objetivos de verificación**: La verificación de Mozhenzhen se basa en **muestreo independiente de múltiples rondas** comparado con **muestras de referencia oficiales**. Los resultados devueltos distinguen estrictamente entre «Sin muestras de verificación», «No concluyente» y «Discrepancia de identidad»; cuando se detecta «Discrepancia de identidad», solo se presenta con rigor la conclusión pública, sin hacer suposiciones infundadas sobre el modelo subyacente ni mostrar públicamente puntuaciones de latencia o estabilidad de ningún proveedor API. La información de comparación de precios relacionada con Hong Kong, Macao y Taiwán se etiqueta conforme al criterio de región de China.
- **Mecanismo de sincronización automática**: [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) se sincroniza automáticamente cada día mediante `.github/workflows/sync-skill.yml` desde la fuente oficial `https://mozhenzhen.com/SKILL.md` (sin commits si no hay cambios). El repositorio conserva únicamente un archivo de skill en la ruta estándar, lo que garantiza una instalación limpia y sin conflictos con `npx skills add mozhenzhen/mozhenzhen-skill`.

---

## Ecosistema de código abierto de Mozhenzhen

| Repositorio / Acceso | Enfoque | Casos de uso |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Página principal de la marca | Conocer rápidamente las capacidades completas de Mozhenzhen, la escala de datos en tiempo real y el acceso para alianzas de código abierto |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Repositorio público de datos de comparación sincronizado diariamente | Consultar o referenciar en Markdown la comparación de planes de programación, cuotas gratuitas, relays gratuitos, programas de nube de grandes tecnológicas y precios de suscripciones oficiales globales |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Herramienta CLI de verificación sin dependencias | Iniciar la verificación de modelos, revisar entradas ocultas y facturación de caché, y comparar dos proveedores en pantalla dividida desde la terminal con un solo comando |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/es/ai-assistant)** | Integración gráfica y prueba en línea | Probar consultas MCP en tiempo real en línea sin instalación y consultar pasos ilustrados para distintos clientes |

---

## Contribuciones y licencia de código abierto

- Si detectas errores u omisiones en la documentación, cambios en la integración de clientes o deseas aportar traducciones: te invitamos a leer la [Guía de contribución](../../CONTRIBUTING.md) o abrir un [Issue de comentarios](../../.github/ISSUE_TEMPLATE/feedback.md).
- Corrección de datos públicos del sitio web o envío de pistas adicionales: dirígete directamente a [Comentarios y reporte de problemas de Mozhenzhen](https://mozhenzhen.com/es/feedback).
- El código y la documentación de este repositorio son de código abierto bajo la [MIT License](../../LICENSE).
