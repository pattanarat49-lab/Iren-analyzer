# IREN probability backtest (alpaca data)

Generated 2026-12-09T06:56:01+00:00 · data 2024-12-09T14:30:00+00:00 → 2026-12-08T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.521 | 0.2487 | 0.2496 | [-0.00113, -0.00060] | 0.517 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.516 | 0.520 | 0.2494 | 0.2497 | [-0.00067, +0.00026] | 0.514 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.506 | 0.519 | 0.2500 | 0.2498 | [-0.00014, +0.00063] | 0.500 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.516 | 0.484 | 0.2505 | 0.2503 | [-0.00282, +0.00323] | 0.526 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,008 over 250 days; share of "up": 0.479
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2496 | 0.6923 | – | – | – | – | – |
| logreg | 0.522 | 0.2487 | 0.6905 | 0.518 | 0.0033 | 0.021 | 0.646 | 1.02 |
| lgbm | 0.520 | 0.2487 | 0.6904 | 0.517 | 0.0035 | 0.052 | 0.578 | 0.86 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.194 | 0.020 | 100 |
| 0.2–0.3 | 0.236 | 0.168 | 702 |
| 0.3–0.4 | 0.368 | 0.397 | 141 |
| 0.4–0.5 | 0.477 | 0.476 | 72,032 |
| 0.5–0.6 | 0.513 | 0.498 | 24,023 |
| 0.6–0.7 | 0.604 | 0.600 | 10 |

## 15m (15 นาที)

- Test rows: 96,998 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.517 | 0.2495 | 0.6921 | 0.511 | 0.0007 | 0.019 | 0.574 | 1.06 |
| lgbm | 0.516 | 0.2494 | 0.6920 | 0.514 | 0.0009 | 0.032 | 0.558 | 0.83 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.290 | 0.118 | 102 |
| 0.3–0.4 | 0.361 | 0.389 | 1,182 |
| 0.4–0.5 | 0.481 | 0.480 | 76,025 |
| 0.5–0.6 | 0.514 | 0.491 | 19,685 |
| 0.6–0.7 | 0.604 | 0.000 | 4 |

## 1h (1 ชั่วโมง)

- Test rows: 96,954 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.506 | 0.2500 | 0.6931 | 0.500 | -0.0009 | 0.008 | 0.563 | 4.48 |
| lgbm | 0.511 | 0.2501 | 0.6933 | 0.505 | -0.0012 | 0.023 | 0.529 | 2.18 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.380 | 0.182 | 22 |
| 0.4–0.5 | 0.491 | 0.483 | 70,010 |
| 0.5–0.6 | 0.507 | 0.476 | 26,922 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,012 over 250 days; share of "up": 0.470
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.484 | 0.2503 | 0.6938 | – | – | – | – | – |
| logreg | 0.516 | 0.2505 | 0.6943 | 0.526 | -0.0007 | 0.245 | 0.539 | 12.28 |
| lgbm | 0.484 | 0.2531 | 0.6997 | 0.484 | -0.0110 | 0.132 | 0.490 | -12.14 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.176 | 0.000 | 16 |
| 0.2–0.3 | 0.267 | 0.342 | 76 |
| 0.3–0.4 | 0.377 | 0.481 | 2,727 |
| 0.4–0.5 | 0.474 | 0.450 | 43,922 |
| 0.5–0.6 | 0.531 | 0.484 | 47,230 |
| 0.6–0.7 | 0.627 | 0.520 | 3,016 |
| 0.7–0.8 | 0.710 | 0.800 | 25 |
