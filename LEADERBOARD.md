# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-24 13:08 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 68 | 195.3 | 12.6% | +18.2% |
| 🥈 | SolarNet-Nubes | profe (reto 2) | 68 | 205.9 | 13.3% | +13.5% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 68 | 207.2 | 13.4% | +14.9% |
| 4 | SolarNet-GRU | profe | 68 | 209.7 | 13.5% | +12.1% |
| 5 | SolarNet-Ponderada | profe (reto 3) | 68 | 210.6 | 13.6% | +14.0% |
| 6 | SolarNet-CNN | profe (reto 4) | 68 | 213.2 | 13.7% | +7.2% |
| 7 | SolarNet-Transformer | profe (reto 4) | 68 | 215.3 | 13.9% | +10.6% |
| 8 | Persistencia × radiación | profe | 68 | 224.5 | 14.5% | +19.3% |
| 9 | Persistencia 3 días | profe (reto 1) | 68 | 269.8 | 17.4% | +5.9% |
| 10 | Persistencia | profe | 68 | 323.3 | 20.8% | — |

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
