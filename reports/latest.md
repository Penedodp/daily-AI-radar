# Daily AI Radar — 2026-12-28

> Generado 28/12/2026 19:08 WET · **785 modelos únicos** · **1376 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **288 endpoints de 35 modelos OpenRouter monitorizados** · **82 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 82 modelos con benchmark propio, 316 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 453 |
| cheaperinference | `ok` | 407 |
| together | `ok` | 191 |
| novita | `ok` | 44 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 176 |
| openrouter_routes | `ok` | 288 |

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
| **qwen-mt-plus** | **Novita AI** | $0.01352 | $0.2590 | $0.7750 | CheaperInference ($0.08990) | **85.0%** |
| **deepseek-v4-pro-0813** | **CheaperInference** | $0.01818 | $0.3480 | $1.0441 | OpenRouter ($0.06895) | **73.6%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00251 | $0.0490 | $0.1400 | OpenRouter ($0.00788) | **68.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01007 | $0.1750 | $0.6650 | Together AI ($0.03068) | **67.2%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.04956 | $0.7564 | $3.7820 | OpenRouter ($0.13105) | **62.2%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00375 | $0.0520 | $0.3121 | OpenRouter ($0.00986) | **61.9%** |
| **gemma-4-31b-it** | **CheaperInference** | $0.00362 | $0.0834 | $0.1396 | OpenRouter ($0.00912) | **60.3%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00600 | $0.0832 | $0.4990 | OpenRouter ($0.01443) | **58.4%** |
| **sonar** | **CheaperInference** | $0.01728 | $0.1750 | $1.7500 | OpenRouter ($0.03895) | **55.6%** |
| **glm-5.3** | **CheaperInference** | $0.01316 | $0.2475 | $0.7779 | OpenRouter ($0.02782) | **52.7%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.17071 | $2.6052 | $13.0260 | OpenRouter ($0.36085) | **52.7%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.03059 (\$0.5643 in / \$2.2770 out) · Radar Value 46.5
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.05103 (\$0.9450 in / \$3.7800 out) · Radar Value 40.1

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00464 (\$0.1104 in / \$0.2208 out) · Radar Value 82.3
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.01401 (\$0.2919 in / \$0.8753 out) · Radar Value 77.8
5. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02982 (\$0.5600 in / \$2.1700 out) · Radar Value 77.6

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash-abliterated** vía **CheaperInference** — **-80.8%** (ahora \$0.0759 in / \$0.3037 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Baidu (baidu/fp8)** — **-65.1%** (ahora \$0.0977 in / \$0.3944 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Baidu** — **-64.3%** (ahora \$0.0375 in / \$0.1500 out)
- **qwen3-coder-30b-a3b-instruct** vía **OpenRouter** — **-53.3%** (ahora \$0.0700 in / \$0.2800 out)
- **qwen4-35b-a3b** vía **OpenRouter → DekaLLM** — **-50.0%** (ahora \$0.0300 in / \$0.1800 out)
- **glm-4.7-flash-heretic** vía **CheaperInference** — **-46.8%** (ahora \$0.0212 in / \$0.1214 out)
- **deepseek-v4-pro-0813** vía **CheaperInference** — **-46.7%** (ahora \$0.3480 in / \$1.0441 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → BaseTen (baseten/us)** — **-40.8%** (ahora \$0.1925 in / \$0.7700 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → BaseTen** — **-40.8%** (ahora \$0.1925 in / \$0.7700 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Cloudflare (cloudflare/fp8)** — **-40.0%** (ahora \$0.1500 in / \$0.1200 out)
- **mimo-v2.6-pro** vía **OpenRouter → PrimaLabs (primalabs/fp8)** — **-40.0%** (ahora \$1.5840 in / \$3.1680 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Inceptron (inceptron/fp4)** — **-33.3%** (ahora \$0.2000 in / \$0.4500 out)

### Subidas

- **ling-3.1-flash** vía **OpenRouter** — +433.3% (ahora \$0.4000 in / \$1.2000 out)
- **gemma-4-31b-it** vía **OpenRouter** — +244.8% (ahora \$0.2000 in / \$0.4000 out)
- **ling-3.1-flash** vía **CheaperInference** — +188.5% (ahora \$0.2100 in / \$0.6300 out)
- **nemotron-3.5-lightning** vía **OpenRouter** — +100.0% (ahora \$0.0500 in / \$0.1600 out)
- **dolphin-mistral-24b-venice-edition** vía **OpenRouter** — +100.0% (ahora \$0.2000 in / \$0.9000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Tenstorrent (tenstorrent/fp8)** — +100.0% (ahora \$0.0500 in / \$0.8000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Doubleword (doubleword/fp8/eu)** — +80.0% (ahora \$0.1800 in / \$0.7200 out)
- **qwen3.8-27b** vía **OpenRouter** — +71.4% (ahora \$0.0600 in / \$1.9600 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
