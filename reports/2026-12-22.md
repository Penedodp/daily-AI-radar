# Daily AI Radar — 2026-12-22

> Generado 22/12/2026 15:55 WET · **772 modelos únicos** · **1509 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **433 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 316 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 450 |
| cheaperinference | `ok` | 395 |
| together | `ok` | 191 |
| novita | `ok` | 47 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 175 |
| openrouter_routes | `ok` | 433 |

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
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | OpenRouter | $0.02790 | $0.5000 | $2.1500 | 7.1/10 |
| 💻 Coding | LMArena WebDev Arena | **minimax-m4** | OpenRouter | $0.04260 | $0.8000 | $3.1000 | 9.8/10 |

_Próximamente: 🤖 Agentic coding · 🧠 Razonamiento · ⚡ General (sin benchmark automatizado todavía)._

\* *Aider Polyglot Leaderboard (pass-rate de un test de corrección fijo) y LMArena WebDev Arena (rating Elo por voto humano) son benchmarks distintos, escalados a 0–10 cada uno por separado. **Nunca se ordenan entre sí como si fueran la misma escala** — cada tabla indica la fuente exacta junto al dato, no solo al pasar el ratón por encima. Emparejados automáticamente por nombre de modelo; sin match fiable, el modelo queda sin puntuar en vez de estimarse.*

\*\* *Radar Value es un índice propio (no un benchmark) que combina calidad medida y coste estimado: `calidad × 10 / sqrt(1 + coste_tarea / 0.05)`. El ancla de 0.05 USD/tarea es el punto en el que empieza a penalizar el coste; es configurable en `config.json`.*

## 🔀 Mismo modelo, proveedor/ruta más barata

| Modelo | Más barato | Coste perfil | $/M input | $/M output | Siguiente | Ahorro vs siguiente |
|---|---|---:|---:|---:|---|---:|
| **qwen-mt-plus** | **Novita AI** | $0.01352 | $0.2590 | $0.7750 | CheaperInference ($0.08348) | **83.8%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00382 | $0.0529 | $0.3177 | OpenRouter ($0.00986) | **61.2%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **gpt-oss-20b** | **CheaperInference** | $0.00076 | $0.0117 | $0.0583 | OpenRouter ($0.00183) | **58.3%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00606 | $0.0840 | $0.5040 | OpenRouter ($0.01443) | **58.0%** |
| **glm-5.2** | **CheaperInference** | $0.01551 | $0.2916 | $0.9165 | OpenRouter ($0.03611) | **57.0%** |
| **gemma-4-26b-a4b-it** | **CheaperInference** | $0.00182 | $0.0317 | $0.1193 | OpenRouter ($0.00392) | **53.6%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.17231 | $2.6296 | $13.1480 | OpenRouter ($0.36085) | **52.3%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.06461 | $0.9860 | $4.9300 | OpenRouter ($0.13105) | **50.7%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.03059 (\$0.5643 in / \$2.2770 out) · Radar Value 46.5
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.07217 (\$1.3365 in / \$5.3460 out) · Radar Value 36.5

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00453 (\$0.1079 in / \$0.2157 out) · Radar Value 82.4
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02769 (\$0.5200 in / \$2.0150 out) · Radar Value 78.6
5. **hy4-flash** vía **CheaperInference** — calidad 7.8/10 · coste/tarea $0.00191 (\$0.0353 in / \$0.1418 out) · Radar Value 76.6

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash-1214** vía **OpenRouter → PrimaLabs (primalabs/mxfp4)** — **-83.3%** (ahora \$0.0400 in / \$0.0800 out)
- **deepseek-v4.1-flash-1214-ultrafast** vía **CheaperInference** — **-52.4%** (ahora \$0.3712 in / \$1.4846 out)
- **e2ee-gemma-4-26b-a4b-uncensored-p** vía **CheaperInference** — **-50.9%** (ahora \$0.0574 in / \$0.2659 out)
- **dolphin-mistral-24b-venice-edition** vía **OpenRouter** — **-50.0%** (ahora \$0.1000 in / \$0.4500 out)
- **gemma-3-4b-it** vía **OpenRouter** — **-50.0%** (ahora \$0.0400 in / \$0.0500 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Ionstream** — **-42.9%** (ahora \$0.1100 in / \$0.2000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Particle AI (particle-ai/us)** — **-41.2%** (ahora \$0.0575 in / \$0.4500 out)
- **hy4-flash** vía **OpenRouter → Featherless (featherless/fp8)** — **-41.2%** (ahora \$0.0390 in / \$0.1435 out)
- **mistral-5-flash** vía **CheaperInference** — **-34.4%** (ahora \$0.0576 in / \$0.1645 out)
- **mistral-5-nano** vía **CheaperInference** — **-34.4%** (ahora \$0.0288 in / \$0.0823 out)
- **claude-fable-5.1** vía **CheaperInference** — **-34.3%** (ahora \$6.5000 in / \$32.5000 out)
- **qwen3.8-max-0902** vía **CheaperInference** — **-33.6%** (ahora \$1.3138 in / \$3.9414 out)

### Subidas

- **glm-flash** vía **OpenRouter** — +226.1% (ahora \$0.1100 in / \$0.6000 out)
- **glm-5.3-flash** vía **OpenRouter** — +226.1% (ahora \$0.1100 in / \$0.6000 out)
- **gpt-oss-120b** vía **OpenRouter** — +143.2% (ahora \$0.0900 in / \$0.3600 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Inceptron (inceptron/fp4)** — +100.0% (ahora \$0.3000 in / \$0.8000 out)
- **glm-4.5** vía **CheaperInference** — +80.0% (ahora \$0.5940 in / \$2.1780 out)
- **nemotron-3-ultra-550b-a55b** vía **CheaperInference** — +63.7% (ahora \$0.2475 in / \$1.9443 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → InferenceNet (inference-net/us/fast)** — +63.6% (ahora \$0.4500 in / \$1.8000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → InferenceNet (inference-net/fast)** — +63.6% (ahora \$0.4500 in / \$1.8000 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
