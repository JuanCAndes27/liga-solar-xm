# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-21 15:40 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 65 | 198.2 | 12.8% | +17.8% |
| 🥈 | SolarNet-Nubes | profe (reto 2) | 65 | 207.4 | 13.4% | +13.6% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 65 | 211.2 | 13.7% | +14.1% |
| 4 | SolarNet-GRU | profe | 65 | 213.9 | 13.8% | +11.1% |
| 5 | SolarNet-Ponderada | profe (reto 3) | 65 | 214.1 | 13.9% | +13.4% |
| 6 | SolarNet-CNN | profe (reto 4) | 65 | 217.6 | 14.1% | +6.0% |
| 7 | SolarNet-Transformer | profe (reto 4) | 65 | 220.5 | 14.3% | +9.3% |
| 8 | Persistencia × radiación | profe | 65 | 228.0 | 14.8% | +19.3% |
| 9 | Persistencia 3 días | profe (reto 1) | 65 | 273.9 | 17.7% | +6.1% |
| 10 | Persistencia | profe | 65 | 329.8 | 21.3% | — |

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
