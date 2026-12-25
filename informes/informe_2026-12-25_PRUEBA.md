# Informe Semanal — AI Trading Challenge (CTA-003)

**Fecha de la corrida:** 2026-12-25  
**Semana:** 18  
**Resultado de esta corrida:** ⚪ Sin ordenes esta semana (0 candidatos seleccionados) - no se genero ni envio JSON.  

## Estado del modelo (ensamble)

- Fecha de entrenamiento del ensamble usado: **2026-12-12**
- Numero de modelos en el ensamble: **5**
- Hit-rate movil (ultimas 5 semanas evaluables): **5.0%**

## Guardrails

- Patrimonio total al momento de la corrida (efectivo + posiciones): **$8,811.76** (maximo historico: $10,199.86)
- Drawdown actual vs. maximo historico: **-13.6%** (umbral circuit breaker: -20.0%)
- Circuit breaker: 🟢 inactivo

## Ranking del universo evaluado esta semana

| ticker    |   precio_actual |   prob_supera_mediana |   retorno_esperado_pct |   var_pct |   cvar_pct |   incertidumbre_ensamble |
|:----------|----------------:|----------------------:|-----------------------:|----------:|-----------:|-------------------------:|
| 000660.KS |          881.57 |                 82.90 |                  16.78 |    -26.82 |     -44.27 |                     0.03 |
| QQQ       |          680.84 |                 71.70 |                   4.86 |    -38.74 |     -56.19 |                     0.03 |
| SPY       |          740.23 |                 60.70 |                   3.21 |    -40.39 |     -57.84 |                     0.03 |
| AAPL      |          345.67 |                 59.70 |                   3.35 |    -40.24 |     -57.69 |                     0.03 |
| TSM       |          348.11 |                 59.70 |                   8.50 |    -35.10 |     -52.55 |                     0.07 |
| TRGP      |          316.52 |                 50.70 |                   6.14 |    -37.45 |     -54.90 |                     0.06 |
| GDX       |           77.72 |                 48.50 |                   6.00 |    -37.59 |     -55.04 |                     0.04 |
| NEM       |          108.69 |                 46.40 |                   5.68 |    -37.92 |     -55.37 |                     0.05 |
| 005930.KS |          137.47 |                 44.30 |                   5.34 |    -38.25 |     -55.70 |                     0.07 |
| BRK-B     |          587.84 |                 40.20 |                   1.23 |    -42.37 |     -59.82 |                     0.03 |
| KO        |           94.07 |                 39.30 |                   2.02 |    -41.57 |     -59.02 |                     0.04 |
| MSFT      |          466.63 |                 34.50 |                  -0.33 |    -43.92 |     -61.37 |                     0.06 |
| XLE       |           62.08 |                 33.70 |                   1.68 |    -41.91 |     -59.36 |                     0.07 |
| NVDA      |          141.83 |                 30.90 |                   2.06 |    -41.53 |     -58.98 |                     0.10 |
| MRK       |          138.86 |                 27.70 |                  -0.08 |    -43.67 |     -61.12 |                     0.02 |
| XLV       |          181.48 |                 27.70 |                   0.77 |    -42.83 |     -60.28 |                     0.04 |

## Log de seleccion (ranking + capa de riesgo + capa cualitativa)

- ✅ **000660.KS** — BUY: rank #1, prob=82.9%
- ✅ **QQQ** — BUY: rank #2, prob=71.7%
- ✅ **SPY** — BUY: rank #3, prob=60.7%
- ✅ **AAPL** — BUY: rank #4, prob=59.7%
- ✅ **TSM** — BUY: rank #5, prob=59.7%
- ✅ **TRGP** — BUY: rank #6, prob=50.7%
- ⛔ **GDX** — DESCARTADO: cupo semanal ya lleno
- ⛔ **NEM** — DESCARTADO: cupo semanal ya lleno
- ⛔ **005930.KS** — DESCARTADO: cupo semanal ya lleno
- ⛔ **BRK-B** — DESCARTADO: cupo semanal ya lleno
- ⛔ **KO** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MSFT** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLE** — DESCARTADO: cupo semanal ya lleno
- ⛔ **NVDA** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLV** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MRK** — DESCARTADO: cupo semanal ya lleno

## Guardrail cualitativo (RAG) — noticias revisadas

- **SPY**: Error en guardrail RAG (401 Client Error: Unauthorized for url: https://openrouter.ai/api/v1/chat/completions) - aprobado por defecto (fail-open).
- **QQQ**: Error en guardrail RAG (401 Client Error: Unauthorized for url: https://openrouter.ai/api/v1/chat/completions) - aprobado por defecto (fail-open).
- **AAPL**: Error en guardrail RAG (401 Client Error: Unauthorized for url: https://openrouter.ai/api/v1/chat/completions) - aprobado por defecto (fail-open).
- **000660.KS**: Error en guardrail RAG (401 Client Error: Unauthorized for url: https://openrouter.ai/api/v1/chat/completions) - aprobado por defecto (fail-open).
- **TSM**: Error en guardrail RAG (401 Client Error: Unauthorized for url: https://openrouter.ai/api/v1/chat/completions) - aprobado por defecto (fail-open).
- **TRGP**: Error en guardrail RAG (401 Client Error: Unauthorized for url: https://openrouter.ai/api/v1/chat/completions) - aprobado por defecto (fail-open).

## Seleccion final (BUY de esta semana)

- **SPY** — precio $740.23, prob. supera mediana: 60.7%, CVaR: -57.8%
- **QQQ** — precio $680.84, prob. supera mediana: 71.7%, CVaR: -56.2%
- **AAPL** — precio $345.67, prob. supera mediana: 59.7%, CVaR: -57.7%
- **000660.KS** — precio $881.57, prob. supera mediana: 82.9%, CVaR: -44.3%
- **TSM** — precio $348.11, prob. supera mediana: 59.7%, CVaR: -52.5%
- **TRGP** — precio $316.52, prob. supera mediana: 50.7%, CVaR: -54.9%

## Capital asignado

*No se ejecuto ninguna orden esta semana.*

**Capital disponible despues de esta semana:** $1471.99

## Bloque JSON generado

*No se genero bloque JSON esta semana (0 ordenes).*
