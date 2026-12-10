# IREN probability backtest (alpaca data)

Generated 2026-12-10T10:36:14+00:00 · data 2024-12-10T14:30:00+00:00 → 2026-12-09T21:44:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.518 | 0.521 | 0.2487 | 0.2496 | [-0.00113, -0.00058] | 0.517 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.520 | 0.519 | 0.2493 | 0.2497 | [-0.00074, -0.00004] | 0.514 | 250 | ✅ edge |
| 1h | lgbm | 0.508 | 0.518 | 0.2501 | 0.2498 | [-0.00030, +0.00081] | 0.501 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.519 | 0.485 | 0.2510 | 0.2504 | [-0.00269, +0.00367] | 0.528 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,011 over 250 days; share of "up": 0.479
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2496 | 0.6923 | – | – | – | – | – |
| logreg | 0.522 | 0.2488 | 0.6905 | 0.518 | 0.0033 | 0.019 | 0.668 | 0.96 |
| lgbm | 0.518 | 0.2487 | 0.6904 | 0.517 | 0.0034 | 0.036 | 0.597 | 0.77 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.180 | 0.062 | 97 |
| 0.2–0.3 | 0.242 | 0.160 | 700 |
| 0.3–0.4 | 0.370 | 0.344 | 125 |
| 0.4–0.5 | 0.477 | 0.478 | 73,039 |
| 0.5–0.6 | 0.513 | 0.493 | 23,049 |
| 0.6–0.7 | 0.601 | 1.000 | 1 |

## 15m (15 นาที)

- Test rows: 97,011 over 250 days; share of "up": 0.481
- Verdict: โมเดลดีกว่าการเดาแบบง่ายอย่างมีนัยสำคัญในการทดสอบย้อนหลังแบบ walk-forward

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.517 | 0.2496 | 0.6923 | 0.508 | 0.0005 | 0.019 | 0.569 | 0.91 |
| lgbm | 0.520 | 0.2493 | 0.6917 | 0.514 | 0.0016 | 0.020 | 0.618 | 1.72 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.289 | 0.132 | 182 |
| 0.3–0.4 | 0.357 | 0.327 | 744 |
| 0.4–0.5 | 0.482 | 0.478 | 78,588 |
| 0.5–0.6 | 0.516 | 0.502 | 17,496 |
| 0.6–0.7 | 0.602 | 0.000 | 1 |

## 1h (1 ชั่วโมง)

- Test rows: 96,996 over 250 days; share of "up": 0.482
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.518 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.506 | 0.2501 | 0.6933 | 0.500 | -0.0011 | 0.007 | 0.560 | 2.11 |
| lgbm | 0.508 | 0.2501 | 0.6933 | 0.501 | -0.0011 | 0.015 | 0.540 | 1.03 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.390 | 0.235 | 34 |
| 0.4–0.5 | 0.489 | 0.483 | 74,679 |
| 0.5–0.6 | 0.516 | 0.479 | 22,180 |
| 0.6–0.7 | 0.603 | 0.340 | 103 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,010 over 250 days; share of "up": 0.474
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.485 | 0.2504 | 0.6939 | – | – | – | – | – |
| logreg | 0.519 | 0.2510 | 0.6953 | 0.528 | -0.0025 | 0.274 | 0.544 | 13.33 |
| lgbm | 0.497 | 0.2524 | 0.6981 | 0.494 | -0.0080 | 0.148 | 0.495 | -3.59 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.176 | 0.000 | 24 |
| 0.2–0.3 | 0.267 | 0.419 | 117 |
| 0.3–0.4 | 0.378 | 0.465 | 4,421 |
| 0.4–0.5 | 0.476 | 0.453 | 43,210 |
| 0.5–0.6 | 0.532 | 0.494 | 44,729 |
| 0.6–0.7 | 0.634 | 0.482 | 4,391 |
| 0.7–0.8 | 0.718 | 0.525 | 118 |
