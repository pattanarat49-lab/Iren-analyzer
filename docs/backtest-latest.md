# IREN probability backtest (alpaca data)

Generated 2026-12-25T02:43:39+00:00 · data 2024-12-24T14:44:00+00:00 → 2026-12-24T17:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.523 | 0.2489 | 0.2495 | [-0.00096, -0.00028] | 0.516 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.511 | 0.520 | 0.2498 | 0.2497 | [-0.00034, +0.00068] | 0.508 | 250 | ⚠️ **no proven edge** |
| 1h | lgbm | 0.515 | 0.520 | 0.2501 | 0.2498 | [-0.00063, +0.00131] | 0.512 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.503 | 0.487 | 0.2505 | 0.2507 | [-0.00284, +0.00249] | 0.521 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,539 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.523 | 0.2491 | 0.6913 | 0.515 | 0.0016 | 0.025 | 0.632 | 0.79 |
| lgbm | 0.520 | 0.2489 | 0.6908 | 0.516 | 0.0025 | 0.035 | 0.623 | 0.67 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.196 | 0.000 | 10 |
| 0.2–0.3 | 0.257 | 0.271 | 1,286 |
| 0.3–0.4 | 0.355 | 0.419 | 129 |
| 0.4–0.5 | 0.478 | 0.476 | 75,961 |
| 0.5–0.6 | 0.515 | 0.493 | 20,151 |
| 0.6–0.7 | 0.608 | 1.000 | 2 |

## 15m (15 นาที)

- Test rows: 97,529 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.508 | 0.2499 | 0.6929 | 0.505 | -0.0008 | 0.027 | 0.535 | -0.33 |
| lgbm | 0.511 | 0.2498 | 0.6928 | 0.508 | -0.0006 | 0.032 | 0.566 | -0.07 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.274 | 0.232 | 220 |
| 0.3–0.4 | 0.362 | 0.422 | 1,308 |
| 0.4–0.5 | 0.480 | 0.482 | 74,948 |
| 0.5–0.6 | 0.520 | 0.481 | 21,053 |

## 1h (1 ชั่วโมง)

- Test rows: 97,484 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6928 | – | – | – | – | – |
| logreg | 0.502 | 0.2502 | 0.6936 | 0.498 | -0.0015 | 0.041 | 0.478 | 0.72 |
| lgbm | 0.515 | 0.2501 | 0.6934 | 0.512 | -0.0011 | 0.053 | 0.530 | 2.54 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.297 | 0.636 | 11 |
| 0.3–0.4 | 0.360 | 0.514 | 1,243 |
| 0.4–0.5 | 0.489 | 0.476 | 70,918 |
| 0.5–0.6 | 0.519 | 0.490 | 25,114 |
| 0.6–0.7 | 0.612 | 0.530 | 198 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,543 over 250 days; share of "up": 0.473
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.487 | 0.2507 | 0.6946 | – | – | – | – | – |
| logreg | 0.503 | 0.2505 | 0.6943 | 0.521 | 0.0007 | 0.191 | 0.537 | 1.12 |
| lgbm | 0.487 | 0.2533 | 0.7000 | 0.477 | -0.0104 | 0.169 | 0.491 | -13.36 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.196 | 0.000 | 5 |
| 0.2–0.3 | 0.268 | 0.408 | 179 |
| 0.3–0.4 | 0.373 | 0.452 | 2,041 |
| 0.4–0.5 | 0.478 | 0.462 | 34,661 |
| 0.5–0.6 | 0.525 | 0.477 | 57,625 |
| 0.6–0.7 | 0.623 | 0.541 | 2,815 |
| 0.7–0.8 | 0.737 | 0.512 | 217 |
