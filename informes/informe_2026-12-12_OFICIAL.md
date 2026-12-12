# Informe Semanal — AI Trading Challenge (CTA-003)

**Fecha de la corrida:** 2026-12-12  
**Semana:** 16  
**Resultado de esta corrida:** ✅ Correo enviado al profesor esta semana.  

## Estado del modelo (ensamble)

- Fecha de entrenamiento del ensamble usado: **2026-12-12**
- Numero de modelos en el ensamble: **5**
- Hit-rate movil (ultimas 4 semanas evaluables): **6.2%**

## Guardrails

- Patrimonio total al momento de la corrida (efectivo + posiciones): **$8,591.80** (maximo historico: $10,199.86)
- Drawdown actual vs. maximo historico: **-15.8%** (umbral circuit breaker: -20.0%)
- Circuit breaker: 🟢 inactivo

## Ranking del universo evaluado esta semana

| ticker    |   precio_actual |   prob_supera_mediana |   retorno_esperado_pct |   var_pct |   cvar_pct |   incertidumbre_ensamble |
|:----------|----------------:|----------------------:|-----------------------:|----------:|-----------:|-------------------------:|
| 000660.KS |          878.64 |                 92.10 |                  30.00 |    -13.59 |     -31.04 |                     0.07 |
| QQQ       |          640.57 |                 77.60 |                   6.92 |    -36.67 |     -54.12 |                     0.04 |
| NVDA      |          127.53 |                 75.50 |                  30.00 |    -13.59 |     -31.04 |                     0.11 |
| SPY       |          705.29 |                 70.60 |                   4.25 |    -39.34 |     -56.79 |                     0.04 |
| TSM       |          330.97 |                 60.70 |                   9.69 |    -33.90 |     -51.35 |                     0.08 |
| GDX       |           78.86 |                 60.00 |                   8.43 |    -35.16 |     -52.61 |                     0.07 |
| AAPL      |          338.65 |                 56.60 |                   1.96 |    -41.64 |     -59.09 |                     0.02 |
| 005930.KS |          132.66 |                 51.90 |                   7.35 |    -36.25 |     -53.70 |                     0.05 |
| NEM       |          108.16 |                 50.10 |                   8.55 |    -35.05 |     -52.50 |                     0.04 |
| XLE       |           58.82 |                 45.30 |                   3.73 |    -39.87 |     -57.32 |                     0.06 |
| TRGP      |          290.82 |                 43.20 |                   4.62 |    -38.97 |     -56.42 |                     0.06 |
| BRK-B     |          560.72 |                 42.50 |                   1.72 |    -41.87 |     -59.32 |                     0.04 |
| MSFT      |          439.91 |                 41.60 |                   2.81 |    -40.78 |     -58.23 |                     0.07 |
| KO        |           94.18 |                 37.00 |                   1.97 |    -41.62 |     -59.07 |                     0.03 |
| MRK       |          139.17 |                 33.40 |                  -0.54 |    -44.14 |     -61.59 |                     0.04 |
| XLV       |          179.46 |                 28.10 |                   0.76 |    -42.84 |     -60.29 |                     0.04 |

## Log de seleccion (ranking + capa de riesgo + capa cualitativa)

- ✅ **000660.KS** — BUY: rank #1, prob=92.1%
- ✅ **QQQ** — BUY: rank #2, prob=77.6%
- ✅ **NVDA** — BUY: rank #3, prob=75.5%
- ✅ **SPY** — BUY: rank #4, prob=70.6%
- ✅ **TSM** — BUY: rank #5, prob=60.7%
- ✅ **GDX** — BUY: rank #6, prob=60.0%
- ⛔ **AAPL** — DESCARTADO: cupo semanal ya lleno
- ⛔ **005930.KS** — DESCARTADO: cupo semanal ya lleno
- ⛔ **NEM** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLE** — DESCARTADO: cupo semanal ya lleno
- ⛔ **TRGP** — DESCARTADO: cupo semanal ya lleno
- ⛔ **BRK-B** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MSFT** — DESCARTADO: cupo semanal ya lleno
- ⛔ **KO** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MRK** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLV** — DESCARTADO: cupo semanal ya lleno

## Guardrail cualitativo (RAG) — noticias revisadas

- **SPY**: Error en guardrail RAG (el modelo nvidia/nemotron-3.5-super-vl:free devolvio respuesta vacia (finish_reason=length)) - aprobado por defecto (fail-open).
- **QQQ**: [RAG/openrouter] No hay noticias materiales y negativas recientes (fraude, investigacion regulatoria grave, quiebra o escandalo sistemico) que afecten a QQQ; solo se observan volatilidad de mercado, opiniones de analistas y movimientos de componentes individuales.
- **NVDA**: [RAG/openrouter] No hay noticias materiales negativas recientes (fraude, investigacion regulatoria grave, quiebra, escandalo, retiro masivo o salida abrupta de ejecutivo clave); solo volatilidad de precio, testimonios rutinarios en el Congreso y debilidad sectorial de IA.
- **000660.KS**: [RAG/openrouter] Sin noticias materiales negativas graves; solo volatilidad de mercado y opiniones de analistas
- **TSM**: [RAG/openrouter] No hay noticias materiales negativas graves sobre TSMC; la caída del precio acompañó un salto de ingresos del 63.5% interanual.
- **GDX**: [RAG/openrouter] No se detectaron noticias materiales negativas (fraude, investigaciones regulatorias, quiebra o escandalos) en los ultimos 7 dias; solo hay comentarios generales, comparativas de ETFs y ruido de mercado.

## Seleccion final (BUY de esta semana)

- **SPY** — precio $705.29, prob. supera mediana: 70.6%, CVaR: -56.8%
- **QQQ** — precio $640.57, prob. supera mediana: 77.6%, CVaR: -54.1%
- **NVDA** — precio $127.53, prob. supera mediana: 75.5%, CVaR: -31.0%
- **000660.KS** — precio $878.64, prob. supera mediana: 92.1%, CVaR: -31.0%
- **TSM** — precio $330.97, prob. supera mediana: 60.7%, CVaR: -51.4%
- **GDX** — precio $78.86, prob. supera mediana: 60.0%, CVaR: -52.6%

## Capital asignado

| ticker   |   precio_actual |   cantidad |   costo_real |
|:---------|----------------:|-----------:|-------------:|
| NVDA     |          127.53 |          1 |       127.53 |
| GDX      |           78.86 |          1 |        78.86 |

**Capital total usado esta semana:** $206.39

**Capital disponible despues de esta semana:** $1549.25

## Bloque JSON generado

✅ Validacion local OK.

```json
{
  "version": 1,
  "orders": [
    {
      "action": "BUY",
      "symbol": "NVDA",
      "quantity": 1,
      "type": "MARKET",
      "stop_loss": 127.27
    },
    {
      "action": "BUY",
      "symbol": "GDX",
      "quantity": 1,
      "type": "MARKET",
      "stop_loss": 78.7
    }
  ]
}
```
