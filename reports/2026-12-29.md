# Daily AI Radar — 2026-12-29

> Generado 29/12/2026 16:34 WET · **782 modelos únicos** · **1387 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **302 endpoints de 35 modelos OpenRouter monitorizados** · **82 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 82 modelos con benchmark propio, 329 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 453 |
| cheaperinference | `ok` | 406 |
| together | `ok` | 191 |
| novita | `ok` | 42 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 178 |
| openrouter_routes | `ok` | 302 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **OpenRouter** | $0.02790 | $0.5000 | $2.1500 | 7.1/10 | 56.9 |
| 💻 Coding | LMArena WebDev Arena | **mimo-v2.6-flash** | **CheaperInference** | $0.00393 | $0.0935 | $0.1871 | 8.6/10 | 82.8 |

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
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00251 | $0.0490 | $0.1400 | OpenRouter ($0.00788) | **68.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01007 | $0.1750 | $0.6650 | Together AI ($0.03068) | **67.2%** |
| **qwen3-coder-next** | **CheaperInference** | $0.00325 | $0.0496 | $0.2482 | OpenRouter ($0.00919) | **64.6%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00375 | $0.0520 | $0.3121 | OpenRouter ($0.00986) | **61.9%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.05250 | $0.8012 | $4.0060 | OpenRouter ($0.13105) | **59.9%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00593 | $0.0821 | $0.4928 | OpenRouter ($0.01443) | **58.9%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **sonar** | **CheaperInference** | $0.01728 | $0.1750 | $1.7500 | OpenRouter ($0.03895) | **55.6%** |
| **deepseek-v4-pro-0813** | **CheaperInference** | $0.03116 | $0.5966 | $1.7897 | OpenRouter ($0.06895) | **54.8%** |
| **glm-5.1** | **CheaperInference** | $0.03361 | $0.6320 | $1.9862 | Novita AI ($0.07381) | **54.5%** |
| **gemma-4-26b-a4b-it** | **CheaperInference** | $0.00184 | $0.0325 | $0.1193 | OpenRouter ($0.00392) | **52.9%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.03059 (\$0.5643 in / \$2.2770 out) · Radar Value 46.5
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.05552 (\$1.0282 in / \$4.1126 out) · Radar Value 39.2

### 💻 Coding · LMArena WebDev Arena
1. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00393 (\$0.0935 in / \$0.1871 out) · Radar Value 82.8
2. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
3. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00750 (\$0.1500 in / \$0.5000 out) · Radar Value 80.2
4. **hy4-flash** vía **CheaperInference** — calidad 7.9/10 · coste/tarea $0.00175 (\$0.0323 in / \$0.1297 out) · Radar Value 77.7
5. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02982 (\$0.5600 in / \$2.1700 out) · Radar Value 77.6

## 🔥 Bajadas reales de precio (vs ayer)

- **gemma-4-31b-it** vía **OpenRouter** — **-65.3%** (ahora \$0.0830 in / \$0.1390 out)
- **deepseek-v4.1-flash-1214** vía **CheaperInference** — **-60.0%** (ahora \$0.0157 in / \$0.0626 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Baidu** — **-60.0%** (ahora \$0.0150 in / \$0.0600 out)
- **dolphin-mistral-24b-venice-edition** vía **OpenRouter** — **-50.0%** (ahora \$0.1000 in / \$0.4500 out)
- **glm-5.3-flash** vía **OpenRouter → Ionstream (ionstream/nvfp4)** — **-50.0%** (ahora \$0.0700 in / \$0.2500 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → BaseTen (baseten/us)** — **-40.8%** (ahora \$0.2310 in / \$0.9240 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → BaseTen** — **-40.8%** (ahora \$0.2310 in / \$0.9240 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter** — **-40.0%** (ahora \$0.0150 in / \$0.0600 out)
- **deepseek-flash** vía **OpenRouter** — **-40.0%** (ahora \$0.0150 in / \$0.0600 out)
- **aion-3.0** vía **CheaperInference** — **-39.9%** (ahora \$1.7406 in / \$3.4812 out)
- **qwen3-235b-a22b-2507** vía **OpenRouter** — **-35.7%** (ahora \$0.0900 in / \$0.5500 out)
- **deepseek-v3.2** vía **CheaperInference** — **-33.8%** (ahora \$0.1340 in / \$0.4000 out)

### Subidas

- **inkling-2-small** vía **OpenRouter** — +200.0% (ahora \$0.1900 in / \$1.5000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → PrimaLabs (primalabs/mxfp4)** — +150.0% (ahora \$0.0500 in / \$0.1500 out)
- **glm-5.3-flash** vía **OpenRouter → Wafer (wafer/nvfp4)** — +130.8% (ahora \$0.1500 in / \$0.5000 out)
- **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — +100.0% (ahora \$0.1500 in / \$0.5000 out)
- **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/fp4)** — +100.0% (ahora \$0.3000 in / \$1.0000 out)
- **gpt-5.6-terra** vía **CheaperInference** — +86.7% (ahora \$1.9676 in / \$11.8056 out)
- **deepseek-v4-pro-0813** vía **CheaperInference** — +71.4% (ahora \$0.5966 in / \$1.7897 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Morph (morph/fp8)** — +66.7% (ahora \$0.0750 in / \$0.2700 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
