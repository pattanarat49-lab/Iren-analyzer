# IREN probability backtest (alpaca data)

Generated 2026-12-08T07:49:14+00:00 · data 2024-12-09T14:30:00+00:00 → 2026-12-07T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.521 | 0.522 | 0.2487 | 0.2495 | [-0.00117, -0.00058] | 0.517 | 249 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.516 | 0.520 | 0.2494 | 0.2497 | [-0.00063, +0.00026] | 0.514 | 249 | ⚠️ **no proven edge** |
| 1h | logreg | 0.507 | 0.520 | 0.2500 | 0.2498 | [-0.00013, +0.00060] | 0.500 | 249 | ⚠️ **no proven edge** |
| eod | logreg | 0.518 | 0.486 | 0.2505 | 0.2503 | [-0.00275, +0.00315] | 0.527 | 249 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 96,629 over 249 days; share of "up": 0.478
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.522 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.522 | 0.2487 | 0.6905 | 0.518 | 0.0033 | 0.021 | 0.646 | 1.03 |
| lgbm | 0.521 | 0.2487 | 0.6904 | 0.517 | 0.0034 | 0.052 | 0.578 | 0.87 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.194 | 0.020 | 100 |
| 0.2–0.3 | 0.236 | 0.169 | 699 |
| 0.3–0.4 | 0.368 | 0.397 | 141 |
| 0.4–0.5 | 0.477 | 0.476 | 71,658 |
| 0.5–0.6 | 0.513 | 0.498 | 24,021 |
| 0.6–0.7 | 0.604 | 0.600 | 10 |

## 15m (15 นาที)

- Test rows: 96,619 over 249 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.517 | 0.2495 | 0.6921 | 0.512 | 0.0008 | 0.019 | 0.576 | 1.09 |
| lgbm | 0.516 | 0.2494 | 0.6920 | 0.514 | 0.0009 | 0.032 | 0.558 | 0.86 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.290 | 0.118 | 102 |
| 0.3–0.4 | 0.361 | 0.390 | 1,179 |
| 0.4–0.5 | 0.482 | 0.479 | 75,652 |
| 0.5–0.6 | 0.514 | 0.491 | 19,682 |
| 0.6–0.7 | 0.604 | 0.000 | 4 |

## 1h (1 ชั่วโมง)

- Test rows: 96,574 over 249 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.507 | 0.2500 | 0.6931 | 0.500 | -0.0009 | 0.008 | 0.563 | 4.63 |
| lgbm | 0.511 | 0.2501 | 0.6933 | 0.506 | -0.0012 | 0.023 | 0.529 | 2.33 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.380 | 0.182 | 22 |
| 0.4–0.5 | 0.491 | 0.481 | 69,630 |
| 0.5–0.6 | 0.507 | 0.476 | 26,922 |

## eod (จบวัน (ราคาปิด))

- Test rows: 96,633 over 249 days; share of "up": 0.468
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.486 | 0.2503 | 0.6938 | – | – | – | – | – |
| logreg | 0.518 | 0.2505 | 0.6942 | 0.527 | -0.0007 | 0.246 | 0.539 | 12.95 |
| lgbm | 0.486 | 0.2531 | 0.6996 | 0.485 | -0.0111 | 0.132 | 0.490 | -11.50 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.176 | 0.000 | 16 |
| 0.2–0.3 | 0.267 | 0.342 | 76 |
| 0.3–0.4 | 0.377 | 0.481 | 2,727 |
| 0.4–0.5 | 0.474 | 0.446 | 43,556 |
| 0.5–0.6 | 0.531 | 0.484 | 47,217 |
| 0.6–0.7 | 0.627 | 0.520 | 3,016 |
| 0.7–0.8 | 0.710 | 0.800 | 25 |
