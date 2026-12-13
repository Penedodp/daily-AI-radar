# Daily AI Radar — 2026-12-13

> Generado 13/12/2026 23:50 WET · **745 modelos únicos** · **1325 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **288 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 318 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 427 |
| cheaperinference | `ok` | 377 |
| together | `ok` | 194 |
| novita | `ok` | 45 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 166 |
| openrouter_routes | `ok` | 288 |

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
| 💻 Coding | Aider Polyglot Leaderboard | **o3** | CheaperInference | $0.07020 | $1.3000 | $5.2000 | 7.7/10 |
| 💻 Coding | LMArena WebDev Arena | **minimax-m4** | OpenRouter | $0.04260 | $0.8000 | $3.1000 | 9.8/10 |

_Próximamente: 🤖 Agentic coding · 🧠 Razonamiento · ⚡ General (sin benchmark automatizado todavía)._

\* *Aider Polyglot Leaderboard (pass-rate de un test de corrección fijo) y LMArena WebDev Arena (rating Elo por voto humano) son benchmarks distintos, escalados a 0–10 cada uno por separado. **Nunca se ordenan entre sí como si fueran la misma escala** — cada tabla indica la fuente exacta junto al dato, no solo al pasar el ratón por encima. Emparejados automáticamente por nombre de modelo; sin match fiable, el modelo queda sin puntuar en vez de estimarse.*

\*\* *Radar Value es un índice propio (no un benchmark) que combina calidad medida y coste estimado: `calidad × 10 / sqrt(1 + coste_tarea / 0.05)`. El ancla de 0.05 USD/tarea es el punto en el que empieza a penalizar el coste; es configurable en `config.json`.*

## 🔀 Mismo modelo, proveedor/ruta más barata

| Modelo | Más barato | Coste perfil | $/M input | $/M output | Siguiente | Ahorro vs siguiente |
|---|---|---:|---:|---:|---|---:|
| **qwen-mt-plus** | **Novita AI** | $0.01352 | $0.2590 | $0.7750 | CheaperInference ($0.08348) | **83.8%** |
| **ling-3.1-flash** | **CheaperInference** | $0.00333 | $0.0638 | $0.1913 | OpenRouter ($0.01567) | **78.8%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.08518 | $1.3000 | $6.5000 | OpenRouter ($0.36085) | **76.4%** |
| **deepseek-v4-pro** | **CheaperInference** | $0.00938 | $0.2058 | $0.4116 | OpenRouter ($0.03876) | **75.8%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **kimi-k3** | **CheaperInference** | $0.02916 | $0.1901 | $3.4650 | OpenRouter ($0.09829) | **70.3%** |
| **glm-5.2** | **CheaperInference** | $0.01084 | $0.0068 | $1.5987 | OpenRouter ($0.03611) | **70.0%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **sonar** | **CheaperInference** | $0.01344 | $0.2125 | $0.9900 | OpenRouter ($0.03895) | **65.5%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **llama-4-maverick** | **CheaperInference** | $0.00654 | $0.1222 | $0.3900 | OpenRouter ($0.01795) | **63.6%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **deepseek-v4-flash** | **CheaperInference** | $0.00126 | $0.0276 | $0.0552 | OpenRouter ($0.00327) | **61.6%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00577 | $0.0800 | $0.4800 | OpenRouter ($0.01443) | **60.0%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.02371 (\$0.4250 in / \$1.8275 out) · Radar Value 58.5
2. **o3** vía **CheaperInference** — calidad 7.7/10 · coste/tarea $0.07020 (\$1.3000 in / \$5.2000 out) · Radar Value 49.7
3. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02627 (\$0.4845 in / \$1.9550 out) · Radar Value 47.8
4. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00499 (\$0.1187 in / \$0.2375 out) · Radar Value 82.0
3. **glm-5.3-flash** vía **CheaperInference** — calidad 8.3/10 · coste/tarea $0.00152 (\$0.0345 in / \$0.0807 out) · Radar Value 81.8
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.01301 (\$0.2711 in / \$0.8128 out) · Radar Value 78.4
5. **minimax-m3.1-flash** vía **CheaperInference** — calidad 7.9/10 · coste/tarea $0.00387 (\$0.0716 in / \$0.2864 out) · Radar Value 76.1

## 🔥 Bajadas reales de precio (vs ayer)

- **gemma-4-31b-it** vía **CheaperInference** — **-66.2%** (ahora \$0.0950 in / \$0.0990 out)
- **nemotron-3.5-lightning** vía **OpenRouter** — **-60.0%** (ahora \$0.0200 in / \$0.0900 out)
- **deepseek-v4.1-flash-1017** vía **CheaperInference** — **-60.0%** (ahora \$0.0257 in / \$0.0990 out)
- **nemotron-3.5-lightning** vía **OpenRouter → ModelRun (modelrun/fp4)** — **-60.0%** (ahora \$0.0200 in / \$0.0900 out)
- **muse-glimmer-30b** vía **OpenRouter** — **-56.7%** (ahora \$0.1300 in / \$0.9000 out)
- **qwen3-vl-235b-a22b-instruct** vía **OpenRouter** — **-53.7%** (ahora \$0.2000 in / \$0.8800 out)
- **deepseek-v4.1-flash** vía **OpenRouter → Baidu (baidu/fp8)** — **-51.6%** (ahora \$0.0498 in / \$0.1992 out)
- **deepseek-v4-flash** vía **CheaperInference** — **-50.6%** (ahora \$0.0276 in / \$0.0552 out)
- **minimax-m3.1-flash** vía **OpenRouter** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **minimax-m3.1-flash** vía **OpenRouter → Minimax** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **deepseek-v4.1-flash** vía **OpenRouter → Alibaba** — **-50.0%** (ahora \$0.0900 in / \$0.3600 out)
- **deepseek-v4-flash-0731** vía **OpenRouter → Alibaba** — **-50.0%** (ahora \$0.1760 in / \$0.5280 out)

### Subidas

- **glm-5.2** vía **OpenRouter** — +8757.1% (ahora \$0.6200 in / \$2.4200 out)
- **kimi-k3** vía **OpenRouter** — +681.2% (ahora \$1.5000 in / \$7.5000 out)
- **minimax-m3.1-flash** vía **OpenRouter → Doubleword (doubleword/nvfp4)** — +333.3% (ahora \$0.1200 in / \$0.5200 out)
- **deepseek-v4.1-flash** vía **OpenRouter** — +180.0% (ahora \$0.1400 in / \$0.4200 out)
- **minimax-m3.1-flash** vía **CheaperInference** — +141.1% (ahora \$0.0716 in / \$0.2864 out)
- **deepseek-v4-pro** vía **OpenRouter** — +122.1% (ahora \$0.8900 in / \$1.5069 out)
- **glm-4.7** vía **OpenRouter** — +50.0% (ahora \$0.6000 in / \$2.2000 out)
- **qwen3.5-27b** vía **CheaperInference** — +38.9% (ahora \$0.2475 in / \$1.9800 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
