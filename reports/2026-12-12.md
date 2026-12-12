# Daily AI Radar — 2026-12-12

> Generado 12/12/2026 01:34 WET · **751 modelos únicos** · **1289 rutas/precios** · **4 proveedores de precios** · **2 benchmarks activos** · **247 endpoints de 35 modelos OpenRouter monitorizados** · **82 modelos con benchmark**.

_Coste estimado a partir de un perfil de tokens fijo (ver sección de Coding: 30K entrada + 6K salida). Es una estimación, no el coste real de tu carga de trabajo._

_Cobertura de benchmark: 82 modelos con benchmark propio, 324 endpoints heredan ese score de su modelo, 0 endpoints benchmarkeados de forma específica (0 es lo esperado hoy — ver Metodología)._

_117 ruta(s) con precio `unknown` (0/0 sin señal explícita de gratis) — no entran en ningún ranking por coste._

## 📡 Fuentes

| Fuente | Estado | Registros |
|---|---|---:|
| openrouter | `ok` | 427 |
| cheaperinference | `ok` | 382 |
| together | `ok` | 194 |
| novita | `ok` | 45 |
| aider_polyglot | `ok` | 68 |
| lmarena_webdev | `ok` | 166 |
| openrouter_routes | `ok` | 247 |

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
| 💻 Coding | Aider Polyglot Leaderboard | **o3** | CheaperInference | $0.08970 | $1.6611 | $6.6446 | 7.7/10 |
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
| **kimi-k3** | **CheaperInference** | $0.02916 | $0.1901 | $3.4650 | OpenRouter ($0.11186) | **73.9%** |
| **qwen2.5-vl-72b-instruct** | **OpenRouter** | $0.03248 | $0.8000 | $1.0000 | Together AI ($0.11614) | **72.0%** |
| **gpt-oss-safeguard-20b** | **CheaperInference** | $0.00233 | $0.0455 | $0.1300 | OpenRouter ($0.00788) | **70.4%** |
| **glm-5.2** | **CheaperInference** | $0.01154 | $0.0068 | $1.7032 | OpenRouter ($0.03877) | **70.2%** |
| **deepseek-v3.1** | **CheaperInference** | $0.00935 | $0.1625 | $0.6175 | Together AI ($0.03068) | **69.5%** |
| **sonar** | **CheaperInference** | $0.01344 | $0.2125 | $0.9900 | OpenRouter ($0.03895) | **65.5%** |
| **gpt-5.6-sol** | **CheaperInference** | $0.13105 | $2.0000 | $10.0000 | OpenRouter ($0.36085) | **63.7%** |
| **gpt-oss-120b** | **CheaperInference** | $0.00195 | $0.0297 | $0.1485 | OpenRouter ($0.00530) | **63.3%** |
| **llama-4-maverick** | **CheaperInference** | $0.00663 | $0.1239 | $0.3955 | OpenRouter ($0.01795) | **63.1%** |
| **gpt-5.6-luna** | **CheaperInference** | $0.00577 | $0.0800 | $0.4800 | OpenRouter ($0.01443) | **60.0%** |
| **gpt-5.6-terra** | **CheaperInference** | $0.05777 | $0.8005 | $4.8030 | OpenRouter ($0.14434) | **60.0%** |
| **mistral-small-24b-instruct-2501** | **OpenRouter** | $0.00215 | $0.0500 | $0.0800 | Together AI ($0.00522) | **58.9%** |

## 🏆 Top 5 de pago por calidad/precio (por fuente)

### 💻 Coding · Aider Polyglot Leaderboard
1. **deepseek-r1-0528** vía **CheaperInference** — calidad 7.1/10 · coste/tarea $0.02371 (\$0.4250 in / \$1.8275 out) · Radar Value 58.5
2. **kimi-k2** vía **CheaperInference** — calidad 5.9/10 · coste/tarea $0.02008 (\$0.3705 in / \$1.4950 out) · Radar Value 49.8
3. **o3** vía **CheaperInference** — calidad 7.7/10 · coste/tarea $0.08970 (\$1.6611 in / \$6.6446 out) · Radar Value 46.1
4. **deepseek-r1** vía **CheaperInference** — calidad 5.7/10 · coste/tarea $0.04793 (\$0.8876 in / \$3.5503 out) · Radar Value 40.7

