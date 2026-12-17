# Daily AI Radar — 2026-12-17

> Generado 17/12/2026 15:08 WET · **753 modelos únicos** · **1375 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **319 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 316 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 432 |
| cheaperinference | `ok` | 393 |
| together | `ok` | 191 |
| novita | `ok` | 47 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 170 |
| openrouter_routes | `ok` | 319 |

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
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.12974 | $1.9800 | $9.9000 | OpenRouter ($0.36085) | **64.0%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **glm-5.2** | **CheaperInference** | $0.01324 | $0.2489 | $0.7823 | OpenRouter ($0.03611) | **63.3%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01131 | $0.1965 | $0.7467 | Together AI ($0.03068) | **63.1%** |
| **nemotron-3.5-super-vl** | **CheaperInference** | $0.00299 | $0.0612 | $0.1530 | OpenRouter ($0.00797) | **62.4%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00199 | $0.0304 | $0.1520 | OpenRouter ($0.00530) | **62.4%** |
| **gemma-4-26b-a4b-it** | **CheaperInference** | $0.00182 | $0.0309 | $0.1237 | OpenRouter ($0.00470) | **61.3%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **sonar** | **CheaperInference** | $0.01605 | $0.1625 | $1.6250 | OpenRouter ($0.03895) | **58.8%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.05674 | $0.8660 | $4.3300 | OpenRouter ($0.13105) | **56.7%** |
| **inkling-2-small** | **OpenRouter → PrimeIntellect (primeintellect/flex)** | $0.00408 | $0.0750 | $0.2500 | OpenRouter ($0.00817) | **50.0%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.02762 (\$0.4950 in / \$2.1283 out) · Radar Value 57.0
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02008 (\$0.3705 in / \$1.4950 out) · Radar Value 49.8
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00464 (\$0.1104 in / \$0.2207 out) · Radar Value 82.3
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02769 (\$0.5200 in / \$2.0150 out) · Radar Value 78.6
5. **hy4-flash** vía **CheaperInference** — calidad 7.8/10 · coste/tarea $0.00187 (\$0.0347 in / \$0.1391 out) · Radar Value 76.6

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash-1017-uncensored** vía **CheaperInference** — **-88.2%** (ahora \$0.0310 in / \$0.1241 out)
- **beam-1.0-501b-a23b** vía **OpenRouter** — **-60.0%** (ahora \$0.1250 in / \$0.4000 out)
- **qwen4-35b-a3b** vía **OpenRouter → Venice (venice/fp8)** — **-50.0%** (ahora \$0.0200 in / \$0.1500 out)
- **nemotron-3-ultra-550b-a55b** vía **OpenRouter** — **-45.5%** (ahora \$0.3000 in / \$1.2000 out)
- **glm-flash** vía **OpenRouter** — **-43.2%** (ahora \$0.0420 in / \$0.1840 out)
- **glm-5.3-flash** vía **OpenRouter** — **-43.2%** (ahora \$0.0420 in / \$0.1840 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Relace (relace/prime)** — **-42.9%** (ahora \$0.0200 in / \$0.5000 out)
- **codestral** vía **CheaperInference** — **-34.3%** (ahora \$0.1950 in / \$0.5850 out)
- **gemini-omni-flash-preview** vía **CheaperInference** — **-34.3%** (ahora \$0.9750 in / \$5.8500 out)
- **glimpse** vía **CheaperInference** — **-34.3%** (ahora \$0.3900 in / \$1.9500 out)
- **gpt-5.2-pro** vía **CheaperInference** — **-34.3%** (ahora \$13.6500 in / \$109.2000 out)
- **mistral-medium-3.5** vía **CheaperInference** — **-34.3%** (ahora \$0.9750 in / \$4.8750 out)

### Subidas

- **qwen3.8-27b** vía **OpenRouter** — +1185.7% (ahora \$0.4500 in / \$3.0000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter** — +109.1% (ahora \$0.0340 in / \$0.4600 out)
- **deepseek-flash** vía **OpenRouter** — +109.1% (ahora \$0.0340 in / \$0.4600 out)
- **gpt-5.6-luna** vía **CheaperInference** — +69.2% (ahora \$0.1380 in / \$0.8282 out)
- **glm-5.3-flash** vía **OpenRouter → BaseTen (baseten/fp8)** — +68.8% (ahora \$0.1950 in / \$0.6500 out)
- **fugu-ultra** vía **CheaperInference** — +52.3% (ahora \$4.9500 in / \$29.7000 out)
- **gemini-4-neon-fast** vía **CheaperInference** — +52.3% (ahora \$5.3460 in / \$26.7300 out)
- **gemini-omni-1.2-flash** vía **CheaperInference** — +52.3% (ahora \$1.4850 in / \$8.9100 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
