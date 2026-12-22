# IREN probability backtest (alpaca data)

Generated 2026-12-22T03:27:07+00:00 · data 2024-12-23T14:30:00+00:00 → 2026-12-21T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.521 | 0.523 | 0.2488 | 0.2495 | [-0.00096, -0.00033] | 0.516 | 249 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.513 | 0.520 | 0.2496 | 0.2497 | [-0.00056, +0.00057] | 0.511 | 249 | ⚠️ **no proven edge** |
| 1h | lgbm | 0.514 | 0.520 | 0.2500 | 0.2498 | [-0.00063, +0.00122] | 0.509 | 249 | ⚠️ **no proven edge** |
| eod | logreg | 0.509 | 0.489 | 0.2508 | 0.2505 | [-0.00267, +0.00312] | 0.530 | 249 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 96,999 over 249 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.523 | 0.2489 | 0.6909 | 0.515 | 0.0022 | 0.028 | 0.621 | 0.78 |
| lgbm | 0.521 | 0.2488 | 0.6907 | 0.516 | 0.0026 | 0.033 | 0.606 | 0.61 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.195 | 0.159 | 63 |
| 0.2–0.3 | 0.253 | 0.260 | 1,111 |
| 0.3–0.4 | 0.366 | 0.381 | 155 |
| 0.4–0.5 | 0.478 | 0.477 | 77,865 |
| 0.5–0.6 | 0.511 | 0.492 | 17,805 |

## 15m (15 นาที)

- Test rows: 96,989 over 249 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.514 | 0.2498 | 0.6927 | 0.507 | -0.0004 | 0.029 | 0.536 | 0.59 |
| lgbm | 0.513 | 0.2496 | 0.6924 | 0.511 | 0.0002 | 0.032 | 0.578 | 0.15 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.281 | 0.280 | 218 |
| 0.3–0.4 | 0.355 | 0.415 | 1,417 |
| 0.4–0.5 | 0.477 | 0.479 | 69,081 |
| 0.5–0.6 | 0.514 | 0.487 | 26,273 |

## 1h (1 ชั่วโมง)

- Test rows: 96,946 over 249 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.506 | 0.2501 | 0.6934 | 0.505 | -0.0014 | 0.035 | 0.454 | 0.57 |
| lgbm | 0.514 | 0.2500 | 0.6932 | 0.509 | -0.0009 | 0.056 | 0.536 | 2.74 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.299 | 0.667 | 3 |
| 0.3–0.4 | 0.360 | 0.556 | 933 |
| 0.4–0.5 | 0.487 | 0.475 | 70,333 |
| 0.5–0.6 | 0.520 | 0.487 | 25,430 |
| 0.6–0.7 | 0.645 | 0.583 | 247 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,003 over 249 days; share of "up": 0.468
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.489 | 0.2505 | 0.6942 | – | – | – | – | – |
| logreg | 0.509 | 0.2508 | 0.6948 | 0.530 | -0.0010 | 0.211 | 0.542 | 5.84 |
| lgbm | 0.503 | 0.2512 | 0.6956 | 0.500 | -0.0028 | 0.191 | 0.510 | 0.92 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.281 | 0.490 | 200 |
| 0.3–0.4 | 0.372 | 0.442 | 2,754 |
| 0.4–0.5 | 0.476 | 0.449 | 34,982 |
| 0.5–0.6 | 0.526 | 0.480 | 55,437 |
| 0.6–0.7 | 0.625 | 0.508 | 3,483 |
| 0.7–0.8 | 0.739 | 0.415 | 142 |
| 0.8–0.9 | 0.805 | 0.200 | 5 |