### 💻 Coding · LMArena WebDev Arena
1. **inkling-2-small** vía **OpenRouter → PrimeIntellect (primeintellect/flex)** — calidad 8.6/10 · coste/tarea $0.00375 (\$0.0750 in / \$0.2500 out) · Radar Value 82.9
2. **mimo-v2.6-flash** vía **CheaperInference** — calidad 8.6/10 · coste/tarea $0.00500 (\$0.1190 in / \$0.2380 out) · Radar Value 82.0
3. **glm-5.3-flash** vía **CheaperInference** — calidad 8.3/10 · coste/tarea $0.00150 (\$0.0345 in / \$0.0776 out) · Radar Value 81.8
4. **hy4** vía **CheaperInference** — calidad 8.8/10 · coste/tarea $0.01301 (\$0.2711 in / \$0.8128 out) · Radar Value 78.4
5. **minimax-m3.1-flash** vía **CheaperInference** — calidad 7.9/10 · coste/tarea $0.00220 (\$0.0495 in / \$0.1188 out) · Radar Value 77.3

## 🔥 Bajadas reales de precio (vs ayer)

- **glm-5.2** vía **CheaperInference** — **-98.8%** (ahora \$0.0068 in / \$1.7032 out)
- **qwen3.8-27b** vía **CheaperInference** — **-88.1%** (ahora \$0.0347 in / \$1.0395 out)
- **kimi-k3** vía **CheaperInference** — **-86.9%** (ahora \$0.1901 in / \$3.4650 out)
- **deepseek-v4-flash** vía **CheaperInference** — **-84.5%** (ahora \$0.0559 in / \$0.1117 out)
- **mistral-nemo** vía **CheaperInference** — **-82.3%** (ahora \$0.0173 in / \$0.0226 out)
- **glm-5.3** vía **CheaperInference** — **-81.7%** (ahora \$0.0690 in / \$1.1075 out)
- **qwen3-coder-30b-a3b-instruct** vía **CheaperInference** — **-74.9%** (ahora \$0.0693 in / \$0.2772 out)
- **deepseek-v4-flash-0731** vía **CheaperInference** — **-74.2%** (ahora \$0.0453 in / \$0.1386 out)
- **kimi-k3.1-pro** vía **CheaperInference** — **-72.3%** (ahora \$0.2379 in / \$4.9500 out)
- **gemma-4-26b-a4b-it** vía **CheaperInference** — **-70.3%** (ahora \$0.0317 in / \$0.1158 out)
- **minimax-m3.1-flash** vía **OpenRouter → Doubleword (doubleword/nvfp4)** — **-70.0%** (ahora \$0.0500 in / \$0.1200 out)
- **deepseek-v4-pro** vía **CheaperInference** — **-68.4%** (ahora \$0.3967 in / \$0.8131 out)

### Subidas

- **deepseek-pro** vía **OpenRouter** — +296.2% (ahora \$0.5491 in / \$1.6474 out)
- **deepseek-v4.1-flash** vía **OpenRouter** — +141.0% (ahora \$0.0500 in / \$0.4800 out)
- **deepseek-v4.1-flash** vía **OpenRouter → Baidu (baidu/fp8)** — +106.6% (ahora \$0.1029 in / \$0.4116 out)
- **gemma-4-26b-a4b-it** vía **OpenRouter** — +105.3% (ahora \$0.0675 in / \$0.2025 out)
- **inkling-2-small** vía **OpenRouter** — +100.0% (ahora \$0.3000 in / \$1.0000 out)
- **nemotron-3.5-lightning** vía **OpenRouter** — +100.0% (ahora \$0.0500 in / \$0.1600 out)
- **deepseek-v4.1-flash-1017-uncensored** vía **CheaperInference** — +98.7% (ahora \$0.0275 in / \$0.1102 out)
- **deepseek-v4.1-flash** vía **OpenRouter → Relace (relace/fast)** — +83.3% (ahora \$0.4400 in / \$1.6500 out)

## 🧪 Notas

- **Gratis** y **pago** se rankean por separado; los modelos `$0` ya no dominan el ranking de compra.
- Una diferencia entre proveedores se llama **ahorro entre rutas**, no descuento.
- **Bajada/descuento** solo se marca cuando el mismo proveedor/ruta baja frente al histórico — un cambio en el perfil de tokens nunca se cuenta como cambio de tarifa.
- Los proveedores opcionales sin API key simplemente se omiten; el workflow sigue funcionando.
- El resumen IA redacta la conclusión, pero no calcula precios ni rankings.
- La calidad de **coding** se obtiene automáticamente de dos fuentes públicas sin API key, **rankeadas siempre por separado**: **Aider Polyglot Leaderboard** (test de corrección fijo) y **LMArena WebDev Arena** (ranking Elo por voto humano, cobertura mucho más amplia y rápida para modelos recién publicados). No requiere mantenimiento manual. **Agentic/razonamiento/general** aún no tienen una fuente de benchmark automatizada igual de fiable — se añadirán cuando se identifique una.
- Un precio en `$0.0000` en las tablas siempre corresponde a `pricing_status = free`; un precio desconocido nunca se muestra como `$0.0000`, se excluye del ranking y aparece como `—` en el explorador.
