# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-05 14:40 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 54 | 194.0 | 12.8% | +17.3% |
| 🥈 | SolarNet-Nubes | profe (reto 2) | 54 | 197.8 | 13.1% | +14.6% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 54 | 199.3 | 13.2% | +14.4% |
| 4 | SolarNet-GRU | profe | 54 | 203.0 | 13.4% | +13.4% |
| 5 | Rowan-SolarHybrid | rowanvrock96 | 53 | 205.6 | 13.5% | +13.0% |
| 6 | SolarNet-Ponderada | profe (reto 3) | 54 | 206.9 | 13.7% | +10.4% |
| 7 | SolarNet-CNN | profe (reto 4) | 54 | 209.8 | 13.9% | +9.8% |
| 8 | SolarNet-Transformer | profe (reto 4) | 54 | 209.9 | 13.9% | +7.9% |
| 9 | Persistencia × radiación | profe | 54 | 223.8 | 14.8% | +12.6% |
| 10 | Persistencia 3 días | profe (reto 1) | 54 | 259.7 | 17.2% | +4.3% |
| 11 | Persistencia | profe | 54 | 298.4 | 19.7% | — |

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
