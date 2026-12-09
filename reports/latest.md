# Daily AI Radar — 2026-12-09

> Generado 09/12/2026 23:29 WET · **752 modelos únicos** · **1248 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **200 endpoints de 35 modelos OpenRouter monitorizados** · **80 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 80 modelos con benchmark propio, 329 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 432 |
| cheaperinference | `ok` | 382 |
| together | `ok` | 193 |
| novita | `ok` | 46 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 165 |
| openrouter_routes | `ok` | 200 |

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
| 💻 Coding | Aider Polyglot Leaderboard | **o3** | OpenRouter | $0.10800 | $2.0000 | $8.0000 | 7.7/10 |
| 💻 Coding | LMArena WebDev Arena | **qwen3.8-max-0902** | OpenRouter | $0.09600 | $2.0000 | $6.0000 | 9.0/10 |

_Próximamente: 🤖 Agentic coding · 🧠 Razonamiento · ⚡ General (sin benchmark automatizado todavía)._

\* *Aider Polyglot Leaderboard (pass-rate de un test de corrección fijo) y LMArena WebDev Arena (rating Elo por voto humano) son benchmarks distintos, escalados a 0–10 cada uno por separado. **Nunca se ordenan entre sí como si fueran la misma escala** — cada tabla indica la fuente exacta junto al dato, no solo al pasar el ratón por encima. Emparejados automáticamente por nombre de modelo; sin match fiable, el modelo queda sin puntuar en vez de estimarse.*

\*\* *Radar Value es un índice propio (no un benchmark) que combina calidad medida y coste estimado: `calidad × 10 / sqrt(1 + coste_tarea / 0.05)`. El ancla de 0.05 USD/tarea es el punto en el que empieza a penalizar el coste; es configurable en `config.json`.*

## 🔀 Mismo modelo, proveedor/ruta más barata

| Modelo | Más barato | Coste perfil | $/M input | $/M output | Siguiente | Ahorro vs siguiente |
|---|---|---:|---:|---:|---|---:|
| **qwen-mt-plus** | **Novita AI** | $0.01352 | $0.2590 | $0.7750 | CheaperInference ($0.08348) | **83.8%** |
| **ling-3.1-flash** | **CheaperInference** | $0.00333 | $0.0638 | $0.1913 | OpenRouter ($0.01567) | **78.8%** |
| **deepseek-r1-0528** | **OpenRouter** | $0.03044 | $0.5000 | $2.1500 | Together AI ($0.14341) | **78.8%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **mistral-nemo** | **OpenRouter** | $0.00114 | $0.0290 | $0.0300 | CheaperInference ($0.00380) | **70.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **llama-4-maverick** | **CheaperInference** | $0.00663 | $0.1239 | $0.3955 | OpenRouter ($0.01795) | **63.1%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00596 | $0.0826 | $0.4953 | OpenRouter ($0.01443) | **58.7%** |
| **hy4-flash** | **CheaperInference** | $0.00176 | $0.0297 | $0.1194 | OpenRouter ($0.00413) | **57.5%** |
| **gemma-4-26b-a4b-it** | **OpenRouter** | $0.00252 | $0.0445 | $0.1633 | CheaperInference ($0.00574) | **56.0%** |
| **glm-5.3** | **OpenRouter** | $0.01155 | $0.0697 | $1.4000 | CheaperInference ($0.02606) | **55.7%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02627 (\$0.4845 in / \$1.9550 out) · Radar Value 47.8
3. **o3** vía **CheaperInference** — calidad 7.7/10 · coste/tarea $0.08970 (\$1.6611 in / \$6.6446 out) · Radar Value 46.1
4. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **OpenRouter → Darkbloom (darkbloom/fp4)** — calidad 8.6/10 · coste/tarea $0.00466 (\$0.1000 in / \$0.2772 out) · Radar Value 82.3
3. **glm-5.3-flash** vía **OpenRouter → Relace (relace/fp4)** — calidad 8.3/10 · coste/tarea $0.00154 (\$0.0356 in / \$0.0784 out) · Radar Value 81.8
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.00901 (\$0.1877 in / \$0.5627 out) · Radar Value 81.0
5. **minimax-m3.1-flash** vía **OpenRouter** — calidad 7.9/10 · coste/tarea $0.00405 (\$0.0750 in / \$0.3000 out) · Radar Value 76.0

## 🔥 Bajadas reales de precio (vs ayer)

- **qwen4-35b-a3b** vía **OpenRouter** — **-60.0%** (ahora \$0.0240 in / \$0.1440 out)
- **gemma-4-31b-it** vía **OpenRouter** — **-50.0%** (ahora \$0.1000 in / \$0.3400 out)
- **gemma-4-26b-a4b-it** vía **OpenRouter** — **-41.8%** (ahora \$0.0445 in / \$0.1633 out)
- **nemotron-3-ultra-550b-a55b** vía **OpenRouter** — **-40.0%** (ahora \$0.3000 in / \$1.2000 out)
- **qwen3-235b-a22b-2507** vía **OpenRouter** — **-35.7%** (ahora \$0.0900 in / \$0.5500 out)
- **deepseek-v4-flash-0731** vía **OpenRouter** — **-33.3%** (ahora \$0.0600 in / \$0.1800 out)
- **deepseek-v3.2-thinking** vía **CheaperInference** — **-23.5%** (ahora \$0.1820 in / \$0.2730 out)
- **gemini-2.5-pro** vía **CheaperInference** — **-23.5%** (ahora \$0.8125 in / \$6.5000 out)
- **hy4-preview** vía **CheaperInference** — **-23.5%** (ahora \$0.5421 in / \$1.6257 out)
- **kimi-k3.1-pro-highspeed** vía **CheaperInference** — **-23.5%** (ahora \$2.6000 in / \$13.0000 out)
- **lfm2.5-24b-a2b** vía **CheaperInference** — **-23.5%** (ahora \$0.0325 in / \$0.4550 out)
- **gemini-4-carbon** vía **CheaperInference** — **-23.3%** (ahora \$2.6000 in / \$13.0000 out)

### Subidas

- **deepseek-v4.1-flash** vía **OpenRouter** — +140.0% (ahora \$0.1200 in / \$0.4800 out)
- **qwen3-coder-30b-a3b-instruct** vía **OpenRouter** — +114.3% (ahora \$0.1500 in / \$0.6000 out)
- **gemma-3-4b-it** vía **OpenRouter** — +100.0% (ahora \$0.0500 in / \$0.1000 out)
- **glm-5.3-flash** vía **OpenRouter → Particle AI (particle-ai/nvfp4/fast)** — +45.5% (ahora \$0.4000 in / \$1.3000 out)
- **glm-5.1** vía **CheaperInference** — +38.3% (ahora \$0.8367 in / \$3.1566 out)
- **glm-4.5** vía **CheaperInference** — +38.2% (ahora \$0.4560 in / \$1.6719 out)
- **codestral** vía **CheaperInference** — +30.8% (ahora \$0.2550 in / \$0.7650 out)
- **kimi-k2** vía **CheaperInference** — +30.8% (ahora \$0.4845 in / \$1.9550 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
