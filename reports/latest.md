# Daily AI Radar — 2026-12-04

> Generado 04/12/2026 17:03 WET · **751 modelos únicos** · **1273 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **222 endpoints de 35 modelos OpenRouter monitorizados** · **78 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 78 modelos con benchmark propio, 290 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 431 |
| cheaperinference | `ok` | 381 |
| together | `ok` | 197 |
| novita | `ok` | 47 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 162 |
| openrouter_routes | `ok` | 222 |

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
| **qwen3-coder-30b-a3b-instruct** | **OpenRouter** | $0.00412 | $0.0700 | $0.2800 | CheaperInference ($0.01917) | **78.5%** |
| **deepseek-v4-pro-0813** | **OpenRouter → Baidu (baidu/fp8)** | $0.00758 | $0.1452 | $0.4356 | CheaperInference ($0.02930) | **74.1%** |
| **deepseek-v4.1-flash-1017** | **OpenRouter** | $0.00198 | $0.0200 | $0.2000 | CheaperInference ($0.00738) | **73.3%** |
| **glm-5.3** | **OpenRouter** | $0.01155 | $0.0697 | $1.4000 | CheaperInference ($0.04146) | **72.1%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **mistral-nemo** | **OpenRouter** | $0.00114 | $0.0290 | $0.0300 | CheaperInference ($0.00380) | **70.1%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **qwen3-235b-a22b-2507** | **CheaperInference** | $0.00335 | $0.0569 | $0.2275 | OpenRouter ($0.00984) | **66.0%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **ling-3.0-flash-fin** | **CheaperInference** | $0.00141 | $0.0273 | $0.0799 | Novita AI ($0.00388) | **63.6%** |
| **ling-3.0-flash-sante** | **CheaperInference** | $0.00141 | $0.0273 | $0.0799 | Novita AI ($0.00388) | **63.6%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02627 (\$0.4845 in / \$1.9550 out) · Radar Value 47.8
3. **o3** vía **CheaperInference** — calidad 7.7/10 · coste/tarea $0.09180 (\$1.7000 in / \$6.8000 out) · Radar Value 45.7
4. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04738 (\$0.8775 in / \$3.5100 out) · Radar Value 40.8

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **OpenRouter → Darkbloom (darkbloom/fp4)** — calidad 8.6/10 · coste/tarea $0.00468 (\$0.1000 in / \$0.2800 out) · Radar Value 82.2
3. **glm-5.3-flash** vía **OpenRouter → Relace (relace/fp4)** — calidad 8.3/10 · coste/tarea $0.00156 (\$0.0356 in / \$0.0815 out) · Radar Value 81.7
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.01301 (\$0.2711 in / \$0.8128 out) · Radar Value 78.4
5. **minimax-m3.1-flash** vía **OpenRouter** — calidad 7.9/10 · coste/tarea $0.00405 (\$0.0750 in / \$0.3000 out) · Radar Value 76.0

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4-pro-0813** vía **OpenRouter → Baidu (baidu/fp8)** — **-89.0%** (ahora \$0.1452 in / \$0.4356 out)
- **deepseek-v4-flash-0731** vía **OpenRouter** — **-64.8%** (ahora \$0.0458 in / \$0.2700 out)
- **deepseek-pro** vía **OpenRouter** — **-52.3%** (ahora \$0.1307 in / \$4.4000 out)
- **deepseek-v4-pro-0813** vía **OpenRouter** — **-52.3%** (ahora \$0.1307 in / \$4.4000 out)
- **deepseek-v4-pro-0813** vía **OpenRouter → Relace (relace/fp4)** — **-52.3%** (ahora \$0.1307 in / \$4.4000 out)
- **minimax-m3.1-flash** vía **OpenRouter** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **minimax-m3.1-flash** vía **OpenRouter → Minimax** — **-50.0%** (ahora \$0.0750 in / \$0.3000 out)
- **deepseek-v4-pro-0813** vía **OpenRouter → Alibaba (alibaba/us-east-1)** — **-50.0%** (ahora \$0.6600 in / \$1.9800 out)
- **deepseek-v4-pro-0813** vía **OpenRouter → Alibaba** — **-48.2%** (ahora \$0.5808 in / \$1.7424 out)
- **hy3** vía **OpenRouter** — **-37.5%** (ahora \$0.0825 in / \$0.3300 out)
- **glm-4.5-air** vía **CheaperInference** — **-25.9%** (ahora \$0.1100 in / \$0.6050 out)
- **deepseek-v4.1-flash-uncensored** vía **CheaperInference** — **-23.5%** (ahora \$0.0319 in / \$0.2437 out)

### Subidas

- **kimi-k3.1-pro** vía **CheaperInference** — +1111.7% (ahora \$1.7000 in / \$8.5000 out)
- **qwen3.8-27b** vía **CheaperInference** — +680.0% (ahora \$0.3250 in / \$1.9500 out)
- **glm-5.3-flash** vía **CheaperInference** — +652.2% (ahora \$0.1275 in / \$0.4250 out)
- **deepseek-v4.1-flash** vía **CheaperInference** — +483.7% (ahora \$0.0846 in / \$0.3386 out)
- **mistral-nemo** vía **CheaperInference** — +353.5% (ahora \$0.0975 in / \$0.0975 out)
- **deepseek-v3.2** vía **CheaperInference** — +318.3% (ahora \$0.4030 in / \$1.2025 out)
- **ling-3.1-flash** vía **OpenRouter** — +300.0% (ahora \$0.3000 in / \$0.9000 out)
- **deepseek-v4-flash-0731** vía **CheaperInference** — +270.1% (ahora \$0.1320 in / \$0.3960 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
