# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-21 15:32 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 68 | 186.1 | 12.1% | +15.0% |
| 🥈 | SolarNet-Ensamble×5 | profe (reto 5) | 68 | 188.3 | 12.2% | +14.9% |
| 🥉 | SolarNet-Nubes | profe (reto 2) | 68 | 189.2 | 12.3% | +14.0% |
| 4 | SolarNet-Ponderada | profe (reto 3) | 68 | 194.4 | 12.6% | +12.0% |
| 5 | SolarNet-GRU | profe | 68 | 194.7 | 12.7% | +12.1% |
| 6 | SolarNet-CNN | profe (reto 4) | 68 | 200.2 | 13.0% | +9.3% |
| 7 | SolarNet-Transformer | profe (reto 4) | 68 | 200.7 | 13.1% | +7.3% |
| 8 | Rowan-SolarHybrid | rowanvrock96 | 67 | 201.2 | 13.0% | +9.2% |
| 9 | Persistencia × radiación | profe | 68 | 207.8 | 13.5% | +14.3% |
| 10 | Persistencia 3 días | profe (reto 1) | 68 | 246.4 | 16.0% | +3.5% |
| 11 | Persistencia | profe | 68 | 280.3 | 18.2% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 14 | 170.5 | 11.8% | +34.8% |
| 🥈 | Rowan-SolarHybrid | rowanvrock96 | 14 | 171.9 | 11.9% | +33.3% |
| 🥉 | SolarNet-Cuantiles (q50) | profe (reto 6) | 14 | 183.4 | 12.7% | +32.3% |
| 4 | SolarNet-Nubes | profe (reto 2) | 14 | 187.6 | 13.0% | +30.5% |
| 5 | SolarNet-Ensamble×5 | profe (reto 5) | 14 | 193.9 | 13.4% | +27.6% |
| 6 | SolarNet-CNN | profe (reto 4) | 14 | 195.3 | 13.5% | +30.9% |
| 7 | SolarNet-Transformer | profe (reto 4) | 14 | 196.6 | 13.6% | +26.5% |
| 8 | SolarNet-Ponderada | profe (reto 3) | 14 | 212.7 | 14.7% | +23.6% |
| 9 | Persistencia × radiación | profe | 14 | 244.9 | 17.0% | +13.4% |
| 10 | Persistencia 3 días | profe (reto 1) | 14 | 298.9 | 20.7% | +10.6% |
| 11 | Persistencia | profe | 14 | 334.9 | 23.2% | — |

![backtest](resultados/backtest.png)
