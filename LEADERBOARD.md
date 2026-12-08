# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-07 20:02 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 55 | 208.3 | 13.7% | +16.0% |
| 🥈 | SolarNet-Nubes | profe (reto 2) | 55 | 215.5 | 14.2% | +11.8% |
| 🥉 | SolarNet-CNN | profe (reto 4) | 55 | 219.9 | 14.5% | +5.7% |
| 4 | SolarNet-Ensamble×5 | profe (reto 5) | 55 | 220.0 | 14.5% | +12.3% |
| 5 | SolarNet-GRU | profe | 55 | 220.4 | 14.5% | +10.7% |
| 6 | SolarNet-Ponderada | profe (reto 3) | 55 | 222.2 | 14.6% | +12.0% |
| 7 | SolarNet-Transformer | profe (reto 4) | 55 | 228.9 | 15.1% | +7.4% |
| 8 | Persistencia × radiación | profe | 55 | 237.8 | 15.6% | +19.0% |
| 9 | Persistencia 3 días | profe (reto 1) | 55 | 284.6 | 18.7% | +5.8% |
| 10 | Persistencia | profe | 55 | 343.7 | 22.6% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 30 | 149.8 | 9.8% | +43.5% |
| 🥈 | SolarNet-Cuantiles (q50) | profe (reto 6) | 30 | 154.2 | 10.1% | +42.1% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 30 | 157.2 | 10.3% | +41.5% |
| 4 | SolarNet-Nubes | profe (reto 2) | 30 | 158.3 | 10.4% | +41.2% |
| 5 | SolarNet-Transformer | profe (reto 4) | 30 | 160.1 | 10.5% | +39.9% |
| 6 | SolarNet-Ponderada | profe (reto 3) | 30 | 171.0 | 11.2% | +37.7% |
| 7 | SolarNet-CNN | profe (reto 4) | 30 | 178.4 | 11.7% | +33.3% |
| 8 | Persistencia × radiación | profe | 30 | 217.0 | 14.2% | +22.4% |
| 9 | Persistencia 3 días | profe (reto 1) | 30 | 268.5 | 17.6% | +14.1% |
| 10 | Persistencia | profe | 30 | 319.4 | 20.9% | — |

![backtest](resultados/backtest.png)
