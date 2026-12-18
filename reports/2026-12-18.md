# Daily AI Radar — 2026-12-18

> Generado 18/12/2026 15:04 WET · **752 modelos únicos** · **1344 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **286 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 326 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 434 |
| cheaperinference | `ok` | 392 |
| together | `ok` | 192 |
| novita | `ok` | 47 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 170 |
| openrouter_routes | `ok` | 286 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **CheaperInference** | $0.01926 | $0.3452 | $1.4844 | 7.1/10 | 60.3 |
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
| **gpt-oss-120b** | **CheaperInference** | $0.00082 | $0.0131 | $0.0600 | OpenRouter ($0.00530) | **84.5%** |
| **qwen-mt-plus** | **Novita AI** | $0.01352 | $0.2590 | $0.7750 | CheaperInference ($0.08348) | **83.8%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **glm-5** | **CheaperInference** | $0.01768 | $0.3300 | $1.0560 | OpenRouter ($0.05356) | **67.0%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00359 | $0.0498 | $0.2988 | OpenRouter ($0.00986) | **63.5%** |
| **gpt-oss-20b** | **CheaperInference** | $0.00072 | $0.0111 | $0.0553 | OpenRouter ($0.00183) | **60.5%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05774 | $0.8000 | $4.8000 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00599 | $0.0830 | $0.4980 | OpenRouter ($0.01443) | **58.5%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.05667 | $0.8648 | $4.3240 | OpenRouter ($0.13105) | **56.8%** |
| **glm-4.7** | **CheaperInference** | $0.01281 | $0.2260 | $0.8287 | Together AI ($0.02782) | **54.0%** |
| **deepseek-v3.1** | **CheaperInference** | $0.01424 | $0.2475 | $0.9405 | Together AI ($0.03068) | **53.6%** |
| **glm-5.2** | **CheaperInference** | $0.01679 | $0.3157 | $0.9922 | OpenRouter ($0.03611) | **53.5%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.01926 (\$0.3452 in / \$1.4844 out) · Radar Value 60.3
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02008 (\$0.3705 in / \$1.4950 out) · Radar Value 49.8
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00464 (\$0.1105 in / \$0.2210 out) · Radar Value 82.3
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.01301 (\$0.2711 in / \$0.8128 out) · Radar Value 78.4
5. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02864 (\$0.5378 in / \$2.0841 out) · Radar Value 78.1

## 🔥 Bajadas reales de precio (vs ayer)

- **qwen3.8-27b** vía **OpenRouter** — **-91.1%** (ahora \$0.0400 in / \$1.3500 out)
- **inkling-2-mini** vía **OpenRouter** — **-67.0%** (ahora \$0.0248 in / \$0.0990 out)
- **gemma-4-26b-a4b-it** vía **OpenRouter** — **-63.5%** (ahora \$0.0329 in / \$0.1206 out)
- **gemma-3-27b-it** vía **CheaperInference** — **-62.4%** (ahora \$0.0520 in / \$0.1040 out)
- **gpt-oss-120b** vía **CheaperInference** — **-60.5%** (ahora \$0.0131 in / \$0.0600 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Doubleword (doubleword/us/fast)** — **-56.2%** (ahora \$0.3500 in / \$1.4000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Doubleword (doubleword/fast)** — **-56.2%** (ahora \$0.3500 in / \$1.4000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Morph (morph/fast)** — **-55.0%** (ahora \$0.2700 in / \$1.0800 out)
- **gemma-4-31b-it** vía **OpenRouter** — **-50.0%** (ahora \$0.1000 in / \$0.3400 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → CoreWeave (coreweave/fp8)** — **-50.0%** (ahora \$0.3000 in / \$0.6000 out)
- **qwen3.8-27b** vía **OpenRouter → CoreWeave (coreweave/fp8)** — **-50.0%** (ahora \$0.2000 in / \$1.2500 out)
- **glm-5** vía **CheaperInference** — **-44.4%** (ahora \$0.3300 in / \$1.0560 out)

### Subidas

- **deepseek-v4.1-flash-1017-uncensored** vía **CheaperInference** — +731.8% (ahora \$0.2581 in / \$1.0323 out)
- **llama-3.1-8b** vía **CheaperInference** — +693.3% (ahora \$0.1796 in / \$0.2178 out)
- **deepseek-v4.1-flash-uncensored** vía **CheaperInference** — +501.0% (ahora \$0.2916 in / \$1.1662 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → Chutes (chutes/fp8)** — +214.3% (ahora \$0.5500 in / \$1.4000 out)
- **qwen4-35b-a3b** vía **OpenRouter** — +200.0% (ahora \$0.0600 in / \$0.3600 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → Baidu (baidu/fp8)** — +186.5% (ahora \$0.2800 in / \$1.1300 out)
- **llama-3.3-70b** vía **CheaperInference** — +157.6% (ahora \$0.0990 in / \$0.3168 out)
- **inkling-2-mini:tee** vía **OpenRouter** — +149.0% (ahora \$0.0600 in / \$0.2400 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
