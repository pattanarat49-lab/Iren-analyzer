# IREN probability backtest (alpaca data)

Generated 2026-12-05T03:44:19+00:00 · data 2024-12-04T15:45:00+00:00 → 2026-12-04T21:00:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | logreg | 0.523 | 0.521 | 0.2488 | 0.2496 | [-0.00102, -0.00049] | 0.518 | 250 | ✅ edge |
| 15m | lgbm | 0.515 | 0.519 | 0.2495 | 0.2497 | [-0.00069, +0.00030] | 0.515 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.497 | 0.519 | 0.2500 | 0.2498 | [-0.00014, +0.00052] | 0.495 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.526 | 0.488 | 0.2508 | 0.2503 | [-0.00279, +0.00351] | 0.532 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,016 over 250 days; share of "up": 0.479
- Verdict: โมเดลดีกว่าการเดาแบบง่ายอย่างมีนัยสำคัญในการทดสอบย้อนหลังแบบ walk-forward

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2496 | 0.6923 | – | – | – | – | – |
| logreg | 0.523 | 0.2488 | 0.6907 | 0.518 | 0.0030 | 0.023 | 0.624 | 1.10 |
| lgbm | 0.517 | 0.2489 | 0.6907 | 0.516 | 0.0028 | 0.059 | 0.563 | 0.61 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.0–0.1 | 0.095 | 0.000 | 2 |
| 0.1–0.2 | 0.160 | 0.065 | 124 |
| 0.2–0.3 | 0.233 | 0.191 | 466 |
| 0.3–0.4 | 0.355 | 0.327 | 343 |
| 0.4–0.5 | 0.482 | 0.476 | 78,870 |
| 0.5–0.6 | 0.511 | 0.504 | 17,097 |
| 0.6–0.7 | 0.614 | 0.621 | 29 |
| 0.7–0.8 | 0.746 | 0.518 | 85 |

## 15m (15 นาที)

- Test rows: 97,006 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.513 | 0.2496 | 0.6923 | 0.509 | 0.0004 | 0.023 | 0.549 | 0.56 |
| lgbm | 0.515 | 0.2495 | 0.6921 | 0.515 | 0.0009 | 0.035 | 0.554 | 0.82 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.285 | 0.140 | 129 |
| 0.3–0.4 | 0.360 | 0.405 | 1,300 |
| 0.4–0.5 | 0.482 | 0.480 | 74,419 |
| 0.5–0.6 | 0.515 | 0.491 | 21,139 |
| 0.6–0.7 | 0.607 | 0.684 | 19 |

## 1h (1 ชั่วโมง)

- Test rows: 96,962 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.497 | 0.2500 | 0.6931 | 0.495 | -0.0008 | 0.006 | 0.504 | 1.25 |
| lgbm | 0.514 | 0.2501 | 0.6933 | 0.497 | -0.0012 | 0.020 | 0.466 | 2.73 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.376 | 0.130 | 23 |
| 0.4–0.5 | 0.491 | 0.489 | 67,591 |
| 0.5–0.6 | 0.504 | 0.463 | 29,348 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,019 over 250 days; share of "up": 0.470
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.488 | 0.2503 | 0.6937 | – | – | – | – | – |
| logreg | 0.526 | 0.2508 | 0.6950 | 0.532 | -0.0022 | 0.220 | 0.535 | 16.97 |
| lgbm | 0.506 | 0.2519 | 0.6972 | 0.497 | -0.0066 | 0.125 | 0.517 | -2.74 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.169 | 0.237 | 38 |
| 0.2–0.3 | 0.271 | 0.333 | 210 |
| 0.3–0.4 | 0.372 | 0.467 | 3,346 |
| 0.4–0.5 | 0.475 | 0.441 | 43,345 |
| 0.5–0.6 | 0.527 | 0.500 | 44,941 |
| 0.6–0.7 | 0.625 | 0.463 | 5,054 |
| 0.7–0.8 | 0.719 | 0.235 | 85 |
