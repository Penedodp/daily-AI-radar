# Daily AI Radar — 2026-12-16

> Generado 16/12/2026 18:57 WET · **755 modelos únicos** · **1353 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **296 endpoints de 35 modelos OpenRouter monitorizados** · **82 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 82 modelos con benchmark propio, 317 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 434 |
| cheaperinference | `ok` | 392 |
| together | `ok` | 191 |
| novita | `ok` | 47 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 170 |
| openrouter_routes | `ok` | 296 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **CheaperInference** | $0.02762 | $0.4950 | $2.1283 | 7.1/10 | 57.0 |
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
| **nemotron-3.5-super-vl** | **CheaperInference** | $0.00276 | $0.0564 | $0.1410 | OpenRouter ($0.00797) | **65.4%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.12974 | $1.9800 | $9.9000 | OpenRouter ($0.36085) | **64.0%** |
| **glm-5.2** | **CheaperInference** | $0.01322 | $0.2485 | $0.7810 | OpenRouter ($0.03611) | **63.4%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00199 | $0.0304 | $0.1520 | OpenRouter ($0.00530) | **62.4%** |
| **gemma-4-26b-a4b-it** | **CheaperInference** | $0.00182 | $0.0309 | $0.1237 | OpenRouter ($0.00470) | **61.3%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.14136 | $2.1574 | $10.7869 | OpenRouter ($0.36085) | **60.8%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00589 | $0.0816 | $0.4894 | OpenRouter ($0.01443) | **59.2%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **sonar** | **CheaperInference** | $0.01605 | $0.1625 | $1.6250 | OpenRouter ($0.03895) | **58.8%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.05806 | $0.8860 | $4.4300 | OpenRouter ($0.13105) | **55.7%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.02762 (\$0.4950 in / \$2.1283 out) · Radar Value 57.0
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02008 (\$0.3705 in / \$1.4950 out) · Radar Value 49.8
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00414 (\$0.0985 in / \$0.1970 out) · Radar Value 82.6
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **qwen3.8-flash-next** vía **OpenRouter** — calidad 8.5/10 · coste/tarea $0.00750 (\$0.1500 in / \$0.5000 out) · Radar Value 79.3
5. **hy4-flash** vía **CheaperInference** — calidad 7.8/10 · coste/tarea $0.00187 (\$0.0347 in / \$0.1391 out) · Radar Value 76.6

## 🔥 Bajadas reales de precio (vs ayer)

- **ling-3.1-flash** vía **OpenRouter** — **-75.0%** (ahora \$0.0750 in / \$0.2250 out)
- **qwen3.5-35b-a3b** vía **OpenRouter** — **-53.6%** (ahora \$0.0650 in / \$0.7500 out)
- **inkling-2-small** vía **OpenRouter** — **-50.0%** (ahora \$0.1500 in / \$0.5000 out)
- **minimax-m3.1-flash** vía **OpenRouter** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter** — **-50.0%** (ahora \$0.0450 in / \$0.2500 out)
- **minimax-m3.1-flash** vía **OpenRouter → Minimax** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **deepseek-v4.1-flash** vía **OpenRouter → Alibaba** — **-50.0%** (ahora \$0.0900 in / \$0.3600 out)
- **nemotron-3.5-super-vl** vía **CheaperInference** — **-49.7%** (ahora \$0.0564 in / \$0.1410 out)
- **nemotron-3.5-lightning** vía **CheaperInference** — **-44.0%** (ahora \$0.0213 in / \$0.0532 out)
- **glm-5.3-flash** vía **OpenRouter → BaseTen (baseten/fp8)** — **-40.8%** (ahora \$0.1155 in / \$0.3850 out)
- **glm-4.7** vía **OpenRouter** — **-33.3%** (ahora \$0.4000 in / \$1.7500 out)
- **glm-5.3-flash** vía **OpenRouter → Doubleword (doubleword/fp4)** — **-33.3%** (ahora \$0.1000 in / \$0.3400 out)

### Subidas

- **glm-5.2** vía **CheaperInference** — +3537.8% (ahora \$0.2485 in / \$0.7810 out)
- **kimi-k3** vía **CheaperInference** — +511.0% (ahora \$1.1613 in / \$5.8065 out)
- **qwen3.8-27b** vía **CheaperInference** — +391.8% (ahora \$0.1704 in / \$1.0224 out)
- **glm-5.3** vía **CheaperInference** — +303.5% (ahora \$0.2785 in / \$0.8752 out)
- **kimi-k3.1-pro** vía **CheaperInference** — +301.6% (ahora \$0.8350 in / \$4.1750 out)
- **solar-mini-4-5** vía **OpenRouter** — +200.0% (ahora \$0.0300 in / \$0.1200 out)
- **nemotron-nano-12b-v2-vl** vía **CheaperInference** — +200.0% (ahora \$0.1300 in / \$0.3900 out)
- **gemma-4-31b-it** vía **CheaperInference** — +199.2% (ahora \$0.0988 in / \$0.2963 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
