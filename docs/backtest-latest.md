# IREN probability backtest (alpaca data)

Generated 2026-12-18T01:37:51+00:00 · data 2024-12-17T13:55:00+00:00 → 2026-12-17T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.521 | 0.523 | 0.2488 | 0.2495 | [-0.00101, -0.00047] | 0.515 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.516 | 0.520 | 0.2495 | 0.2497 | [-0.00062, +0.00026] | 0.512 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.507 | 0.520 | 0.2499 | 0.2498 | [-0.00029, +0.00047] | 0.505 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.520 | 0.513 | 0.2501 | 0.2504 | [-0.00290, +0.00245] | 0.529 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,316 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.524 | 0.2490 | 0.6911 | 0.517 | 0.0021 | 0.028 | 0.616 | 0.89 |
| lgbm | 0.521 | 0.2488 | 0.6906 | 0.515 | 0.0030 | 0.038 | 0.601 | 0.76 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.191 | 0.164 | 110 |
| 0.2–0.3 | 0.250 | 0.232 | 1,010 |
| 0.3–0.4 | 0.369 | 0.355 | 107 |
| 0.4–0.5 | 0.478 | 0.477 | 78,217 |
| 0.5–0.6 | 0.513 | 0.494 | 17,872 |

## 15m (15 นาที)

- Test rows: 97,306 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.509 | 0.2499 | 0.6929 | 0.504 | -0.0007 | 0.027 | 0.523 | 0.04 |
| lgbm | 0.516 | 0.2495 | 0.6921 | 0.512 | 0.0007 | 0.047 | 0.565 | 0.71 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.280 | 0.110 | 209 |
| 0.3–0.4 | 0.366 | 0.388 | 1,094 |
| 0.4–0.5 | 0.481 | 0.481 | 82,574 |
| 0.5–0.6 | 0.526 | 0.488 | 13,291 |
| 0.6–0.7 | 0.619 | 0.529 | 138 |

## 1h (1 ชั่วโมง)

- Test rows: 97,261 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.507 | 0.2499 | 0.6930 | 0.505 | -0.0004 | 0.007 | 0.524 | 1.49 |
| lgbm | 0.520 | 0.2502 | 0.6935 | 0.513 | -0.0014 | 0.054 | 0.534 | 3.94 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.4–0.5 | 0.492 | 0.483 | 77,388 |
| 0.5–0.6 | 0.510 | 0.469 | 19,873 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,320 over 250 days; share of "up": 0.471
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.513 | 0.2504 | 0.6939 | – | – | – | – | – |
| logreg | 0.520 | 0.2501 | 0.6933 | 0.529 | 0.0011 | 0.181 | 0.551 | 13.91 |
| lgbm | 0.505 | 0.2515 | 0.6963 | 0.505 | -0.0046 | 0.219 | 0.521 | 1.66 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.261 | 0.237 | 38 |
| 0.3–0.4 | 0.378 | 0.434 | 1,235 |
| 0.4–0.5 | 0.475 | 0.448 | 44,685 |
| 0.5–0.6 | 0.526 | 0.491 | 48,076 |
| 0.6–0.7 | 0.626 | 0.513 | 3,259 |
| 0.7–0.8 | 0.719 | 0.444 | 27 |
