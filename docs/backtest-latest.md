# IREN probability backtest (alpaca data)

Generated 2026-12-31T02:53:59+00:00 · data 2024-12-30T14:54:00+00:00 → 2026-12-30T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.517 | 0.523 | 0.2491 | 0.2495 | [-0.00076, -0.00002] | 0.514 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.509 | 0.519 | 0.2501 | 0.2497 | [-0.00019, +0.00085] | 0.503 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.498 | 0.496 | 0.2503 | 0.2499 | [-0.00002, +0.00092] | 0.490 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.500 | 0.489 | 0.2511 | 0.2507 | [-0.00194, +0.00305] | 0.513 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,739 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.520 | 0.2493 | 0.6918 | 0.513 | 0.0009 | 0.033 | 0.603 | 0.43 |
| lgbm | 0.517 | 0.2491 | 0.6913 | 0.514 | 0.0016 | 0.057 | 0.567 | 0.34 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.191 | 0.069 | 72 |
| 0.2–0.3 | 0.267 | 0.319 | 1,365 |
| 0.3–0.4 | 0.345 | 0.375 | 208 |
| 0.4–0.5 | 0.477 | 0.479 | 76,380 |
| 0.5–0.6 | 0.515 | 0.486 | 19,714 |

## 15m (15 นาที)

- Test rows: 97,729 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6926 | – | – | – | – | – |
| logreg | 0.503 | 0.2505 | 0.6943 | 0.499 | -0.0030 | 0.025 | 0.515 | -0.80 |
| lgbm | 0.509 | 0.2501 | 0.6933 | 0.503 | -0.0013 | 0.053 | 0.532 | -0.72 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.288 | 0.152 | 165 |
| 0.3–0.4 | 0.373 | 0.424 | 1,359 |
| 0.4–0.5 | 0.476 | 0.484 | 73,133 |
| 0.5–0.6 | 0.517 | 0.478 | 23,036 |
| 0.6–0.7 | 0.609 | 0.694 | 36 |

## 1h (1 ชั่วโมง)

- Test rows: 97,685 over 250 days; share of "up": 0.482
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.496 | 0.2499 | 0.6929 | – | – | – | – | – |
| logreg | 0.498 | 0.2503 | 0.6937 | 0.490 | -0.0017 | 0.030 | 0.479 | -0.37 |
| lgbm | 0.509 | 0.2509 | 0.6951 | 0.507 | -0.0041 | 0.041 | 0.494 | 1.02 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.388 | 0.230 | 61 |
| 0.4–0.5 | 0.490 | 0.490 | 75,023 |
| 0.5–0.6 | 0.509 | 0.458 | 22,601 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,743 over 250 days; share of "up": 0.478
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.489 | 0.2507 | 0.6945 | – | – | – | – | – |
| logreg | 0.500 | 0.2511 | 0.6954 | 0.513 | -0.0016 | 0.192 | 0.509 | 2.64 |
| lgbm | 0.475 | 0.2529 | 0.6991 | 0.485 | -0.0087 | 0.108 | 0.511 | -16.86 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.263 | 0.357 | 56 |
| 0.3–0.4 | 0.384 | 0.455 | 628 |
| 0.4–0.5 | 0.478 | 0.471 | 36,596 |
| 0.5–0.6 | 0.521 | 0.479 | 57,960 |
| 0.6–0.7 | 0.649 | 0.563 | 2,289 |
| 0.7–0.8 | 0.726 | 0.364 | 214 |
