# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-31 14:18 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 75 | 188.3 | 12.1% | +16.3% |
| 🥈 | SolarNet-Ensamble×5 | profe (reto 5) | 75 | 199.0 | 12.7% | +13.7% |
| 🥉 | SolarNet-Nubes | profe (reto 2) | 75 | 199.0 | 12.8% | +11.2% |
| 4 | SolarNet-GRU | profe | 75 | 200.3 | 12.8% | +12.0% |
| 5 | SolarNet-Ponderada | profe (reto 3) | 75 | 202.9 | 13.0% | +11.8% |
| 6 | SolarNet-CNN | profe (reto 4) | 75 | 204.0 | 13.1% | +6.3% |
| 7 | SolarNet-Transformer | profe (reto 4) | 75 | 205.5 | 13.2% | +9.9% |
| 8 | Persistencia × radiación | profe | 75 | 214.2 | 13.7% | +18.5% |
| 9 | Persistencia 3 días | profe (reto 1) | 75 | 256.5 | 16.4% | +4.9% |
| 10 | Persistencia | profe | 75 | 306.1 | 19.6% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 30 | 149.7 | 9.8% | +43.6% |
| 🥈 | SolarNet-Cuantiles (q50) | profe (reto 6) | 30 | 154.0 | 10.1% | +42.2% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 30 | 157.1 | 10.3% | +41.6% |
| 4 | SolarNet-Nubes | profe (reto 2) | 30 | 158.1 | 10.3% | +41.4% |
| 5 | SolarNet-Transformer | profe (reto 4) | 30 | 160.1 | 10.5% | +40.0% |
| 6 | SolarNet-Ponderada | profe (reto 3) | 30 | 170.9 | 11.2% | +37.8% |
| 7 | SolarNet-CNN | profe (reto 4) | 30 | 178.3 | 11.7% | +33.4% |
| 8 | Persistencia × radiación | profe | 30 | 217.0 | 14.2% | +22.5% |
| 9 | Persistencia 3 días | profe (reto 1) | 30 | 268.7 | 17.6% | +14.1% |
| 10 | Persistencia | profe | 30 | 319.8 | 20.9% | — |

![backtest](resultados/backtest.png)
