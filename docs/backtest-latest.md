# IREN probability backtest (alpaca data)

Generated 2026-12-04T11:10:50+00:00 · data 2024-12-04T14:30:00+00:00 → 2026-12-03T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.521 | 0.2488 | 0.2496 | [-0.00108, -0.00049] | 0.516 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.516 | 0.519 | 0.2493 | 0.2497 | [-0.00075, +0.00009] | 0.516 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.504 | 0.519 | 0.2499 | 0.2498 | [-0.00021, +0.00044] | 0.496 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.518 | 0.449 | 0.2511 | 0.2506 | [-0.00270, +0.00403] | 0.529 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 96,994 over 250 days; share of "up": 0.479
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2496 | 0.6923 | – | – | – | – | – |
| logreg | 0.523 | 0.2488 | 0.6906 | 0.518 | 0.0032 | 0.024 | 0.625 | 1.11 |
| lgbm | 0.520 | 0.2488 | 0.6906 | 0.516 | 0.0032 | 0.045 | 0.581 | 0.91 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.188 | 0.049 | 122 |
| 0.2–0.3 | 0.234 | 0.162 | 650 |
| 0.3–0.4 | 0.372 | 0.389 | 162 |
| 0.4–0.5 | 0.477 | 0.476 | 71,358 |
| 0.5–0.6 | 0.514 | 0.499 | 24,670 |
| 0.6–0.7 | 0.606 | 0.344 | 32 |

## 15m (15 นาที)

- Test rows: 96,984 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.516 | 0.2495 | 0.6921 | 0.510 | 0.0007 | 0.021 | 0.567 | 1.00 |
| lgbm | 0.516 | 0.2493 | 0.6918 | 0.516 | 0.0014 | 0.024 | 0.604 | 0.93 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.294 | 0.152 | 99 |
| 0.3–0.4 | 0.355 | 0.385 | 1,231 |
| 0.4–0.5 | 0.482 | 0.479 | 72,081 |
| 0.5–0.6 | 0.514 | 0.494 | 23,573 |

## 1h (1 ชั่วโมง)

- Test rows: 96,939 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.504 | 0.2499 | 0.6930 | 0.496 | -0.0005 | 0.004 | 0.599 | 2.13 |
| lgbm | 0.514 | 0.2501 | 0.6934 | 0.502 | -0.0013 | 0.031 | 0.506 | 2.69 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.391 | 0.586 | 87 |
| 0.4–0.5 | 0.492 | 0.486 | 75,071 |
| 0.5–0.6 | 0.504 | 0.466 | 21,781 |

## eod (จบวัน (ราคาปิด))

- Test rows: 96,998 over 250 days; share of "up": 0.469
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.449 | 0.2506 | 0.6943 | – | – | – | – | – |
| logreg | 0.518 | 0.2511 | 0.6955 | 0.529 | -0.0020 | 0.206 | 0.540 | 13.62 |
| lgbm | 0.483 | 0.2531 | 0.6994 | 0.482 | -0.0099 | 0.162 | 0.482 | -11.62 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.165 | 0.318 | 44 |
| 0.2–0.3 | 0.272 | 0.375 | 259 |
| 0.3–0.4 | 0.374 | 0.463 | 3,366 |
| 0.4–0.5 | 0.474 | 0.445 | 39,912 |
| 0.5–0.6 | 0.528 | 0.493 | 49,477 |
| 0.6–0.7 | 0.626 | 0.432 | 3,839 |
| 0.7–0.8 | 0.720 | 0.208 | 101 |
