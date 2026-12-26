# IREN probability backtest (alpaca data)

Generated 2026-12-26T02:30:14+00:00 · data 2024-12-26T14:30:00+00:00 → 2026-12-24T17:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.521 | 0.523 | 0.2489 | 0.2495 | [-0.00093, -0.00026] | 0.515 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.513 | 0.520 | 0.2498 | 0.2497 | [-0.00043, +0.00061] | 0.510 | 250 | ⚠️ **no proven edge** |
| 1h | lgbm | 0.518 | 0.520 | 0.2499 | 0.2498 | [-0.00080, +0.00106] | 0.521 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.506 | 0.487 | 0.2506 | 0.2507 | [-0.00287, +0.00259] | 0.520 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,539 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.522 | 0.2490 | 0.6911 | 0.515 | 0.0020 | 0.028 | 0.620 | 0.80 |
| lgbm | 0.521 | 0.2489 | 0.6908 | 0.515 | 0.0024 | 0.042 | 0.590 | 0.63 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.197 | 0.000 | 2 |
| 0.2–0.3 | 0.253 | 0.267 | 1,322 |
| 0.3–0.4 | 0.376 | 0.408 | 103 |
| 0.4–0.5 | 0.477 | 0.476 | 75,701 |
| 0.5–0.6 | 0.514 | 0.494 | 20,411 |

## 15m (15 นาที)

- Test rows: 97,529 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.508 | 0.2499 | 0.6930 | 0.504 | -0.0009 | 0.028 | 0.530 | -0.32 |
| lgbm | 0.513 | 0.2498 | 0.6927 | 0.510 | -0.0003 | 0.038 | 0.569 | 0.13 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.263 | 0.260 | 223 |
| 0.3–0.4 | 0.357 | 0.415 | 1,423 |
| 0.4–0.5 | 0.480 | 0.481 | 75,578 |
| 0.5–0.6 | 0.519 | 0.483 | 20,292 |
| 0.6–0.7 | 0.607 | 0.769 | 13 |

## 1h (1 ชั่วโมง)

- Test rows: 97,484 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6928 | – | – | – | – | – |
| logreg | 0.507 | 0.2502 | 0.6936 | 0.499 | -0.0016 | 0.042 | 0.477 | 1.43 |
| lgbm | 0.518 | 0.2499 | 0.6930 | 0.521 | -0.0002 | 0.034 | 0.540 | 2.69 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.297 | 0.167 | 18 |
| 0.3–0.4 | 0.357 | 0.547 | 960 |
| 0.4–0.5 | 0.489 | 0.473 | 68,746 |
| 0.5–0.6 | 0.516 | 0.496 | 27,584 |
| 0.6–0.7 | 0.625 | 0.472 | 176 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,543 over 250 days; share of "up": 0.473
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.487 | 0.2507 | 0.6945 | – | – | – | – | – |
| logreg | 0.506 | 0.2506 | 0.6945 | 0.520 | 0.0003 | 0.202 | 0.540 | 5.67 |
| lgbm | 0.489 | 0.2529 | 0.6991 | 0.483 | -0.0088 | 0.171 | 0.492 | -10.55 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.194 | 0.000 | 9 |
| 0.2–0.3 | 0.269 | 0.400 | 175 |
| 0.3–0.4 | 0.377 | 0.465 | 1,942 |
| 0.4–0.5 | 0.477 | 0.459 | 37,190 |
| 0.5–0.6 | 0.527 | 0.480 | 55,184 |
| 0.6–0.7 | 0.626 | 0.534 | 2,888 |
| 0.7–0.8 | 0.733 | 0.344 | 154 |
| 0.8–0.9 | 0.801 | 0.000 | 1 |
