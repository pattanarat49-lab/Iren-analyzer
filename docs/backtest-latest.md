# IREN probability backtest (alpaca data)

Generated 2026-12-01T11:03:38+00:00 · data 2024-12-02T14:30:00+00:00 → 2026-11-30T21:00:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.520 | 0.2488 | 0.2496 | [-0.00113, -0.00055] | 0.516 | 249 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.514 | 0.518 | 0.2495 | 0.2497 | [-0.00062, +0.00023] | 0.512 | 249 | ⚠️ **no proven edge** |
| 1h | logreg | 0.511 | 0.517 | 0.2498 | 0.2498 | [-0.00027, +0.00035] | 0.506 | 249 | ⚠️ **no proven edge** |
| eod | logreg | 0.520 | 0.489 | 0.2507 | 0.2502 | [-0.00275, +0.00406] | 0.531 | 249 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 96,564 over 249 days; share of "up": 0.480
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2496 | 0.6924 | – | – | – | – | – |
| logreg | 0.522 | 0.2489 | 0.6908 | 0.518 | 0.0030 | 0.020 | 0.637 | 0.99 |
| lgbm | 0.520 | 0.2488 | 0.6905 | 0.516 | 0.0034 | 0.038 | 0.601 | 1.10 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.188 | 0.087 | 173 |
| 0.2–0.3 | 0.231 | 0.150 | 555 |
| 0.3–0.4 | 0.372 | 0.431 | 167 |
| 0.4–0.5 | 0.478 | 0.477 | 70,641 |
| 0.5–0.6 | 0.512 | 0.499 | 25,024 |
| 0.6–0.7 | 0.603 | 0.750 | 4 |

## 15m (15 นาที)

- Test rows: 96,554 over 249 days; share of "up": 0.482
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.518 | 0.2497 | 0.6926 | – | – | – | – | – |
| logreg | 0.515 | 0.2496 | 0.6923 | 0.508 | 0.0005 | 0.020 | 0.573 | 0.59 |
| lgbm | 0.514 | 0.2495 | 0.6922 | 0.512 | 0.0008 | 0.023 | 0.581 | 0.79 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.297 | 0.000 | 11 |
| 0.3–0.4 | 0.357 | 0.400 | 1,444 |
| 0.4–0.5 | 0.483 | 0.481 | 71,495 |
| 0.5–0.6 | 0.510 | 0.493 | 23,604 |

## 1h (1 ชั่วโมง)

- Test rows: 96,509 over 249 days; share of "up": 0.483
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.517 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.511 | 0.2498 | 0.6928 | 0.506 | -0.0001 | 0.004 | 0.591 | 2.21 |
| lgbm | 0.519 | 0.2501 | 0.6933 | 0.500 | -0.0010 | 0.022 | 0.490 | 4.21 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.379 | 0.585 | 135 |
| 0.4–0.5 | 0.492 | 0.485 | 88,921 |
| 0.5–0.6 | 0.503 | 0.464 | 7,453 |

## eod (จบวัน (ราคาปิด))

- Test rows: 96,567 over 249 days; share of "up": 0.474
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.489 | 0.2502 | 0.6936 | – | – | – | – | – |
| logreg | 0.520 | 0.2507 | 0.6946 | 0.531 | -0.0017 | 0.228 | 0.533 | 14.81 |
| lgbm | 0.498 | 0.2526 | 0.6985 | 0.494 | -0.0094 | 0.196 | 0.503 | -6.50 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.163 | 0.094 | 32 |
| 0.2–0.3 | 0.269 | 0.364 | 214 |
| 0.3–0.4 | 0.369 | 0.463 | 3,216 |
| 0.4–0.5 | 0.474 | 0.450 | 41,695 |
| 0.5–0.6 | 0.527 | 0.498 | 47,263 |
| 0.6–0.7 | 0.623 | 0.471 | 4,054 |
| 0.7–0.8 | 0.718 | 0.301 | 93 |
