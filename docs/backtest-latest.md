# IREN probability backtest (alpaca data)

Generated 2026-12-19T01:30:27+00:00 · data 2024-12-18T14:30:00+00:00 → 2026-12-18T21:00:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.519 | 0.523 | 0.2488 | 0.2495 | [-0.00095, -0.00041] | 0.515 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.519 | 0.520 | 0.2495 | 0.2497 | [-0.00063, +0.00025] | 0.512 | 250 | ⚠️ **no proven edge** |
| 1h | lgbm | 0.517 | 0.520 | 0.2497 | 0.2498 | [-0.00103, +0.00098] | 0.514 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.521 | 0.506 | 0.2499 | 0.2504 | [-0.00308, +0.00274] | 0.534 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,315 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.522 | 0.2489 | 0.6908 | 0.517 | 0.0025 | 0.023 | 0.639 | 0.78 |
| lgbm | 0.519 | 0.2488 | 0.6906 | 0.515 | 0.0028 | 0.042 | 0.603 | 0.49 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.174 | 0.170 | 135 |
| 0.2–0.3 | 0.252 | 0.232 | 983 |
| 0.3–0.4 | 0.366 | 0.468 | 109 |
| 0.4–0.5 | 0.477 | 0.477 | 76,063 |
| 0.5–0.6 | 0.515 | 0.490 | 20,022 |
| 0.6–0.7 | 0.604 | 0.667 | 3 |

## 15m (15 นาที)

- Test rows: 97,305 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.515 | 0.2497 | 0.6925 | 0.507 | -0.0000 | 0.030 | 0.546 | 0.63 |
| lgbm | 0.519 | 0.2495 | 0.6921 | 0.512 | 0.0008 | 0.045 | 0.554 | 1.34 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.284 | 0.112 | 179 |
| 0.3–0.4 | 0.358 | 0.372 | 1,053 |
| 0.4–0.5 | 0.479 | 0.478 | 76,532 |
| 0.5–0.6 | 0.521 | 0.497 | 19,519 |
| 0.6–0.7 | 0.606 | 0.773 | 22 |

## 1h (1 ชั่วโมง)

- Test rows: 97,260 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.508 | 0.2499 | 0.6930 | 0.509 | -0.0006 | 0.016 | 0.462 | 1.56 |
| lgbm | 0.517 | 0.2497 | 0.6926 | 0.514 | 0.0002 | 0.087 | 0.547 | 4.09 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.287 | 0.000 | 4 |
| 0.3–0.4 | 0.362 | 0.432 | 803 |
| 0.4–0.5 | 0.484 | 0.473 | 65,465 |
| 0.5–0.6 | 0.524 | 0.494 | 30,717 |
| 0.6–0.7 | 0.636 | 0.528 | 271 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,318 over 250 days; share of "up": 0.471
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.506 | 0.2504 | 0.6939 | – | – | – | – | – |
| logreg | 0.521 | 0.2499 | 0.6931 | 0.534 | 0.0017 | 0.187 | 0.552 | 13.95 |
| lgbm | 0.503 | 0.2507 | 0.6945 | 0.504 | -0.0013 | 0.186 | 0.535 | -0.90 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.270 | 0.364 | 66 |
| 0.3–0.4 | 0.382 | 0.437 | 3,262 |
| 0.4–0.5 | 0.478 | 0.447 | 40,932 |
| 0.5–0.6 | 0.526 | 0.492 | 49,397 |
| 0.6–0.7 | 0.625 | 0.509 | 3,630 |
| 0.7–0.8 | 0.718 | 0.484 | 31 |
