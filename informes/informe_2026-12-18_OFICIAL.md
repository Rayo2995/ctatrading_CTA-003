# Informe Semanal — AI Trading Challenge (CTA-003)

**Fecha de la corrida:** 2026-12-18  
**Semana:** 17  
**Resultado de esta corrida:** ✅ Correo enviado al profesor esta semana.  

## Estado del modelo (ensamble)

- Fecha de entrenamiento del ensamble usado: **2026-12-12**
- Numero de modelos en el ensamble: **5**
- Hit-rate movil (ultimas 4 semanas evaluables): **6.2%**

## Guardrails

- Patrimonio total al momento de la corrida (efectivo + posiciones): **$8,640.96** (maximo historico: $10,199.86)
- Drawdown actual vs. maximo historico: **-15.3%** (umbral circuit breaker: -20.0%)
- Circuit breaker: 🟢 inactivo

## Ranking del universo evaluado esta semana

| ticker    |   precio_actual |   prob_supera_mediana |   retorno_esperado_pct |   var_pct |   cvar_pct |   incertidumbre_ensamble |
|:----------|----------------:|----------------------:|-----------------------:|----------:|-----------:|-------------------------:|
| 000660.KS |          904.52 |                 90.10 |                  30.00 |    -13.59 |     -31.04 |                     0.08 |
| QQQ       |          667.39 |                 71.00 |                   8.12 |    -35.47 |     -52.92 |                     0.03 |
| NVDA      |          137.77 |                 70.90 |                  30.00 |    -13.59 |     -31.04 |                     0.12 |
| SPY       |          719.14 |                 64.60 |                   4.73 |    -38.86 |     -56.31 |                     0.02 |
| AAPL      |          328.73 |                 58.20 |                   3.38 |    -40.21 |     -57.66 |                     0.02 |
| TSM       |          357.07 |                 55.00 |                  11.49 |    -32.11 |     -49.56 |                     0.12 |
| GDX       |           77.26 |                 54.40 |                   7.83 |    -35.76 |     -53.21 |                     0.06 |
| NEM       |          104.71 |                 49.60 |                   9.31 |    -34.28 |     -51.73 |                     0.07 |
| 005930.KS |          132.28 |                 49.30 |                   5.57 |    -38.03 |     -55.48 |                     0.03 |
| TRGP      |          298.92 |                 43.70 |                   4.99 |    -38.60 |     -56.05 |                     0.03 |
| XLE       |           58.69 |                 37.80 |                   3.03 |    -40.56 |     -58.01 |                     0.05 |
| MSFT      |          439.20 |                 34.50 |                   2.03 |    -41.56 |     -59.01 |                     0.06 |
| BRK-B     |          566.62 |                 34.30 |                   1.71 |    -41.89 |     -59.34 |                     0.07 |
| MRK       |          137.89 |                 32.50 |                  -0.09 |    -43.69 |     -61.14 |                     0.04 |
| KO        |           92.79 |                 28.90 |                   1.06 |    -42.53 |     -59.98 |                     0.04 |
| XLV       |          177.80 |                 27.60 |                   0.77 |    -42.82 |     -60.27 |                     0.03 |

## Log de seleccion (ranking + capa de riesgo + capa cualitativa)

- ✅ **000660.KS** — BUY: rank #1, prob=90.1%
- ✅ **QQQ** — BUY: rank #2, prob=71.0%
- ⛔ **NVDA** — DESCARTADO (capa cualitativa): [RAG/openrouter] Escándalo de smuggling de chips y posible investigación regulatoria que genera riesgo material para Nvidia
- ✅ **SPY** — BUY: rank #3, prob=64.6%
- ✅ **AAPL** — BUY: rank #4, prob=58.2%
- ✅ **TSM** — BUY: rank #5, prob=55.0%
- ✅ **GDX** — BUY: rank #6, prob=54.4%
- ⛔ **NEM** — DESCARTADO: cupo semanal ya lleno
- ⛔ **005930.KS** — DESCARTADO: cupo semanal ya lleno
- ⛔ **TRGP** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLE** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MSFT** — DESCARTADO: cupo semanal ya lleno
- ⛔ **BRK-B** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MRK** — DESCARTADO: cupo semanal ya lleno
- ⛔ **KO** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLV** — DESCARTADO: cupo semanal ya lleno

## Guardrail cualitativo (RAG) — noticias revisadas

- **SPY**: [RAG/openrouter] No se detectan noticias materiales y negativas para SPY; los movimientos reflejan volatilidad normal del mercado.
- **QQQ**: [RAG/openrouter] La volatilidad en chips y el ruido de mercado son normales y no constituyen un evento material grave que justifique el veto.
- **AAPL**: [RAG/openrouter] No hay noticias materiales negativas recientes sobre AAPL
- **NVDA**: [RAG/openrouter] Escándalo de smuggling de chips y posible investigación regulatoria que genera riesgo material para Nvidia
- **000660.KS**: [RAG/openrouter] La caída en el precio se debe a volatilidad post-resultados y debilidad en la demanda de NAND, lo cual es ruido de mercado y no un evento material grave.
- **TSM**: [RAG/openrouter] No se detectaron noticias materiales negativas recientes sobre TSM; las novedades son positivas o pertenecen a otras empresas.
- **GDX**: [RAG/openrouter] No hay noticias materiales y negativas recientes (fraude, investigación regulatoria, quiebra o escándalo) que justifiquen vetar la compra de GDX esta semana.

## Seleccion final (BUY de esta semana)

- **SPY** — precio $719.14, prob. supera mediana: 64.6%, CVaR: -56.3%
- **QQQ** — precio $667.39, prob. supera mediana: 71.0%, CVaR: -52.9%
- **AAPL** — precio $328.73, prob. supera mediana: 58.2%, CVaR: -57.7%
- **000660.KS** — precio $904.52, prob. supera mediana: 90.1%, CVaR: -31.0%
- **TSM** — precio $357.07, prob. supera mediana: 55.0%, CVaR: -49.6%
- **GDX** — precio $77.26, prob. supera mediana: 54.4%, CVaR: -53.2%

## Capital asignado

| ticker   |   precio_actual |   cantidad |   costo_real |
|:---------|----------------:|-----------:|-------------:|
| GDX      |           77.26 |          1 |        77.26 |

**Capital total usado esta semana:** $77.26

**Capital disponible despues de esta semana:** $1471.99

## Bloque JSON generado

✅ Validacion local OK.

```json
{
  "version": 1,
  "orders": [
    {
      "action": "BUY",
      "symbol": "GDX",
      "quantity": 1,
      "type": "MARKET",
      "stop_loss": 77.11
    }
  ]
}
```
