# Daily AI Radar — 2026-12-30

> Generado 30/12/2026 16:56 WET · **781 modelos únicos** · **1387 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **303 endpoints de 35 modelos OpenRouter monitorizados** · **82 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 82 modelos con benchmark propio, 336 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 453 |
| cheaperinference | `ok` | 405 |
| together | `ok` | 191 |
| novita | `ok` | 42 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 179 |
| openrouter_routes | `ok` | 303 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **CheaperInference** | $0.02717 | $0.4869 | $2.0939 | 7.1/10 | 57.1 |
| 💻 Coding | LMArena WebDev Arena | **mimo-v2.6-flash** | **OpenRouter → Venice (venice/fp8)** | $0.00294 | $0.0700 | $0.1400 | 8.6/10 | 83.6 |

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
| **deepseek-v4-pro-0813** | **CheaperInference** | $0.01950 | $0.3733 | $1.1199 | OpenRouter ($0.06895) | **71.7%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00251 | $0.0490 | $0.1400 | OpenRouter ($0.00788) | **68.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01007 | $0.1750 | $0.6650 | Together AI ($0.03068) | **67.2%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.04766 | $0.7274 | $3.6370 | OpenRouter ($0.13105) | **63.6%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00577 | $0.0800 | $0.4800 | OpenRouter ($0.01443) | **60.0%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00434 | $0.0601 | $0.3604 | OpenRouter ($0.00986) | **56.0%** |
| **sonar** | **CheaperInference** | $0.01728 | $0.1750 | $1.7500 | OpenRouter ($0.03895) | **55.6%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.17071 | $2.6052 | $13.0260 | OpenRouter ($0.36085) | **52.7%** |
| **qwen3-coder-next** | **CheaperInference** | $0.00436 | $0.0665 | $0.3326 | OpenRouter ($0.00919) | **52.6%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.02717 (\$0.4869 in / \$2.0939 out) · Radar Value 57.1
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.03059 (\$0.5643 in / \$2.2770 out) · Radar Value 46.5
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.05103 (\$0.9450 in / \$3.7800 out) · Radar Value 40.1

### 💻 Coding · LMArena WebDev Arena
1. **mimo-v2.6-flash** vía **OpenRouter → Venice (venice/fp8)** — calidad 8.6/10 · coste/tarea $0.00294 (\$0.0700 in / \$0.1400 out) · Radar Value 83.6
2. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
3. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00750 (\$0.1500 in / \$0.5000 out) · Radar Value 80.2
4. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02982 (\$0.5600 in / \$2.1700 out) · Radar Value 77.6
5. **hy4-flash** vía **CheaperInference** — calidad 7.9/10 · coste/tarea $0.00184 (\$0.0340 in / \$0.1363 out) · Radar Value 77.6

## 🔥 Bajadas reales de precio (vs ayer)

- **glm-5.3** vía **OpenRouter** — **-82.8%** (ahora \$0.0774 in / \$1.5540 out)
- **gpt-5.6-terra** vía **CheaperInference** — **-59.3%** (ahora \$0.8000 in / \$4.8000 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → PrimaLabs** — **-52.4%** (ahora \$0.0500 in / \$0.3000 out)
- **hy4** vía **OpenRouter → Venice (venice/fp4)** — **-50.0%** (ahora \$0.4170 in / \$1.2505 out)
- **mimo-v2.6-flash** vía **OpenRouter → Venice (venice/fp8)** — **-50.0%** (ahora \$0.0700 in / \$0.1400 out)
- **mimo-v2.6-pro** vía **OpenRouter → PrimaLabs (primalabs/fp8)** — **-50.0%** (ahora \$0.7920 in / \$1.5840 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → PrimaLabs (primalabs/mxfp4)** — **-44.0%** (ahora \$0.0280 in / \$0.1500 out)
- **gemma-4-26b-a4b-it** vía **OpenRouter** — **-39.3%** (ahora \$0.0455 in / \$0.2210 out)
- **deepseek-v4-pro-0813** vía **CheaperInference** — **-37.4%** (ahora \$0.3733 in / \$1.1199 out)
- **qwen3.8-27b** vía **OpenRouter → PrimeIntellect (primeintellect/fp8)** — **-35.8%** (ahora \$0.1470 in / \$1.3510 out)
- **qwen3.8-27b** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — **-35.7%** (ahora \$0.0370 in / \$1.1970 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → InferenceNet (inference-net/fp8/us)** — **-30.0%** (ahora \$0.1400 in / \$0.1540 out)

### Subidas

- **deepseek-v4.1-flash-1214** vía **OpenRouter → Baidu** — +350.0% (ahora \$0.0675 in / \$0.2700 out)
- **qwen4-35b-a3b** vía **OpenRouter** — +200.0% (ahora \$0.0600 in / \$0.3600 out)
- **deepseek-v4.1-flash-1214** vía **CheaperInference** — +186.5% (ahora \$0.0449 in / \$0.1795 out)
- **gemma-3-27b-it** vía **CheaperInference** — +181.2% (ahora \$0.0591 in / \$0.3323 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter** — +150.0% (ahora \$0.0280 in / \$0.1500 out)
- **deepseek-flash** vía **OpenRouter** — +150.0% (ahora \$0.0280 in / \$0.1500 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Morph (morph/fp8)** — +135.0% (ahora \$0.2350 in / \$0.1060 out)
- **glm-5.2** vía **OpenRouter** — +114.9% (ahora \$0.0650 in / \$5.2000 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
