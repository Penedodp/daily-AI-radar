# Daily AI Radar — 2026-12-11

> Generado 11/12/2026 01:36 WET · **760 modelos únicos** · **1292 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **232 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 327 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 431 |
| cheaperinference | `ok` | 394 |
| together | `ok` | 194 |
| novita | `ok` | 46 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 165 |
| openrouter_routes | `ok` | 232 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **CheaperInference** | $0.02371 | $0.4250 | $1.8275 | 7.1/10 | 58.5 |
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
| **ling-3.1-flash** | **CheaperInference** | $0.00286 | $0.0548 | $0.1643 | OpenRouter ($0.01567) | **81.8%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.08518 | $1.3000 | $6.5000 | OpenRouter ($0.36085) | **76.4%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **mistral-nemo** | **OpenRouter** | $0.00114 | $0.0290 | $0.0300 | CheaperInference ($0.00380) | **70.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **deepseek-v4-flash** | **OpenRouter** | $0.00327 | $0.0458 | $0.2700 | CheaperInference ($0.01060) | **69.1%** |
| **gemma-4-26b-a4b-it** | **OpenRouter** | $0.00186 | $0.0329 | $0.1206 | CheaperInference ($0.00574) | **67.5%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **llama-4-maverick** | **CheaperInference** | $0.00663 | $0.1239 | $0.3955 | OpenRouter ($0.01795) | **63.1%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00577 | $0.0800 | $0.4800 | OpenRouter ($0.01443) | **60.0%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05777 | $0.8005 | $4.8030 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **hy4-flash** | **CheaperInference** | $0.00176 | $0.0297 | $0.1194 | OpenRouter ($0.00413) | **57.5%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.02371 (\$0.4250 in / \$1.8275 out) · Radar Value 58.5
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02627 (\$0.4845 in / \$1.9550 out) · Radar Value 47.8
3. **o3** vía **CheaperInference** — calidad 7.7/10 · coste/tarea $0.08970 (\$1.6611 in / \$6.6446 out) · Radar Value 46.1
4. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00500 (\$0.1190 in / \$0.2380 out) · Radar Value 82.0
3. **glm-5.3-flash** vía **OpenRouter → Relace (relace/fp4)** — calidad 8.3/10 · coste/tarea $0.00154 (\$0.0356 in / \$0.0784 out) · Radar Value 81.8
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.01301 (\$0.2711 in / \$0.8128 out) · Radar Value 78.4
5. **minimax-m3.1-flash** vía **CheaperInference** — calidad 7.9/10 · coste/tarea $0.00402 (\$0.0744 in / \$0.2977 out) · Radar Value 76.0

## 🔥 Bajadas reales de precio (vs último snapshot disponible · 2026-12-09)

- **deepseek-pro** vía **OpenRouter** — **-90.5%** (ahora \$0.1386 in / \$0.4158 out)
- **qwen3.6-35b-a3b** vía **CheaperInference** — **-67.4%** (ahora \$0.0794 in / \$0.4761 out)
- **deepseek-v4.1-flash** vía **OpenRouter** — **-58.5%** (ahora \$0.0498 in / \$0.1992 out)
- **nemotron-3.5-lightning** vía **OpenRouter** — **-58.3%** (ahora \$0.0250 in / \$0.1000 out)
- **glm-4.7** vía **CheaperInference** — **-58.0%** (ahora \$0.2542 in / \$0.9591 out)
- **glm-4.7-flash** vía **CheaperInference** — **-55.4%** (ahora \$0.0377 in / \$0.1594 out)
- **nemotron-3.5-lightning** vía **CheaperInference** — **-53.7%** (ahora \$0.0320 in / \$0.0799 out)
- **nvidia-nemotron-3.5-lightning-30b-a3b** vía **CheaperInference** — **-50.8%** (ahora \$0.0320 in / \$0.0799 out)
- **hy4** vía **OpenRouter** — **-50.0%** (ahora \$0.4170 in / \$1.2505 out)
- **deepseek-v4-flash-0731** vía **OpenRouter → Relace (relace/fp4)** — **-50.0%** (ahora \$0.1400 in / \$0.1400 out)
- **glm-5.2** vía **CheaperInference** — **-42.7%** (ahora \$0.5604 in / \$1.8412 out)
- **aion-3.0** vía **CheaperInference** — **-35.3%** (ahora \$1.6500 in / \$3.3000 out)

### Subidas

- **deepseek-v4-pro-0813** vía **OpenRouter** — +325.0% (ahora \$0.5500 in / \$2.0000 out)
- **deepseek-v4-pro-0813** vía **CheaperInference** — +180.6% (ahora \$0.9372 in / \$2.8116 out)
- **mimo-v2.6-flash** vía **OpenRouter → Makora (makora/fp8)** — +114.3% (ahora \$0.3000 in / \$0.2700 out)
- **minimax-m3.1-flash** vía **OpenRouter** — +100.0% (ahora \$0.1500 in / \$0.6000 out)
- **gemma-4-31b-it** vía **OpenRouter** — +100.0% (ahora \$0.2000 in / \$0.4000 out)
- **deepseek-v4-flash** vía **CheaperInference** — +100.0% (ahora \$0.1800 in / \$0.7200 out)
- **deepseek-v4-pro** vía **CheaperInference** — +100.0% (ahora \$0.8580 in / \$2.5740 out)
- **minimax-m3.1-flash** vía **OpenRouter → Minimax** — +100.0% (ahora \$0.1500 in / \$0.6000 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
