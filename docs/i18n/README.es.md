<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Agent Skill oficial y 22 MCP de solo lectura sin clave" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Antes de comprar IA, consulta Mozhenzhen — Agent Skill oficial y 22 MCP públicos de solo lectura sin clave</h3>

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
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Repositorio de datos públicos</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill y MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">CLI de Verificación de modelos</a>
</p>

---

**[Mozhenzhen](https://mozhenzhen.com/es)** es el repositorio oficial del Agent Skill (`SKILL.md`) y de acceso MCP público de solo lectura. Una vez instalado, tu asistente de programación o IA de chat puede consultar directamente los datos públicos de Mozhenzhen, sin registro, sin inicio de sesión y sin solicitar nunca una API Key; cada conclusión incluye un enlace verificable a la página original de `mozhenzhen.com`.

> **Postura neutral**: gratis para los usuarios · no vende servicios de IA · los rankings no son pagados · fuentes verificables

---

## Entiéndelo en 3 segundos: qué puede consultar la IA por ti tras la instalación

> **Datos al · 2026-12-23** · [Tablas actualizadas a diario](https://github.com/mozhenzhen/ai-pricing-and-free-quota/tree/main/data)

| Verificación de modelos y comparación de Proveedores API | Planes y Suscripciones oficiales globales | Cuotas gratuitas diarias y Relays gratuitos | Startups IA y apoyo de cómputo |
| :--- | :--- | :--- | :--- |
| Cubre **10,900+** Proveedores API y **1,300+** fichas públicas de modelos. Revisa los registros de verificación de los últimos 30 días, el precio oficial frente al precio real pagado al Proveedor API y el precio con caché, para determinar si el canal actual resulta caro. | Compara **143** planes mensuales y de programación a la venta (calculados según presupuesto, uso mensual y tasas de acierto de caché del 0 %/50 %/95 %/99 %), y compara horizontalmente los precios de Suscripciones oficiales y Gift cards en distintas regiones del mundo. | Consulta **124** cuotas oficiales gratuitas de IA y **103** Relays gratuitos, con ciclo de actualización, modelos disponibles, fechas de verificación y vencimiento, y el enlace oficial de acceso. | Incluye **30** créditos de nube para startups sin participación accionaria de grandes tecnológicas, **6,900+** herramientas de Software IA, **22** guías para tramitar habilitaciones de startup, parques con políticas OPC en todo el país y una calculadora de costes del primer año. |

---

## Primeros pasos en un solo paso

### Opción 1: instalar el Agent Skill oficial (recomendado para asistentes de programación)

Compatible con clientes que admiten el estándar Agent Skills, como Claude Code, Cursor, Codex, OpenClaw, Windsurf y Antigravity:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Opción 2: conexión directa al MCP público de solo lectura sin clave (Streamable HTTP)

Con MCP, tu Asistente de IA puede realizar consultas públicas en tiempo real automáticamente durante la conversación, sin necesidad de ninguna clave de autenticación:

- **Endpoint público de solo lectura**: `https://mozhenzhen.com/api/mzz/mcp`
- **Guía visual y prueba en línea sin instalación**: <https://mozhenzhen.com/es/ai-assistant>

---

## Configuración de conexión para clientes populares (copiar y usar)

### Claude Code

```bash
# 1. Instala Agent Skill (o escribe manualmente en ~/.claude/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Añade un servidor MCP de solo lectura sin clave
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Primero ejecuta `npx skills add mozhenzhen/mozhenzhen-skill` y luego añade lo siguiente en **Settings > Tools & MCP** de Cursor (o en el proyecto `.cursor/mcp.json`):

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
# 1. Instala Agent Skill (también puedes usar curl para descargarlo en ~/.codex/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Añade un servidor MCP de solo lectura sin clave
codex mcp add mozhenzhen --url https://mozhenzhen.com/api/mzz/mcp
```

Si necesitas escribirlo manualmente en `~/.codex/config.toml`:

```toml
[mcp_servers.mozhenzhen]
url = "https://mozhenzhen.com/api/mzz/mcp"
```

### OpenClaw

```bash
# Opción A: Instalar mediante Skills CLI estándar
npx skills add mozhenzhen/mozhenzhen-skill

# Opción B: Escribir directamente desde la fuente del sitio oficial en el directorio local de skills
mkdir -p ~/.openclaw/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.openclaw/skills/mozhenzhen/SKILL.md
```

Si has activado el plugin de cliente MCP en OpenClaw, basta con apuntar el endpoint remoto Streamable HTTP a `https://mozhenzhen.com/api/mzz/mcp` (no hace falta rellenar cabeceras de autenticación).

<details>
<summary>Otros clientes (Cherry Studio / Streamable HTTP genérico / IA de chat diaria / alternativa sin MCP)</summary>

#### 1. Cherry Studio y clientes MCP Streamable HTTP genéricos

En la configuración MCP del cliente, selecciona el tipo **Streamable HTTP**, introduce la dirección `https://mozhenzhen.com/api/mzz/mcp` y no necesitas rellenar ninguna clave. Los clientes que admiten importación JSON pueden usarlo directamente:

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. IA de chat diaria (ChatGPT / Kimi / Doubao / Claude, etc.)

Descarga [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (o el [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) de este repositorio) y súbelo a la ventana de chat, o envía directamente el siguiente texto de guía a una IA con acceso a Internet:

> Primero lee las instrucciones de uso de `https://mozhenzhen.com/SKILL.md`. A partir de ahora, cuando pregunte sobre la autenticidad de Proveedores API, precios de modelos, planes mensuales, comparación de precios de Suscripciones oficiales, cuotas gratuitas de IA o apoyo de nube para startups de grandes tecnológicas, consulta los datos públicos de Mozhenzhen siguiendo estas instrucciones y añade el enlace a la página original del sitio oficial después de cada conclusión.

#### 3. Descarga manual del Skill y alternativa HTTP / Markdown sin MCP

```bash
# Descarga manual en Claude Code (en Codex, reemplaza .claude por .codex)
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# Si no tienes MCP instalado, puedes probarlo directamente mediante JSON-RPC HTTP (límite de 3 elementos por lote)
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

Si el cliente solo admite la lectura de páginas web, también puedes acceder directamente a las páginas complementarias en Markdown de texto plano y al índice de todo el sitio:

- Documentación complementaria de páginas de entidades: `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Índice del sitio: `https://mozhenzhen.com/llms.txt` y `https://mozhenzhen.com/llms-full.txt`

</details>

---

## Cómo funciona

```mermaid
flowchart LR
    A["Tu Asistente de IA<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["Descripción de la skill SKILL.md<br/>Flujo de consulta y restricciones de criterios objetivos"]
    A --> C["Endpoint MCP sin clave<br/>POST /api/mzz/mcp"]
    B -.->|"Guía para combinar llamadas según el escenario"| C
    C --> D["Mozhenzhen réplica pública de solo lectura<br/>22 herramientas (15 esenciales + 7 de emprendimiento)"]
    D --> E["Resultados estructurados y enlaces a la página original<br/>https://mozhenzhen.com/..."]
```

---
## Lista de 22 herramientas MCP de solo lectura sin clave

Actualmente hay **22 herramientas de solo lectura** disponibles públicamente (versión de protocolo `2025-06-18` / `2025-03-26` / `2024-11-05`; `GET https://mozhenzhen.com/api/mzz/mcp` permite obtener directamente la lista JSON en tiempo real):

| Grupo | Cantidad | Resumen de cobertura |
| :--- | :---: | :--- |
| **Herramientas principales de evaluación y comparación de precios** | **15 herramientas** | Filtrado/perfiles/verificación de Proveedores API, comparación de precios reales de modelos, autoevaluación de si es caro o no, índice de mercado de Proveedores API, comparación de planes mensuales y de programación, comparación de Suscripciones oficiales y Gift cards a nivel global, Cuotas gratuitas diarias, Relays gratuitos, alertas de rebajas recientes, cuentas y Guías de IA |
| **Herramientas de recursos de Startups IA y potencia de cómputo** | **7 herramientas** | Comparación entre ciudades de políticas OPC y vales de cómputo a nivel nacional, parques OPC y puestos de trabajo con alquiler gratuito, 30 créditos de nube para startups sin participación accionaria de grandes tecnológicas, caja de herramientas de más de 6.900 Software IA, 22 guías de cualificaciones para startups, casos prácticos de Startups IA, calculadora de costes y ahorro del primer año |

<details>
<summary>Expandir para ver: evaluación principal, comparación de precios, cuotas gratuitas y Guías de IA (15 herramientas)</summary>

| Nombre de la herramienta | Escenario de uso | Parámetros clave de entrada | Puntos clave de retorno |
| :--- | :--- | :--- | :--- |
| `search_providers` | Encontrar Proveedores API confiables | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Lista de sitios, estado operativo, número de modelos cubiertos, tasa de aprobación de Verificación de modelos, referencia de precios y enlace a la página principal |
| `get_provider_detail` | Consultar el perfil de un Proveedor API | `query` (obligatorio), `price_limit?` | Estado operativo, sitio web oficial verificado, cotización real de modelos representativos (grupo/canal/precio de caché/día de observación), Verificación de modelos de los últimos 30 días, reputación y advertencias de riesgo |
| `check_provider_verification` | Consultar el historial de Verificación de modelos de un Proveedor API | `query` (obligatorio) | Tasa de aprobación de Verificación de modelos de los últimos 30 días y acumulada, número de casos de identidad no coincidente y enlace al informe de verificación público más reciente |
| `compare_model_prices` | Comparar precios reales de modelos | `model` (obligatorio), `limit?` | Precio de referencia oficial frente al precio real de Proveedores API verificados en los últimos 30 días (grupo, canal, precio de lectura/escritura de caché, descuento equivalente, día de observación) |
| `check_price_fairness` | Comprobar si el canal actual es caro | `provider` (obligatorio), `model` (obligatorio) | Compara el precio actual, el precio más bajo verificado en los últimos 30 días y el precio de referencia oficial; devuelve una conclusión clara y enlaces alternativos |
| `get_relay_market_prices` | Consultar la situación del mercado de Proveedores API | `brand?`, `model?`, `limit?` | Por marca o modelo, devuelve la mediana del descuento equivalente respecto al precio oficial en cada canal, variación en los últimos 7 días y número de sitios que lo venden |
| `compare_subscription_plans` | Comparación de planes mensuales y de programación | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Reutiliza el mismo conjunto de datos y puntuación integral del sitio oficial; calcula los tokens disponibles al mes y el coste por cada 100 millones según el modelo y la tasa de acierto de caché (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Comparación de Suscripciones oficiales por región a nivel global | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Precios de Suscripciones oficiales verificados en los últimos 7 días por país y región (sitio oficial / App Store / Google Play) y ranking convertido a RMB |
| `compare_gift_card_prices` | Comparación de Gift cards a nivel global | `brand?`, `region?`, `denomination?`, `limit?` | Recarga directa oficial de Apple / Google Play y valor nominal en canales públicos, precio real, conversión a RMB y métodos de pago |
| `list_daily_wool` | Obtener cuotas gratuitas oficiales diarias | `cycle?`, `api_only?`, `limit?` | Ciclo de actualización, valor estimado, modelos disponibles, fecha de verificación y de finalización, enlace oficial de obtención y enlace al tutorial |
| `list_free_relays` | Encontrar Relays gratuitos | `keyword?`, `open_only?`, `limit?` | Estado de registro abierto, modelos disponibles, cuotas y limitaciones, y enlace a la página de detalles dentro del sitio |
| `get_daily_updates` | Ver rebajas recientes y advertencias | `days?` (1–7), `kind?`, `limit?` | Novedades públicas de los últimos 1–7 días: reducciones de precio de Proveedores API, casos de identidad no coincidente detectados y alertas de cese de operaciones |
| `search_account_guides` | Buscar cuentas y Guías de IA | `keyword?`, `kind?`, `limit?` | Resumen del manual de marca y términos generales, puntos clave de cumplimiento para evitar bloqueos, fecha de verificación y enlace a `/guides/{slug}` |
| `get_account_guide` | Leer una Guía de IA individual | `slug` (obligatorio) | Conclusión principal, niveles de planes, comparación de rutas, solución de problemas comunes y enlace a la página complementaria `.md` |
| `search_account_market` | Consultar cuentas públicas y precios de recarga | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Precios de productos públicos en venta, duración, cumplimiento de garantía o enlace al perfil público del proveedor de servicios |

</details>

<details>
<summary>Expandir para ver: Startups IA, políticas OPC y apoyo de potencia de cómputo en la nube (7 herramientas)</summary>

| Nombre de la herramienta | Escenario de uso | Parámetros clave de entrada | Puntos clave de retorno |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Consultar políticas OPC y vales de cómputo a nivel nacional | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Políticas OPC vigentes y vales de cómputo/tokens en diversas localidades, comparación horizontal entre varias ciudades, texto oficial original y enlaces a archivos adjuntos |
| `search_opc_parks` | Consultar parques OPC y reputación a nivel nacional | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Puestos de trabajo con alquiler gratuito, apoyo para registro de puesto, infraestructura de cómputo, ubicación exacta y opiniones reales de residentes |
| `search_startup_cloud_credits` | Consultar créditos de apoyo en la nube sin participación accionaria de grandes tecnológicas | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 paquetes oficiales de apoyo para Startups IA y potencia de cómputo en la nube de grandes tecnológicas nacionales e internacionales (créditos sin participación accionaria, requisitos para solicitud directa con fondos propios y entrada oficial de solicitud) |
| `search_startup_toolbox` | Consultar la caja de herramientas en tiempo real para Startups IA | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Conexión directa a una biblioteca de más de 6.900 Software IA; filtra por 6 escenarios principales de desarrollo independiente con estrellas en tiempo real, alternativas de código abierto y soluciones gratuitas |
| `get_compliance_guide` | Consultar trámites de cualificaciones para startups y evitar errores | `topic?`, `stage?`, `scenario?`, `category?` | 22 guías prácticas de todo el ciclo: tasas oficiales vs precios de intermediarios, pasos de autoservicio, lista de materiales, plantillas de autoverificación reutilizables y cómo evitar rechazos |
| `search_startup_cases` | Consultar casos prácticos de Startups IA | `topic?`, `keyword?`, `limit?` | Agrega experiencias de monetización independiente de primera línea, prácticas de ingeniería para reducción de costes y análisis de gestión de riesgos para evitar errores, con enlaces al texto original de `/news/{slug}` |
| `estimate_startup_plan` | Calculadora de costes del primer año para Startups IA | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Comparación en tiempo real del gasto total en efectivo del primer año, la quema mensual, el volumen de pedidos para recuperar la inversión y el grupo de referencia de políticas sin garantía/créditos de nube entre la ruta convencional y la ruta de ahorro |

</details>

---
## Una vez instalado, puedes preguntarle directamente así

Las siguientes preguntas se pueden copiar directamente al Asistente de IA que ya tiene integrado el Skill / MCP de Mozhenzhen:

1. **Verificación y comparación de precios de Proveedores API**
   > Ayúdame a consultar cuál es el precio de referencia oficial de `Claude Opus 4.6`. En los últimos 30 días, entre los Proveedores API verificados en Mozhenzhen, ¿cuáles tienen un precio real pagado más bajo? Incluye el enlace a la página original.
2. **Detectar si estás pagando de más en el canal actual**
   > Estoy usando `Claude Sonnet 4.6` en cierto Proveedor API; ayúdame a revisar los registros de verificación de los últimos 30 días de este proveedor y, de paso, comprobar si mi precio actual es caro.
3. **Elegir un plan mensual de programación**
   > Tengo un presupuesto mensual de menos de 100 yuanes, necesito que se pueda comprar directamente en China y uso aproximadamente 500 millones de tokens al mes (calculado con una tasa de acierto de caché del 95%). Ayúdame a elegir algunos planes de programación con IA que sean rentables.
4. **Buscar cuotas gratuitas de API y Relays gratuitos de hoy**
   > ¿Qué cuotas gratuitas oficiales de IA que admiten llamadas API se pueden reclamar hoy? De paso, ayúdame a encontrar algunos Relays gratuitos que todavía acepten registro.
5. **Cálculo de costos para Startups IA y cómputo gratuito de grandes empresas**
   > Soy una sola persona haciendo un SaaS de IA en Hangzhou. Ayúdame a calcular con Mozhenzhen el costo del primer año, a comparar las políticas de cupones de cómputo OPC de Beijing/Hangzhou/Wuhan y a enumerar las cuotas de nube sin participación accionaria de grandes empresas a las que un equipo autofinanciado individual puede aplicar directamente.

---

## Límites de privacidad, criterios de verificación y notas de sincronización

- **Límite de cero credenciales**: este repositorio y el MCP público nunca solicitan tu API Key, Token ni contraseña de cuenta. Si necesitas probar la interfaz de algún Proveedor API que tengas a mano, dirígete directamente a la versión web [Verificación de modelos de Mozhenzhen](https://mozhenzhen.com/es/verify) o utiliza la herramienta de línea de comandos independiente de código abierto [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Criterios objetivos de verificación**: la verificación de Mozhenzhen se basa en la comparación de **muestras independientes de múltiples rondas** con **muestras de referencia oficiales**. Los resultados devueltos distinguen estrictamente entre «sin muestras de verificación disponibles», «inconcluso» e «identidad no coincidente»; cuando se detecta una «identidad no coincidente», solo se presenta fielmente la conclusión pública, sin hacer conjeturas sin fundamento sobre el modelo subyacente, ni se muestran públicamente las puntuaciones de latencia o estabilidad de los Proveedores API. La información de comparación de precios relativa a Hong Kong, Macao y la región de Taiwán se etiqueta según el criterio de regiones de China.
- **Mecanismo de sincronización automática**: [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) se sincroniza automáticamente cada día mediante `.github/workflows/sync-skill.yml` desde la fuente del sitio web oficial `https://mozhenzhen.com/SKILL.md` (sin commits si no hay cambios); el repositorio conserva un único archivo de skill en la ruta estándar, lo que garantiza una instalación limpia y sin conflictos de `npx skills add mozhenzhen/mozhenzhen-skill`.

---

## Ecosistema de código abierto de Mozhenzhen

| Repositorio / Entrada | Enfoque | Casos de uso |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Página principal de la marca | Conocer rápidamente las capacidades de todo el sitio de Mozhenzhen, la escala de datos en tiempo real y el punto de entrada para colaborar con socios de código abierto |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Repositorio de datos públicos de comparación de precios con sincronización diaria | Consultar o citar la comparación en Markdown de planes de programación, cuotas gratuitas, Relays gratuitos, apoyo de nube de grandes empresas y precios globales de Suscripciones oficiales |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Herramienta de línea de comandos de verificación sin dependencias | Iniciar la Verificación de modelos con un solo comando en la terminal, auditoría de entrada oculta y facturación de caché, y comparación en pantalla simultánea de dos sitios |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/es/ai-assistant)** | Integración gráfica y prueba en línea | Experimentar en línea sin instalación las consultas MCP en tiempo real y consultar los pasos ilustrados para distintos clientes |

---

## Contribución y licencia de código abierto

- Si encuentras errores u omisiones en la documentación, cambios en la integración de clientes o deseas añadir traducciones: consulta la [Guía de contribución](../../CONTRIBUTING.md) o envía un [Issue de comentarios](../../.github/ISSUE_TEMPLATE/feedback.md).
- Para corregir datos públicos del sitio web o aportar pistas: dirígete directamente a [Comentarios de problemas de Mozhenzhen](https://mozhenzhen.com/es/feedback).
- El código y la documentación de este repositorio son de código abierto bajo la [MIT License](../../LICENSE).
