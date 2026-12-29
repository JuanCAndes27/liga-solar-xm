# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-29 14:27 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 73 | 189.6 | 12.1% | +16.5% |
| 🥈 | SolarNet-Nubes | profe (reto 2) | 73 | 199.8 | 12.8% | +11.6% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 73 | 199.9 | 12.8% | +14.1% |
| 4 | SolarNet-GRU | profe | 73 | 202.0 | 12.9% | +11.9% |
| 5 | SolarNet-Ponderada | profe (reto 3) | 73 | 204.3 | 13.1% | +12.0% |
| 6 | SolarNet-CNN | profe (reto 4) | 73 | 205.9 | 13.2% | +6.3% |
| 7 | SolarNet-Transformer | profe (reto 4) | 73 | 208.2 | 13.3% | +9.5% |
| 8 | Persistencia × radiación | profe | 73 | 216.3 | 13.8% | +18.1% |
| 9 | Persistencia 3 días | profe (reto 1) | 73 | 259.3 | 16.6% | +4.4% |
| 10 | Persistencia | profe | 73 | 308.7 | 19.7% | — |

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
