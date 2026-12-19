# Daily AI Radar — 2026-12-19

> Generado 19/12/2026 14:15 WET · **762 modelos únicos** · **1359 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **293 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 316 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_116 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 441 |
| cheaperinference | `ok` | 394 |
| together | `ok` | 191 |
| novita | `ok` | 47 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 172 |
| openrouter_routes | `ok` | 293 |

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
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.04376 | $0.6678 | $3.3390 | OpenRouter ($0.13105) | **66.6%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **glm-5.2** | **CheaperInference** | $0.01395 | $0.2622 | $0.8241 | OpenRouter ($0.03611) | **61.4%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00382 | $0.0529 | $0.3177 | OpenRouter ($0.00986) | **61.2%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **sonar** | **CheaperInference** | $0.01605 | $0.1625 | $1.6250 | OpenRouter ($0.03895) | **58.8%** |
| **gemma-4-31b-it** | **CheaperInference** | $0.00379 | $0.0693 | $0.2332 | OpenRouter ($0.00912) | **58.5%** |
| **gpt-oss-20b** | **CheaperInference** | $0.00076 | $0.0117 | $0.0583 | OpenRouter ($0.00183) | **58.3%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00101 | $0.0163 | $0.0724 | OpenRouter ($0.00232) | **56.7%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.06591 | $0.9132 | $5.4792 | OpenRouter ($0.14434) | **54.3%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01424 | $0.2475 | $0.9405 | Together AI ($0.03068) | **53.6%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.17254 | $2.6332 | $13.1660 | OpenRouter ($0.36085) | **52.2%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02008 (\$0.3705 in / \$1.4950 out) · Radar Value 49.8
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04738 (\$0.8775 in / \$3.5100 out) · Radar Value 40.8

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00464 (\$0.1105 in / \$0.2210 out) · Radar Value 82.3
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02769 (\$0.5200 in / \$2.0150 out) · Radar Value 78.6
5. **hy4-flash** vía **OpenRouter → Fireworks (fireworks/spot)** — calidad 7.8/10 · coste/tarea $0.00189 (\$0.0350 in / \$0.1405 out) · Radar Value 76.6

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash-1214** vía **OpenRouter → Relace (relace/prime)** — **-80.0%** (ahora \$0.0200 in / \$0.1000 out)
- **qwen4-35b-a3b** vía **OpenRouter** — **-66.7%** (ahora \$0.0200 in / \$0.1500 out)
- **glm-5.3-flash** vía **OpenRouter → Ionstream (ionstream/nvfp4)** — **-60.0%** (ahora \$0.2200 in / \$0.2000 out)
- **gpt-oss-120b** vía **OpenRouter** — **-58.9%** (ahora \$0.0370 in / \$0.1700 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Cloudflare** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Krea (krea/fp8)** — **-50.0%** (ahora \$0.1000 in / \$0.4000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → PrimaLabs (primalabs/mxfp4)** — **-50.0%** (ahora \$0.1200 in / \$0.4800 out)
- **glm-flash** vía **OpenRouter** — **-43.2%** (ahora \$0.0420 in / \$0.1840 out)
- **glm-5.3-flash** vía **OpenRouter** — **-43.2%** (ahora \$0.0420 in / \$0.1840 out)
- **glm-5** vía **OpenRouter** — **-40.0%** (ahora \$0.6000 in / \$1.9200 out)
- **nemotron-3.5-lightning** vía **OpenRouter** — **-36.0%** (ahora \$0.0200 in / \$0.0960 out)
- **gemini-omni-1.2-flash** vía **CheaperInference** — **-34.3%** (ahora \$0.9750 in / \$5.8500 out)

### Subidas

- **muse-glimmer-30b** vía **OpenRouter** — +130.8% (ahora \$0.3000 in / \$1.2000 out)
- **gemma-4-31b-it** vía **OpenRouter** — +100.0% (ahora \$0.2000 in / \$0.4000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Anyscale** — +100.0% (ahora \$0.1080 in / \$0.4320 out)
- **minimax-m3.1-flash** vía **OpenRouter → Minimax** — +100.0% (ahora \$0.1500 in / \$0.6000 out)
- **gemma-4-26b-a4b-it** vía **OpenRouter** — +71.1% (ahora \$0.0563 in / \$0.1688 out)
- **qwen3.6-plus** vía **CheaperInference** — +60.7% (ahora \$0.3394 in / \$2.0364 out)
- **kimi-k2.7-code** vía **CheaperInference** — +54.2% (ahora \$0.6240 in / \$2.6272 out)
- **reka-edge** vía **CheaperInference** — +53.8% (ahora \$0.1000 in / \$0.1000 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
