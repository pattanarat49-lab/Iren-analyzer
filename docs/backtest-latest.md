# IREN probability backtest (alpaca data)

Generated 2026-12-17T02:38:21+00:00 · data 2024-12-16T14:39:00+00:00 → 2026-12-16T21:00:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.523 | 0.2487 | 0.2495 | [-0.00113, -0.00060] | 0.517 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.515 | 0.519 | 0.2494 | 0.2497 | [-0.00074, +0.00010] | 0.513 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.506 | 0.519 | 0.2499 | 0.2498 | [-0.00032, +0.00054] | 0.504 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.526 | 0.510 | 0.2501 | 0.2504 | [-0.00318, +0.00258] | 0.530 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,232 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.523 | 0.2488 | 0.6907 | 0.517 | 0.0028 | 0.027 | 0.621 | 0.78 |
| lgbm | 0.520 | 0.2487 | 0.6903 | 0.517 | 0.0035 | 0.028 | 0.633 | 0.47 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.198 | 0.000 | 4 |
| 0.2–0.3 | 0.244 | 0.209 | 1,018 |
| 0.3–0.4 | 0.356 | 0.361 | 108 |
| 0.4–0.5 | 0.477 | 0.477 | 75,416 |
| 0.5–0.6 | 0.512 | 0.493 | 20,686 |

## 15m (15 นาที)

- Test rows: 97,222 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.515 | 0.2497 | 0.6925 | 0.505 | -0.0000 | 0.026 | 0.549 | 0.52 |
| lgbm | 0.515 | 0.2494 | 0.6919 | 0.513 | 0.0012 | 0.033 | 0.592 | 0.52 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.279 | 0.102 | 215 |
| 0.3–0.4 | 0.367 | 0.384 | 850 |
| 0.4–0.5 | 0.480 | 0.482 | 82,669 |
| 0.5–0.6 | 0.524 | 0.483 | 13,488 |

## 1h (1 ชั่วโมง)

- Test rows: 97,177 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2498 | 0.6928 | – | – | – | – | – |
| logreg | 0.506 | 0.2499 | 0.6930 | 0.504 | -0.0004 | 0.016 | 0.524 | 0.55 |
| lgbm | 0.517 | 0.2499 | 0.6930 | 0.510 | -0.0005 | 0.041 | 0.514 | 2.74 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.369 | 0.174 | 23 |
| 0.4–0.5 | 0.492 | 0.484 | 78,153 |
| 0.5–0.6 | 0.510 | 0.466 | 19,001 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,235 over 250 days; share of "up": 0.472
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.510 | 0.2504 | 0.6940 | – | – | – | – | – |
| logreg | 0.526 | 0.2501 | 0.6935 | 0.530 | 0.0012 | 0.202 | 0.549 | 14.64 |
| lgbm | 0.500 | 0.2524 | 0.6981 | 0.493 | -0.0079 | 0.207 | 0.512 | -1.61 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.271 | 0.294 | 136 |
| 0.3–0.4 | 0.374 | 0.449 | 1,787 |
| 0.4–0.5 | 0.476 | 0.445 | 45,002 |
| 0.5–0.6 | 0.526 | 0.497 | 46,545 |
| 0.6–0.7 | 0.629 | 0.513 | 3,733 |
| 0.7–0.8 | 0.720 | 0.469 | 32 |
