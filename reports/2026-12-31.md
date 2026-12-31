# Daily AI Radar — 2026-12-31

> Generado 31/12/2026 16:28 WET · **777 modelos únicos** · **1417 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **345 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 327 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_114 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 451 |
| cheaperinference | `ok` | 403 |
| together | `ok` | 191 |
| novita | `ok` | 34 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 179 |
| openrouter_routes | `ok` | 345 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **OpenRouter** | $0.02790 | $0.5000 | $2.1500 | 7.1/10 | 56.9 |
| 💻 Coding | LMArena WebDev Arena | **mimo-v2.6-flash** | **CheaperInference** | $0.00217 | $0.0517 | $0.1034 | 8.6/10 | 84.2 |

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
| **deepseek-v4-pro-0813** | **CheaperInference** | $0.01931 | $0.3697 | $1.1092 | OpenRouter ($0.06895) | **72.0%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00251 | $0.0490 | $0.1400 | OpenRouter ($0.00788) | **68.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01007 | $0.1750 | $0.6650 | Together AI ($0.03068) | **67.2%** |
| **qwen3-coder-next** | **CheaperInference** | $0.00325 | $0.0496 | $0.2480 | OpenRouter ($0.00919) | **64.6%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.04917 | $0.7504 | $3.7520 | OpenRouter ($0.13105) | **62.5%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **deepseek-v4-pro** | **CheaperInference** | $0.02413 | $0.4620 | $1.3860 | OpenRouter ($0.05927) | **59.3%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00605 | $0.0839 | $0.5033 | OpenRouter ($0.01443) | **58.1%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00434 | $0.0601 | $0.3604 | OpenRouter ($0.00986) | **56.0%** |
| **sonar** | **CheaperInference** | $0.01728 | $0.1750 | $1.7500 | OpenRouter ($0.03895) | **55.6%** |
| **glm-5.4** | **CheaperInference** | $0.03346 | $0.6292 | $1.9774 | OpenRouter ($0.07446) | **55.1%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.05526 (\$1.0233 in / \$4.0932 out) · Radar Value 39.3

### 💻 Coding · LMArena WebDev Arena
1. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00217 (\$0.0517 in / \$0.1034 out) · Radar Value 84.2
2. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
3. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00750 (\$0.1500 in / \$0.5000 out) · Radar Value 80.2
4. **hy4-flash** vía **CheaperInference** — calidad 7.9/10 · coste/tarea $0.00148 (\$0.0274 in / \$0.1102 out) · Radar Value 77.9
5. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02982 (\$0.5600 in / \$2.1700 out) · Radar Value 77.6

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash-1214** vía **OpenRouter → Morph (morph/fp8)** — **-70.4%** (ahora \$0.1600 in / \$0.0800 out)
- **deepseek-v4.1-flash-1214:batch** vía **OpenRouter → Morph (morph/fp8)** — **-70.4%** (ahora \$0.0800 in / \$0.0400 out)
- **qwen4-35b-a3b** vía **OpenRouter** — **-66.7%** (ahora \$0.0200 in / \$0.1500 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Baidu** — **-66.7%** (ahora \$0.0225 in / \$0.0900 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Doubleword (doubleword/fp8)** — **-60.0%** (ahora \$0.0700 in / \$0.1200 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Baidu (baidu/fp8)** — **-57.0%** (ahora \$0.0420 in / \$0.1695 out)
- **qwen3.8-27b** vía **OpenRouter → Doubleword (doubleword/fp8)** — **-50.0%** (ahora \$0.0900 in / \$1.1500 out)
- **deepseek-v4.1-flash-1214** vía **CheaperInference** — **-47.6%** (ahora \$0.0235 in / \$0.0940 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter** — **-40.0%** (ahora \$0.0225 in / \$0.0900 out)
- **deepseek-flash** vía **OpenRouter** — **-40.0%** (ahora \$0.0225 in / \$0.0900 out)
- **deepseek-v4-flash** vía **CheaperInference** — **-38.0%** (ahora \$0.0625 in / \$0.2500 out)
- **glm-5.4** vía **CheaperInference** — **-36.3%** (ahora \$0.6292 in / \$1.9774 out)

### Subidas

- **deepseek-v4.1-flash** vía **OpenRouter** — +160.0% (ahora \$0.1300 in / \$0.5900 out)
- **beam-1.0-501b-a23b** vía **OpenRouter** — +150.0% (ahora \$0.2600 in / \$1.0000 out)
- **inkling-2-small** vía **OpenRouter** — +57.9% (ahora \$0.3000 in / \$1.0000 out)
- **deepseek-v4-pro** vía **OpenRouter** — +52.9% (ahora \$1.3000 in / \$2.6000 out)
- **claude-fable-5.2-fast** vía **CheaperInference** — +41.4% (ahora \$15.8400 in / \$79.2000 out)
- **claude-opus-5.5-fast** vía **CheaperInference** — +41.4% (ahora \$7.9200 in / \$39.6000 out)
- **glm-5.3-flashx** vía **CheaperInference** — +41.4% (ahora \$0.3663 in / \$1.2375 out)
- **grok-4.3** vía **CheaperInference** — +41.4% (ahora \$1.2375 in / \$2.4750 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
