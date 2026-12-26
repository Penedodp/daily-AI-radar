# Daily AI Radar — 2026-12-26

> Generado 26/12/2026 14:56 WET · **783 modelos únicos** · **1441 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **354 endpoints de 35 modelos OpenRouter monitorizados** · **82 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 82 modelos con benchmark propio, 325 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_115 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 452 |
| cheaperinference | `ok` | 408 |
| together | `ok` | 191 |
| novita | `ok` | 43 |
| aider_polyglot | `cached_stale` | 68 |
| lmarena_webdev | `ok` | 176 |
| openrouter_routes | `ok` | 354 |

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
| **deepseek-v3.1** | **CheaperInference** | $0.01007 | $0.1750 | $0.6650 | Together AI ($0.03068) | **67.2%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00375 | $0.0520 | $0.3121 | OpenRouter ($0.00986) | **61.9%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00585 | $0.0811 | $0.4865 | OpenRouter ($0.01443) | **59.5%** |
| **qwen3-coder-next** | **CheaperInference** | $0.00375 | $0.0573 | $0.2863 | OpenRouter ($0.00919) | **59.2%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **sonar** | **CheaperInference** | $0.01728 | $0.1750 | $1.7500 | OpenRouter ($0.03895) | **55.6%** |
| **qwen3-vl-235b-a22b-instruct** | **CheaperInference** | $0.00874 | $0.1485 | $0.5939 | OpenRouter ($0.01941) | **55.0%** |
| **qwen3-coder-30b-a3b-instruct** | **CheaperInference** | $0.00405 | $0.0617 | $0.3087 | OpenRouter ($0.00883) | **54.2%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.17071 | $2.6052 | $13.0260 | OpenRouter ($0.36085) | **52.7%** |
| **qwen3.5-27b** | **CheaperInference** | $0.01258 | $0.1472 | $1.1777 | Novita AI ($0.02564) | **50.9%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **OpenRouter** — calidad 7.1/10 · coste/tarea $0.02790 (\$0.5000 in / \$2.1500 out) · Radar Value 56.9
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.03059 (\$0.5643 in / \$2.2770 out) · Radar Value 46.5
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.05609 (\$1.0387 in / \$4.1548 out) · Radar Value 39.1

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00396 (\$0.0943 in / \$0.1887 out) · Radar Value 82.8
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02982 (\$0.5600 in / \$2.1700 out) · Radar Value 77.6
5. **hy4-flash** vía **CheaperInference** — calidad 7.8/10 · coste/tarea $0.00159 (\$0.0293 in / \$0.1178 out) · Radar Value 76.8

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash** vía **OpenRouter** — **-61.5%** (ahora \$0.0500 in / \$0.2400 out)
- **qwen3-coder-next** vía **CheaperInference** — **-54.7%** (ahora \$0.0573 in / \$0.2863 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → BaseTen (baseten/us)** — **-40.8%** (ahora \$0.1925 in / \$0.7700 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → BaseTen** — **-40.8%** (ahora \$0.1925 in / \$0.7700 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → BaseTen (baseten/us)** — **-40.8%** (ahora \$0.2310 in / \$0.9240 out)
- **deepseek-v4.1-flash-1017** vía **OpenRouter → BaseTen** — **-40.8%** (ahora \$0.2310 in / \$0.9240 out)
- **beam-1.0-501b-a23b** vía **CheaperInference** — **-30.2%** (ahora \$0.0951 in / \$0.2853 out)
- **gpt-4.1-mini-fast** vía **CheaperInference** — **-29.3%** (ahora \$0.4900 in / \$1.9600 out)
- **gpt-4o-mini-fast** vía **CheaperInference** — **-29.3%** (ahora \$0.1750 in / \$0.7000 out)
- **grok-4.1-fast-non-reasoning** vía **CheaperInference** — **-29.3%** (ahora \$0.1400 in / \$0.3500 out)
- **o3-mini** vía **CheaperInference** — **-29.3%** (ahora \$0.7700 in / \$3.0800 out)
- **qwen3.5-27b** vía **CheaperInference** — **-29.3%** (ahora \$0.1472 in / \$1.1777 out)

### Subidas

- **deepseek-v4.1-flash-1214** vía **OpenRouter → Tenstorrent (tenstorrent/fp8)** — +300.0% (ahora \$0.3000 in / \$1.2000 out)
- **minimax-m3.1-flash** vía **OpenRouter** — +100.0% (ahora \$0.1500 in / \$0.6000 out)
- **minimax-m3.1-flash** vía **OpenRouter → Minimax** — +100.0% (ahora \$0.1500 in / \$0.6000 out)
- **deepseek-v4-pro-0813** vía **CheaperInference** — +57.8% (ahora \$0.6229 in / \$1.8687 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter** — +53.8% (ahora \$0.0200 in / \$0.1000 out)
- **deepseek-flash** vía **OpenRouter** — +53.8% (ahora \$0.0200 in / \$0.1000 out)
- **gpt-5.6-terra** vía **CheaperInference** — +52.2% (ahora \$1.2172 in / \$7.3032 out)
- **deepseek-v4-flash-0731** vía **CheaperInference** — +48.2% (ahora \$0.0838 in / \$0.2513 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
