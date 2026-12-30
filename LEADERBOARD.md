# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-30 18:32 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 51 | 212.9 | 13.5% | +12.9% |
| 🥈 | Modelo LauraTamayo | LauraTamayo12 | 51 | 235.6 | 14.9% | +2.9% |
| 🥉 | Persistencia × radiación | profe | 51 | 237.1 | 15.0% | +12.1% |
| 4 | Persistencia | profe | 51 | 300.3 | 19.0% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 14 | 167.3 | 11.4% | +34.2% |
| 🥈 | Persistencia × radiación | profe | 14 | 231.7 | 15.8% | +16.4% |
| 🥉 | Modelo LauraTamayo | LauraTamayo12 | 14 | 237.8 | 16.2% | +26.4% |
| 4 | Persistencia | profe | 14 | 330.4 | 22.5% | — |

![backtest](resultados/backtest.png)
