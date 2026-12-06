# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-06 14:37 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 55 | 192.7 | 12.7% | +16.8% |
| 🥈 | SolarNet-Nubes | profe (reto 2) | 55 | 196.2 | 13.0% | +14.4% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 55 | 197.6 | 13.1% | +14.2% |
| 4 | SolarNet-GRU | profe | 55 | 201.4 | 13.3% | +13.0% |
| 5 | Rowan-SolarHybrid | rowanvrock96 | 54 | 205.0 | 13.5% | +11.7% |
| 6 | SolarNet-Ponderada | profe (reto 3) | 55 | 205.2 | 13.6% | +10.3% |
| 7 | SolarNet-CNN | profe (reto 4) | 55 | 208.1 | 13.8% | +9.5% |
| 8 | SolarNet-Transformer | profe (reto 4) | 55 | 208.2 | 13.8% | +7.6% |
| 9 | Persistencia × radiación | profe | 55 | 221.1 | 14.6% | +13.0% |
| 10 | Persistencia 3 días | profe (reto 1) | 55 | 258.0 | 17.1% | +3.4% |
| 11 | Persistencia | profe | 55 | 295.0 | 19.5% | — |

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
