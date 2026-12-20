# Daily AI Radar — 2026-12-20

> Generado 20/12/2026 14:36 WET · **746 modelos únicos** · **1340 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **298 endpoints de 35 modelos OpenRouter monitorizados** · **81 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 81 modelos con benchmark propio, 325 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_116 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 441 |
| cheaperinference | `ok` | 370 |
| together | `ok` | 191 |
| novita | `ok` | 47 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 172 |
| openrouter_routes | `ok` | 298 |

## 🆓 Mejor opción gratuita puntuada

| Uso | Fuente | Modelo | Calidad | Proveedor/ruta | $/M input | $/M output |
|---|---|---|---:|---|---:|---:|
| — | — | Ningún modelo gratuito puntuado todavía | — | — | — | — |

## 💰 Mejor relación calidad/precio (por fuente de benchmark)

| Uso | Fuente | Modelo | Proveedor/ruta | Coste estimado | $/M input | $/M output | Calidad | Radar Value** |
|---|---|---|---|---:|---:|---:|---:|---:|
| 💻 Coding | Aider Polyglot Leaderboard | **deepseek-r1-0528** | **CheaperInference** | $0.01917 | $0.3435 | $1.4770 | 7.1/10 | 60.4 |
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
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **gpt-6.2-sol-pro** | **CheaperInference** | $0.04411 | $0.6732 | $3.3660 | OpenRouter ($0.13105) | **66.3%** |
| **glm-5.2** | **CheaperInference** | $0.01258 | $0.2365 | $0.7432 | OpenRouter ($0.03611) | **65.2%** |
| **gpt-5.6-sol-pro** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **qwen3.6-35b-a3b** | **CheaperInference** | $0.00382 | $0.0529 | $0.3177 | OpenRouter ($0.00986) | **61.2%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |
| **gpt-oss-20b** | **CheaperInference** | $0.00076 | $0.0117 | $0.0583 | OpenRouter ($0.00183) | **58.3%** |
| **gemma-4-31b-it** | **CheaperInference** | $0.00399 | $0.0755 | $0.2332 | OpenRouter ($0.00912) | **56.3%** |
| **gemma-3-27b-it** | **CheaperInference** | $0.00250 | $0.0549 | $0.1097 | OpenRouter ($0.00557) | **55.1%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00657 | $0.0911 | $0.5465 | OpenRouter ($0.01443) | **54.5%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.17220 | $2.6280 | $13.1400 | OpenRouter ($0.36085) | **52.3%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00112 | $0.0161 | $0.0900 | OpenRouter ($0.00232) | **52.0%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.01917 (\$0.3435 in / \$1.4770 out) · Radar Value 60.4
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.03059 (\$0.5643 in / \$2.2770 out) · Radar Value 46.5
3. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04738 (\$0.8775 in / \$3.5100 out) · Radar Value 40.8

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00464 (\$0.1105 in / \$0.2210 out) · Radar Value 82.3
3. **glm-5.3-flash** vía **OpenRouter → Fireworks (fireworks/spot/flex)** — calidad 8.3/10 · coste/tarea $0.00187 (\$0.0375 in / \$0.1250 out) · Radar Value 81.5
4. **minimax-m4** vía **CheaperInference** — calidad 9.8/10 · coste/tarea $0.02771 (\$0.5204 in / \$2.0166 out) · Radar Value 78.6
5. **hy4-flash** vía **OpenRouter → Fireworks (fireworks/spot)** — calidad 7.8/10 · coste/tarea $0.00189 (\$0.0350 in / \$0.1405 out) · Radar Value 76.6

## 🔥 Bajadas reales de precio (vs ayer)

- **deepseek-v4.1-flash-1214** vía **OpenRouter → DigitalOcean** — **-50.0%** (ahora \$0.1500 in / \$0.6000 out)
- **glm-4.5-air** vía **CheaperInference** — **-40.7%** (ahora \$0.1100 in / \$0.6050 out)
- **mistral-5-nano** vía **CheaperInference** — **-34.4%** (ahora \$0.0288 in / \$0.0823 out)
- **ampersand-v0.1** vía **CheaperInference** — **-34.3%** (ahora \$0.6500 in / \$3.3800 out)
- **arrow-2.5** vía **CheaperInference** — **-34.3%** (ahora \$2.6000 in / \$13.0000 out)
- **deepseek-v3.1** vía **CheaperInference** — **-34.3%** (ahora \$0.1625 in / \$0.6175 out)
- **gemini-2.5-flash-lite** vía **CheaperInference** — **-34.3%** (ahora \$0.0650 in / \$0.2600 out)
- **glimpse** vía **CheaperInference** — **-34.3%** (ahora \$0.3900 in / \$1.9500 out)
- **glm-4.5v** vía **CheaperInference** — **-34.3%** (ahora \$0.3900 in / \$1.1700 out)
- **ling-3.1-flash-1019** vía **CheaperInference** — **-34.3%** (ahora \$0.1950 in / \$0.5850 out)
- **nova-micro** vía **CheaperInference** — **-34.3%** (ahora \$0.0227 in / \$0.0910 out)
- **nova-pro** vía **CheaperInference** — **-34.3%** (ahora \$0.5200 in / \$2.0800 out)

### Subidas

- **deepseek-v4.1-flash-1214** vía **OpenRouter → Morph (morph/fast)** — +238.0% (ahora \$0.9000 in / \$3.6500 out)
- **gemma-3-27b-it** vía **OpenRouter** — +181.2% (ahora \$0.0800 in / \$0.4500 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → InferenceNet (inference-net/fp8/us)** — +100.0% (ahora \$0.1400 in / \$0.2000 out)
- **deepseek-v4.1-flash-1214** vía **OpenRouter → InferenceNet (inference-net/fp8)** — +100.0% (ahora \$0.1400 in / \$0.2000 out)
- **glm-5** vía **CheaperInference** — +74.3% (ahora \$0.5751 in / \$1.8403 out)
- **glm-4.7** vía **CheaperInference** — +72.7% (ahora \$0.3904 in / \$1.4313 out)
- **e2ee-qwen-2.5-7b-p** vía **CheaperInference** — +69.0% (ahora \$0.0550 in / \$0.1430 out)
- **qwen3.5-397b-a17b** vía **CheaperInference** — +57.2% (ahora \$0.5417 in / \$3.2501 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
