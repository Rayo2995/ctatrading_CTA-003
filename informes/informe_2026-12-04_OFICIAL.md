# Informe Semanal — AI Trading Challenge (CTA-003)

**Fecha de la corrida:** 2026-12-04  
**Semana:** 15  
**Resultado de esta corrida:** ✅ Correo enviado al profesor esta semana.  

## Estado del modelo (ensamble)

- Fecha de entrenamiento del ensamble usado: **2026-11-20**
- Numero de modelos en el ensamble: **5**
- Hit-rate movil (ultimas 3 semanas evaluables): **8.3%**

## Guardrails

- Patrimonio total al momento de la corrida (efectivo + posiciones): **$9,112.86** (maximo historico: $10,199.86)
- Drawdown actual vs. maximo historico: **-10.7%** (umbral circuit breaker: -20.0%)
- Circuit breaker: 🟢 inactivo

## Ranking del universo evaluado esta semana

| ticker    |   precio_actual |   prob_supera_mediana |   retorno_esperado_pct |   var_pct |   cvar_pct |   incertidumbre_ensamble |
|:----------|----------------:|----------------------:|-----------------------:|----------:|-----------:|-------------------------:|
| 000660.KS |         1008.62 |                 77.00 |                  25.33 |     -8.55 |     -22.02 |                     0.12 |
| QQQ       |          672.16 |                 75.40 |                  11.63 |    -22.25 |     -35.71 |                     0.03 |
| NVDA      |          150.57 |                 72.50 |                  30.00 |     -3.88 |     -17.35 |                     0.16 |
| TSM       |          376.05 |                 70.50 |                  12.22 |    -21.65 |     -35.12 |                     0.08 |
| SPY       |          739.18 |                 69.20 |                   5.81 |    -28.07 |     -41.54 |                     0.04 |
| GDX       |           81.07 |                 54.60 |                   6.53 |    -27.35 |     -40.82 |                     0.11 |
| AAPL      |          346.85 |                 53.50 |                   2.95 |    -30.93 |     -44.40 |                     0.02 |
| 005930.KS |          151.63 |                 51.80 |                   1.87 |    -32.01 |     -45.48 |                     0.13 |
| NEM       |          110.84 |                 48.70 |                   6.47 |    -27.41 |     -40.88 |                     0.10 |
| BRK-B     |          574.46 |                 39.40 |                   1.67 |    -32.21 |     -45.67 |                     0.05 |
| XLE       |           62.83 |                 39.20 |                   1.64 |    -32.24 |     -45.71 |                     0.04 |
| MSFT      |          467.11 |                 39.10 |                  -1.86 |    -35.74 |     -49.21 |                     0.03 |
| TRGP      |          303.10 |                 39.10 |                   1.73 |    -32.15 |     -45.62 |                     0.05 |
| XLV       |          182.52 |                 34.20 |                   2.14 |    -31.74 |     -45.21 |                     0.02 |
| KO        |           94.85 |                 33.60 |                   1.58 |    -32.30 |     -45.77 |                     0.02 |
| MRK       |          142.75 |                 28.70 |                   0.35 |    -33.53 |     -46.99 |                     0.04 |

## Log de seleccion (ranking + capa de riesgo + capa cualitativa)

- ✅ **000660.KS** — BUY: rank #1, prob=77.0%
- ✅ **QQQ** — BUY: rank #2, prob=75.4%
- ⛔ **NVDA** — DESCARTADO (capa cualitativa): [RAG/openrouter] NVDA enfrenta escrutinio regulatorio grave tras su audiencia en el Senado, con posible retraso en su 10-Q y plazo de preservación de documentos, lo que constituye una señal negativa material para no comprar esta semana.
- ✅ **TSM** — BUY: rank #3, prob=70.5%
- ✅ **SPY** — BUY: rank #4, prob=69.2%
- ✅ **GDX** — BUY: rank #5, prob=54.6%
- ✅ **AAPL** — BUY: rank #6, prob=53.5%
- ⛔ **005930.KS** — DESCARTADO: cupo semanal ya lleno
- ⛔ **NEM** — DESCARTADO: cupo semanal ya lleno
- ⛔ **BRK-B** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLE** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MSFT** — DESCARTADO: cupo semanal ya lleno
- ⛔ **TRGP** — DESCARTADO: cupo semanal ya lleno
- ⛔ **XLV** — DESCARTADO: cupo semanal ya lleno
- ⛔ **KO** — DESCARTADO: cupo semanal ya lleno
- ⛔ **MRK** — DESCARTADO: cupo semanal ya lleno

## Guardrail cualitativo (RAG) — noticias revisadas

- **SPY**: [RAG/openrouter] No hay noticias materiales negativas sobre SPY; solo volatilidad normal de mercado y ruido macroeconómico
- **QQQ**: [RAG/openrouter] No hay noticias materiales y negativas que afecten a QQQ; la caída de Credo es aislada y el resto es ruido de mercado.
- **AAPL**: [RAG/openrouter] No se detecta una noticia material y negativa reciente; las menciones de amenazas potenciales de Meta o cambios en la demanda de componentes no son suficientes para vetar la compra.
- **NVDA**: [RAG/openrouter] NVDA enfrenta escrutinio regulatorio grave tras su audiencia en el Senado, con posible retraso en su 10-Q y plazo de preservación de documentos, lo que constituye una señal negativa material para no comprar esta semana.
- **000660.KS**: Error en guardrail RAG (el modelo baidu/ernie-5.5-flash-preview:free devolvio respuesta vacia (finish_reason=length)) - aprobado por defecto (fail-open).
- **TSM**: [RAG/openrouter] Sin noticias materialmente negativas: la caida de 3.53% responde a dudas sobre el ritmo del gasto en IA y hay ruido politico por comentarios de Trump, no fraude, investigacion regulatoria ni escandalo grave.
- **GDX**: [RAG/openrouter] La noticia menciona un incidente de seguridad en una mina de Newmont (holding de GDX), pero el articulo argumenta que eso refuerza la ventaja de diversificar via ETF; no hay evento material negativo sobre el propio GDX.

## Seleccion final (BUY de esta semana)

- **SPY** — precio $739.18, prob. supera mediana: 69.2%, CVaR: -41.5%
- **QQQ** — precio $672.16, prob. supera mediana: 75.4%, CVaR: -35.7%
- **AAPL** — precio $346.85, prob. supera mediana: 53.5%, CVaR: -44.4%
- **000660.KS** — precio $1008.62, prob. supera mediana: 77.0%, CVaR: -22.0%
- **TSM** — precio $376.05, prob. supera mediana: 70.5%, CVaR: -35.1%
- **GDX** — precio $81.07, prob. supera mediana: 54.6%, CVaR: -40.8%

## Capital asignado

| ticker   |   precio_actual |   cantidad |   costo_real |
|:---------|----------------:|-----------:|-------------:|
| GDX      |           81.07 |          2 |       162.14 |

**Capital total usado esta semana:** $162.14

**Capital disponible despues de esta semana:** $1755.64

## Bloque JSON generado

✅ Validacion local OK.

```json
{
  "version": 1,
  "orders": [
    {
      "action": "BUY",
      "symbol": "GDX",
      "quantity": 2,
      "type": "MARKET",
      "stop_loss": 80.91
    }
  ]
}
```
