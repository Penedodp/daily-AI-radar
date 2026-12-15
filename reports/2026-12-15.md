# Daily AI Radar — 2026-12-15

> Generado 15/12/2026 05:15 WET · **742 modelos únicos** · **1289 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **253 endpoints de 35 modelos OpenRouter monitorizados** · **80 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 80 modelos con benchmark propio, 315 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 430 |
| cheaperinference | `ok` | 377 |
| together | `ok` | 189 |
| novita | `ok` | 46 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 168 |
| openrouter_routes | `ok` | 253 |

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
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | OpenRouter | $0.02790 | $0.5000 | $2.1500 | 7.1/10 |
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
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **glm-5.2** | **CheaperInference** | $0.01206 | $0.0068 | $1.7820 | OpenRouter ($0.03611) | **66.6%** |
| **sonar** | **CheaperInference** | $0.01344 | $0.2125 | $0.9900 | OpenRouter ($0.03895) | **65.5%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **llama-4-maverick** | **CheaperInference** | $0.00654 | $0.1222 | $0.3900 | OpenRouter ($0.01795) | **63.6%** |
| **ling-3.0-flash-fin** | **CheaperInference** | $0.00141 | $0.0273 | $0.0799 | Novita AI ($0.00388) | **63.6%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **deepseek-v4.1-flash-1214** | **CheaperInference** | $0.00123 | $0.0178 | $0.0990 | OpenRouter ($0.00325) | **62.0%** |
| **deepseek-v4.1-flash-1017** | **CheaperInference** | $0.00181 | $0.0356 | $0.0990 | OpenRouter ($0.00449) | **59.7%** |
| **gemma-4-31b-it** | **CheaperInference** | $0.00373 | $0.0950 | $0.0990 | OpenRouter ($0.00912) | **59.1%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.02371 (\$0.4250 in / \$1.8275 out) · Radar Value 58.5
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02256 (\$0.4161 in / \$1.6790 out) · Radar Value 49.0
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00500 (\$0.1190 in / \$0.2380 out) · Radar Value 82.0
3. **glm-5.3-flash** vía **CheaperInference** — calidad 8.3/10 · coste/tarea $0.00161 (\$0.0352 in / \$0.0921 out) · Radar Value 81.7
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.01301 (\$0.2711 in / \$0.8128 out) · Radar Value 78.4
5. **minimax-m3.1-flash** vía **CheaperInference** — calidad 7.9/10 · coste/tarea $0.00388 (\$0.0719 in / \$0.2876 out) · Radar Value 76.1

## 🔥 Bajadas reales de precio (vs último snapshot disponible · 2026-12-13)

- **deepseek-v4.1-flash** vía **OpenRouter** — **-64.3%** (ahora \$0.0500 in / \$0.4800 out)
- **glm-5.3-flash** vía **OpenRouter** — **-43.2%** (ahora \$0.0420 in / \$0.1840 out)
- **glm-5.3-flash** vía **OpenRouter → KT** — **-37.5%** (ahora \$0.0750 in / \$0.2500 out)
- **deepseek-v4-flash** vía **OpenRouter** — **-33.3%** (ahora \$0.0600 in / \$0.1800 out)
- **deepseek-v4-pro-0813** vía **CheaperInference** — **-33.3%** (ahora \$0.3300 in / \$0.9900 out)
- **deepseek-v4-pro** vía **OpenRouter** — **-29.5%** (ahora \$0.6271 in / \$1.5910 out)
- **qwen3.5-27b** vía **CheaperInference** — **-28.0%** (ahora \$0.1782 in / \$1.4850 out)
- **gpt-5.2-pro** vía **CheaperInference** — **-23.5%** (ahora \$13.6500 in / \$109.2000 out)
- **ling-3.0-flash-fin** vía **CheaperInference** — **-23.5%** (ahora \$0.0273 in / \$0.0799 out)
- **nova-2-lite** vía **CheaperInference** — **-23.5%** (ahora \$0.1950 in / \$1.6250 out)
- **nova-pro** vía **CheaperInference** — **-23.5%** (ahora \$0.5200 in / \$2.0800 out)
- **o3-mini** vía **CheaperInference** — **-23.5%** (ahora \$0.7150 in / \$2.8600 out)

### Subidas

- **deepseek-v4.1-flash-1017-uncensored** vía **CheaperInference** — +981.3% (ahora \$0.2700 in / \$1.0800 out)
- **deepseek-flash** vía **OpenRouter** — +207.7% (ahora \$0.0800 in / \$0.1000 out)
- **deepseek-v4-pro** vía **CheaperInference** — +205.7% (ahora \$0.4818 in / \$1.2582 out)
- **deepseek-v4-flash** vía **CheaperInference** — +151.3% (ahora \$0.0693 in / \$0.1386 out)
- **glm-flash** vía **OpenRouter** — +125.8% (ahora \$0.0420 in / \$0.1840 out)
- **kimi-k3** vía **OpenRouter** — +112.0% (ahora \$0.1920 in / \$15.9000 out)
- **minimax-m3.1-flash** vía **OpenRouter** — +100.0% (ahora \$0.1500 in / \$0.6000 out)
- **minimax-m3.1-flash** vía **OpenRouter → Minimax** — +100.0% (ahora \$0.1500 in / \$0.6000 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
