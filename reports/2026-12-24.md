# Daily AI Radar — 2026-12-24

> Generado 24/12/2026 15:44 WET · **781 modelos únicos** · **1430 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **346 endpoints de 35 modelos OpenRouter monitorizados** · **82 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 82 modelos con benchmark propio, 330 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 450 |
| cheaperinference | `ok` | 407 |
| together | `ok` | 191 |
| novita | `ok` | 43 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `cached_stale` | 175 |
| openrouter_routes | `ok` | 346 |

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
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00251 | $0.0490 | $0.1400 | OpenRouter ($0.00788) | **68.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01033 | $0.1795 | $0.6821 | Together AI ($0.03068) | **66.3%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **deepseek-v4.1-flash** | **CheaperInference** | $0.00321 | $0.0544 | $0.2178 | OpenRouter ($0.00812) | **60.5%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00577 | $0.0800 | $0.4800 | OpenRouter ($0.01443) | **60.0%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **gemma-4-31b-it** | **CheaperInference** | $0.00390 | $0.0960 | $0.1204 | OpenRouter ($0.00912) | **57.2%** |
| **sonar** | **CheaperInference** | $0.01728 | $0.1750 | $1.7500 | OpenRouter ($0.03895) | **55.6%** |
| **gemma-4-26b-a4b-it** | **CheaperInference** | $0.00184 | $0.0325 | $0.1193 | OpenRouter ($0.00392) | **52.9%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.17267 | $2.6352 | $13.1760 | OpenRouter ($0.36085) | **52.1%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.06386 | $0.9746 | $4.8730 | OpenRouter ($0.13105) | **51.3%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.03059 (\$0.5643 in / \$2.2770 out) · Radar Value 46.5
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.05103 (\$0.9450 in / \$3.7800 out) · Radar Value 40.1

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00410 (\$0.0976 in / \$0.1951 out) · Radar Value 82.7
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02982 (\$0.5600 in / \$2.1700 out) · Radar Value 77.6
5. **hy4-flash** vía **OpenRouter** — calidad 7.8/10 · coste/tarea $0.00189 (\$0.0350 in / \$0.1405 out) · Radar Value 76.6

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash-1214:tee** vía **OpenRouter** — **-61.8%** (ahora \$0.2100 in / \$1.1000 out)
- **deepseek-flash-latest:tee** vía **OpenRouter** — **-61.8%** (ahora \$0.2100 in / \$1.1000 out)
- **llama-3.1-8b-instruct** vía **OpenRouter** — **-60.0%** (ahora \$0.0200 in / \$0.0400 out)
- **gpt-5.6-terra** vía **CheaperInference** — **-59.6%** (ahora \$0.8000 in / \$4.8000 out)
- **inkling-2-mini** vía **OpenRouter** — **-58.7%** (ahora \$0.0248 in / \$0.0990 out)
- **kimi-k3.1-pro-abliterated** vía **CheaperInference** — **-52.4%** (ahora \$0.6230 in / \$3.0433 out)
- **hy4-flash** vía **OpenRouter** — **-50.0%** (ahora \$0.0350 in / \$0.1405 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Parasail (parasail/fp8)** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Ionstream** — **-50.0%** (ahora \$0.1100 in / \$0.1000 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Wafer (wafer/us)** — **-45.9%** (ahora \$0.0400 in / \$0.3000 out)
- **gemma-4-31b-it** vía **CheaperInference** — **-43.8%** (ahora \$0.0960 in / \$0.1204 out)
- **glm-4.5-air** vía **CheaperInference** — **-43.4%** (ahora \$0.1045 in / \$0.5747 out)

### Subidas

- **deepseek-v4.1-flash-1214** vía **OpenRouter → Relace (relace/prime)** — +300.0% (ahora \$0.0200 in / \$0.4000 out)
- **mimo-v2.6-pro** vía **OpenRouter → PrimaLabs (primalabs/fp8)** — +233.3% (ahora \$2.6400 in / \$5.2800 out)
- **hy4-flash** vía **OpenRouter → Featherless (featherless/fp8)** — +100.0% (ahora \$0.0390 in / \$0.1435 out)
- **hy4-flash** vía **CheaperInference** — +69.2% (ahora \$0.0366 in / \$0.1467 out)
- **qwen3.8-27b** vía **CheaperInference** — +52.4% (ahora \$0.1827 in / \$1.0965 out)
- **command-a** vía **CheaperInference** — +41.4% (ahora \$2.4750 in / \$9.9000 out)
- **deepseek-v4.1-flash-1017-fast** vía **CheaperInference** — +41.4% (ahora \$0.5940 in / \$2.3760 out)
- **deepseek-v4.1-flash-fast** vía **CheaperInference** — +41.4% (ahora \$0.5940 in / \$2.3760 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
