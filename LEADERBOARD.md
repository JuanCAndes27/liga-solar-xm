# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-19 11:11 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 66 | 186.5 | 12.2% | +14.6% |
| 🥈 | SolarNet-Nubes | profe (reto 2) | 66 | 187.9 | 12.3% | +14.8% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 66 | 189.8 | 12.4% | +14.0% |
| 4 | SolarNet-GRU | profe | 66 | 195.1 | 12.8% | +11.9% |
| 5 | SolarNet-Ponderada | profe (reto 3) | 66 | 195.4 | 12.8% | +11.4% |
| 6 | SolarNet-Transformer | profe (reto 4) | 66 | 201.6 | 13.2% | +6.4% |
| 7 | SolarNet-CNN | profe (reto 4) | 66 | 201.6 | 13.2% | +8.2% |
| 8 | Rowan-SolarHybrid | rowanvrock96 | 65 | 201.8 | 13.2% | +8.3% |
| 9 | Persistencia × radiación | profe | 66 | 208.6 | 13.6% | +13.9% |
| 10 | Persistencia 3 días | profe (reto 1) | 66 | 247.3 | 16.2% | +2.4% |
| 11 | Persistencia | profe | 66 | 279.8 | 18.3% | — |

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
