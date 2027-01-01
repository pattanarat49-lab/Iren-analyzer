# IREN probability backtest (alpaca data)

Generated 2027-01-01T02:58:48+00:00 · data 2024-12-31T14:59:00+00:00 → 2026-12-31T21:00:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.517 | 0.523 | 0.2490 | 0.2495 | [-0.00075, -0.00008] | 0.515 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.511 | 0.520 | 0.2499 | 0.2497 | [-0.00031, +0.00066] | 0.507 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.496 | 0.520 | 0.2501 | 0.2498 | [-0.00002, +0.00067] | 0.486 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.491 | 0.502 | 0.2515 | 0.2508 | [-0.00179, +0.00288] | 0.511 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,794 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.521 | 0.2494 | 0.6923 | 0.514 | 0.0002 | 0.029 | 0.613 | 0.57 |
| lgbm | 0.517 | 0.2490 | 0.6911 | 0.515 | 0.0017 | 0.051 | 0.584 | 0.32 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.196 | 0.026 | 39 |
| 0.2–0.3 | 0.271 | 0.312 | 1,312 |
| 0.3–0.4 | 0.335 | 0.357 | 345 |
| 0.4–0.5 | 0.477 | 0.478 | 77,585 |
| 0.5–0.6 | 0.514 | 0.484 | 18,511 |
| 0.6–0.7 | 0.607 | 1.000 | 2 |

## 15m (15 นาที)

- Test rows: 97,784 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6926 | – | – | – | – | – |
| logreg | 0.504 | 0.2503 | 0.6938 | 0.502 | -0.0023 | 0.027 | 0.526 | -0.94 |
| lgbm | 0.511 | 0.2499 | 0.6929 | 0.507 | -0.0006 | 0.039 | 0.558 | -0.40 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.278 | 0.191 | 157 |
| 0.3–0.4 | 0.365 | 0.425 | 1,610 |
| 0.4–0.5 | 0.479 | 0.483 | 80,157 |
| 0.5–0.6 | 0.521 | 0.472 | 15,852 |
| 0.6–0.7 | 0.607 | 1.000 | 8 |

## 1h (1 ชั่วโมง)

- Test rows: 97,739 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6928 | – | – | – | – | – |
| logreg | 0.496 | 0.2501 | 0.6934 | 0.486 | -0.0012 | 0.013 | 0.503 | -2.48 |
| lgbm | 0.504 | 0.2507 | 0.6946 | 0.501 | -0.0034 | 0.074 | 0.516 | -0.52 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.396 | 0.000 | 3 |
| 0.4–0.5 | 0.491 | 0.490 | 76,454 |
| 0.5–0.6 | 0.506 | 0.443 | 21,282 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,797 over 250 days; share of "up": 0.476
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.502 | 0.2508 | 0.6947 | – | – | – | – | – |
| logreg | 0.491 | 0.2515 | 0.6962 | 0.511 | -0.0027 | 0.160 | 0.490 | -2.27 |
| lgbm | 0.480 | 0.2533 | 0.7001 | 0.478 | -0.0101 | 0.116 | 0.502 | -15.47 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.266 | 0.103 | 29 |
| 0.3–0.4 | 0.381 | 0.467 | 435 |
| 0.4–0.5 | 0.475 | 0.478 | 32,389 |
| 0.5–0.6 | 0.520 | 0.472 | 62,401 |
| 0.6–0.7 | 0.642 | 0.558 | 2,364 |
| 0.7–0.8 | 0.717 | 0.324 | 179 |
