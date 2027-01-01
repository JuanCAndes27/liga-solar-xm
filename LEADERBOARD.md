# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2027-01-01 14:17 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Nubes | profe (reto 2) | 76 | 631.5 | 30.8% | +9.4% |
| 🥈 | SolarNet-Cuantiles (q50) | profe (reto 6) | 76 | 632.9 | 30.9% | +12.2% |
| 🥉 | SolarNet-GRU | profe | 76 | 639.1 | 31.2% | +9.3% |
| 4 | SolarNet-Ensamble×5 | profe (reto 5) | 76 | 639.6 | 31.2% | +9.7% |
| 5 | SolarNet-Ponderada | profe (reto 3) | 76 | 641.0 | 31.3% | +9.3% |
| 6 | SolarNet-CNN | profe (reto 4) | 76 | 649.3 | 31.7% | +5.3% |
| 7 | Persistencia × radiación | profe | 76 | 658.2 | 32.1% | +14.1% |
| 8 | SolarNet-Transformer | profe (reto 4) | 76 | 659.7 | 32.2% | +6.1% |
| 9 | Persistencia 3 días | profe (reto 1) | 76 | 695.4 | 33.9% | +4.6% |
| 10 | Persistencia | profe | 76 | 746.4 | 36.4% | — |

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
