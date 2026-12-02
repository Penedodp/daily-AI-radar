# Daily AI Radar — 2026-12-02

> Generado 02/12/2026 05:50 WET · **720 modelos únicos** · **1175 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **183 endpoints de 35 modelos OpenRouter monitorizados** · **77 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 77 modelos con benchmark propio, 325 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 426 |
| cheaperinference | `ok` | 330 |
| together | `ok` | 196 |
| novita | `ok` | 45 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 161 |
| openrouter_routes | `ok` | 183 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **OpenRouter** | $0.02808 | $0.5000 | $2.1800 | 7.1/10 | 56.8 |
| 💻 Coding | LMArena WebDev Arena | **inkling-2-small** | **OpenRouter → PrimeIntellect (primeintellect/flex)** | $0.00375 | $0.0750 | $0.2500 | 8.7/10 | 83.9 |

## 🧠 Mayor puntuación entre modelos de pago (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad |
|---|---|---|---|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **o3** | OpenRouter | $0.10800 | $2.0000 | $8.0000 | 7.7/10 |
| 💻 Coding | LMArena WebDev Arena | **qwen3.8-max-0902** | OpenRouter | $0.09600 | $2.0000 | $6.0000 | 9.0/10 |

_Próximamente: 🤖 Agentic coding · 🧠 Razonamiento · ⚡ General (sin benchmark automatizado todavía)._

\* *Aider Polyglot Leaderboard (pass-rate de un test de corrección fijo) y LMArena WebDev Arena (rating Elo por voto humano) son benchmarks distintos, escalados a 0–10 cada uno por separado. **Nunca se ordenan entre sí como si fueran la misma escala** — cada tabla indica la fuente exacta junto al dato, no solo al pasar el ratón por encima. Emparejados automáticamente por nombre de modelo; sin match fiable, el modelo queda sin puntuar en vez de estimarse.*

\*\* *Radar Value es un índice propio (no un benchmark) que combina calidad medida y coste estimado: `calidad × 10 / sqrt(1 + coste_tarea / 0.05)`. El ancla de 0.05 USD/tarea es el punto en el que empieza a penalizar el coste; es configurable en `config.json`.*

## 🔀 Mismo modelo, proveedor/ruta más barata

| Modelo | Más barato | Coste perfil | $/M input | $/M output | Siguiente | Ahorro vs siguiente |
|---|---|---:|---:|---:|---|---:|
| **deepseek-r1-0528** | **OpenRouter** | $0.03064 | $0.5000 | $2.1800 | Together AI ($0.14341) | **78.6%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13150 | $2.0068 | $10.0341 | OpenRouter ($0.36085) | **63.6%** |
| **llama-4-maverick** | **CheaperInference** | $0.00654 | $0.1222 | $0.3900 | OpenRouter ($0.01795) | **63.6%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00581 | $0.0805 | $0.4830 | OpenRouter ($0.01443) | **59.7%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **sonar** | **CheaperInference** | $0.01605 | $0.1625 | $1.6250 | OpenRouter ($0.03895) | **58.8%** |
| **qwen3.8-27b** | **CheaperInference** | $0.00408 | $0.0750 | $0.2500 | OpenRouter → Chutes (chutes/fp8) ($0.00957) | **57.3%** |
| **hy4** | **CheaperInference** | $0.00980 | $0.1877 | $0.5627 | OpenRouter ($0.02178) | **55.0%** |
| **gemini-3.8-flash** | **CheaperInference** | $0.02211 | $0.3375 | $1.6875 | OpenRouter ($0.04914) | **55.0%** |
| **gemini-3.7-flash** | **CheaperInference** | $0.02211 | $0.3375 | $1.6875 | OpenRouter ($0.04914) | **55.0%** |
| **gemini-3.6-flash** | **CheaperInference** | $0.02211 | $0.3375 | $1.6875 | OpenRouter ($0.04914) | **55.0%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02808 (\$0.5000 in / \$2.1800 out) · Radar Value 56.8
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02627 (\$0.4845 in / \$1.9550 out) · Radar Value 47.8
3. **o3** vía **CheaperInference** — calidad 7.7/10 · coste/tarea $0.09180 (\$1.7000 in / \$6.8000 out) · Radar Value 45.7
4. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04738 (\$0.8775 in / \$3.5100 out) · Radar Value 40.8

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.7/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 83.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00453 (\$0.1078 in / \$0.2156 out) · Radar Value 82.4
3. **glm-5.3-flash** vía **CheaperInference** — calidad 8.3/10 · coste/tarea $0.00118 (\$0.0281 in / \$0.0565 out) · Radar Value 82.0
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.00901 (\$0.1877 in / \$0.5627 out) · Radar Value 81.0
5. **qwen3.8-27b** vía **CheaperInference** — calidad 8.0/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 77.2

## 🔥 Bajadas reales de precio (vs último snapshot disponible · 2026-11-30)

- **glm-5.3** vía **CheaperInference** — **-100.0%** (ahora \$0.0000 in / \$1.1000 out)
- **deepseek-v3.2** vía **CheaperInference** — **-76.1%** (ahora \$0.2290 in / \$0.2875 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter** — **-60.0%** (ahora \$0.0200 in / \$0.2000 out)
- **deepseek-flash** vía **OpenRouter** — **-60.0%** (ahora \$0.0200 in / \$0.2000 out)
- **qwen3.8-27b** vía **OpenRouter → Reka (reka/fp8)** — **-55.6%** (ahora \$0.2000 in / \$1.5000 out)
- **glm-5.3-flash** vía **OpenRouter → Cohere (cohere/nvfp4)** — **-41.2%** (ahora \$0.0750 in / \$0.2000 out)
- **gpt-oss-120b** vía **OpenRouter** — **-40.0%** (ahora \$0.0300 in / \$0.1870 out)
- **glm-5.3-flash** vía **OpenRouter → Particle AI (particle-ai/nvfp4)** — **-38.5%** (ahora \$0.1200 in / \$0.4000 out)
- **qwen3.6-27b** vía **OpenRouter** — **-37.5%** (ahora \$0.2500 in / \$2.0000 out)
- **glm-4.7** vía **CheaperInference** — **-36.7%** (ahora \$0.3450 in / \$1.5425 out)
- **glm-4.5** vía **CheaperInference** — **-35.3%** (ahora \$0.3300 in / \$1.2100 out)
- **deepseek-v4.1-flash-1017-ultrafast** vía **CheaperInference** — **-30.8%** (ahora \$1.0800 in / \$4.3200 out)

### Subidas

- **glm-5.3-flash** vía **OpenRouter** — +513.5% (ahora \$0.1500 in / \$0.5000 out)
- **glm** vía **OpenRouter** — +473.1% (ahora \$0.4000 in / \$2.4640 out)
- **gemini-4-argon** vía **CheaperInference** — +188.9% (ahora \$2.6000 in / \$13.0000 out)
- **gemini-4-carbon** vía **CheaperInference** — +188.9% (ahora \$2.6000 in / \$13.0000 out)
- **gemma-3-27b-it** vía **OpenRouter** — +181.2% (ahora \$0.0800 in / \$0.4500 out)
- **deepseek-v4-pro** vía **OpenRouter → Baidu (baidu/fp8)** — +153.8% (ahora \$1.6900 in / \$3.3800 out)
- **gpt-oss-safeguard-20b** vía **OpenRouter** — +126.7% (ahora \$0.1700 in / \$0.3600 out)
- **gpt-oss-20b** vía **OpenRouter** — +126.7% (ahora \$0.1700 in / \$0.3600 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
