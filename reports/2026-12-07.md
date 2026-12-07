# Daily AI Radar — 2026-12-07

> Generado 07/12/2026 21:56 WET · **747 modelos únicos** · **1237 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **192 endpoints de 35 modelos OpenRouter monitorizados** · **80 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 80 modelos con benchmark propio, 329 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_118 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 427 |
| cheaperinference | `ok` | 378 |
| together | `ok` | 197 |
| novita | `ok` | 48 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 164 |
| openrouter_routes | `ok` | 192 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **OpenRouter** | $0.02790 | $0.5000 | $2.1500 | 7.1/10 | 56.9 |
| 💻 Coding | LMArena WebDev Arena | **inkling-2-small** | **OpenRouter → PrimeIntellect (primeintellect/flex)** | $0.00375 | $0.0750 | $0.2500 | 8.6/10 | 82.9 |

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
| **qwen-mt-plus** | **Novita AI** | $0.01352 | $0.2590 | $0.7750 | CheaperInference ($0.08348) | **83.8%** |
| **ling-3.1-flash** | **CheaperInference** | $0.00333 | $0.0638 | $0.1913 | OpenRouter ($0.01567) | **78.8%** |
| **deepseek-r1-0528** | **OpenRouter** | $0.03044 | $0.5000 | $2.1500 | Together AI ($0.14341) | **78.8%** |
| **qwen3-coder-30b-a3b-instruct** | **OpenRouter** | $0.00412 | $0.0700 | $0.2800 | CheaperInference ($0.01917) | **78.5%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **mistral-nemo** | **OpenRouter** | $0.00114 | $0.0290 | $0.0300 | CheaperInference ($0.00380) | **70.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **gemma-4-26b-a4b-it** | **OpenRouter** | $0.00252 | $0.0445 | $0.1633 | CheaperInference ($0.00751) | **66.4%** |
| **qwen3-235b-a22b-2507** | **CheaperInference** | $0.00335 | $0.0569 | $0.2275 | OpenRouter ($0.00984) | **66.0%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **llama-4-maverick** | **CheaperInference** | $0.00663 | $0.1239 | $0.3955 | OpenRouter ($0.01795) | **63.1%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **sonar** | **CheaperInference** | $0.01605 | $0.1625 | $1.6250 | OpenRouter ($0.03895) | **58.8%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **o3** vía **CheaperInference** — calidad 7.7/10 · coste/tarea $0.07085 (\$1.3121 in / \$5.2483 out) · Radar Value 49.5
3. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02132 (\$0.3933 in / \$1.5870 out) · Radar Value 49.4
4. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.05376 (\$0.9956 in / \$3.9825 out) · Radar Value 39.6

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **OpenRouter → Darkbloom (darkbloom/fp4)** — calidad 8.6/10 · coste/tarea $0.00466 (\$0.1000 in / \$0.2772 out) · Radar Value 82.3
3. **glm-5.3-flash** vía **OpenRouter** — calidad 8.3/10 · coste/tarea $0.00167 (\$0.0399 in / \$0.0784 out) · Radar Value 81.6
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.00901 (\$0.1877 in / \$0.5627 out) · Radar Value 81.0
5. **minimax-m3.1-flash** vía **OpenRouter** — calidad 7.9/10 · coste/tarea $0.00405 (\$0.0750 in / \$0.3000 out) · Radar Value 76.0

## 🔥 Bajadas reales de precio (vs ayer)

- **glm-5.3-flash** vía **OpenRouter** — **-84.3%** (ahora \$0.0399 in / \$0.0784 out)
- **gemma-3-27b-it** vía **OpenRouter** — **-64.4%** (ahora \$0.0800 in / \$0.1600 out)
- **inkling-2-mini** vía **OpenRouter** — **-58.7%** (ahora \$0.0248 in / \$0.0990 out)
- **nemotron-3-ultra-550b-a55b** vía **OpenRouter** — **-50.0%** (ahora \$0.2500 in / \$2.0000 out)
- **deepseek-v4-pro-0813** vía **CheaperInference** — **-40.1%** (ahora \$0.3363 in / \$1.0089 out)
- **glm-5.1** vía **OpenRouter** — **-39.3%** (ahora \$0.8498 in / \$2.6708 out)
- **gemma-4-26b-a4b-it** vía **OpenRouter** — **-34.0%** (ahora \$0.0445 in / \$0.1633 out)
- **minimax-m3.1-flash** vía **OpenRouter → Venice** — **-30.0%** (ahora \$0.1313 in / \$0.5250 out)
- **deepseek-v4-pro** vía **OpenRouter** — **-28.6%** (ahora \$0.6356 in / \$1.5851 out)
- **aion-3.5** vía **CheaperInference** — **-23.5%** (ahora \$1.9500 in / \$3.9000 out)
- **aion-3.5-mini** vía **CheaperInference** — **-23.5%** (ahora \$0.4550 in / \$0.9100 out)
- **gemma-3-4b-it** vía **CheaperInference** — **-23.5%** (ahora \$0.0325 in / \$0.0650 out)

### Subidas

- **lingsante-3.1-air-vl** vía **OpenRouter** — +100.0% (ahora \$0.1200 in / \$0.3600 out)
- **mimo-v2.6-flash-mopd** vía **OpenRouter** — +100.0% (ahora \$0.5000 in / \$1.0000 out)
- **qwen3.8-27b** vía **OpenRouter → Chutes (chutes/fp8)** — +66.7% (ahora \$0.0340 in / \$1.2500 out)
- **glm-5.3-flash** vía **OpenRouter → Particle AI (particle-ai/nvfp4)** — +50.0% (ahora \$0.1100 in / \$0.6000 out)
- **glm-5.3-flash** vía **OpenRouter → Pareto Inference (pareto-inference/nvfp4)** — +44.0% (ahora \$0.0450 in / \$0.1800 out)
- **glm-5.3-flash** vía **OpenRouter → InferenceNet (inference-net/us)** — +34.3% (ahora \$0.1450 in / \$0.3500 out)
- **glm-5.3-flash** vía **OpenRouter → InferenceNet (inference-net/fp4)** — +34.3% (ahora \$0.1450 in / \$0.3500 out)
- **claude-fable-5.2** vía **CheaperInference** — +30.8% (ahora \$6.8000 in / \$34.0000 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
