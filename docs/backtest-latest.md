# IREN probability backtest (alpaca data)

Generated 2026-12-16T09:57:38+00:00 · data 2024-12-16T14:30:00+00:00 → 2026-12-15T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.518 | 0.523 | 0.2488 | 0.2495 | [-0.00099, -0.00046] | 0.515 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.517 | 0.520 | 0.2494 | 0.2497 | [-0.00063, +0.00020] | 0.512 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.507 | 0.521 | 0.2499 | 0.2498 | [-0.00031, +0.00059] | 0.504 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.526 | 0.507 | 0.2503 | 0.2504 | [-0.00310, +0.00310] | 0.532 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,188 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.523 | 0.2488 | 0.6906 | 0.517 | 0.0028 | 0.029 | 0.609 | 0.81 |
| lgbm | 0.518 | 0.2488 | 0.6905 | 0.515 | 0.0030 | 0.032 | 0.612 | 0.60 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.196 | 0.167 | 66 |
| 0.2–0.3 | 0.238 | 0.205 | 925 |
| 0.3–0.4 | 0.365 | 0.388 | 98 |
| 0.4–0.5 | 0.477 | 0.478 | 77,072 |
| 0.5–0.6 | 0.513 | 0.489 | 19,014 |
| 0.6–0.7 | 0.604 | 0.385 | 13 |

## 15m (15 นาที)

- Test rows: 97,178 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.516 | 0.2496 | 0.6923 | 0.506 | 0.0003 | 0.029 | 0.562 | 0.55 |
| lgbm | 0.517 | 0.2494 | 0.6920 | 0.512 | 0.0009 | 0.033 | 0.572 | 0.87 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.283 | 0.107 | 196 |
| 0.3–0.4 | 0.361 | 0.396 | 959 |
| 0.4–0.5 | 0.481 | 0.481 | 84,184 |
| 0.5–0.6 | 0.527 | 0.485 | 11,822 |
| 0.6–0.7 | 0.609 | 0.588 | 17 |

## 1h (1 ชั่วโมง)

- Test rows: 97,134 over 250 days; share of "up": 0.479
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.507 | 0.2499 | 0.6930 | 0.504 | -0.0006 | 0.015 | 0.547 | 1.04 |
| lgbm | 0.508 | 0.2503 | 0.6938 | 0.505 | -0.0022 | 0.029 | 0.507 | 1.06 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.380 | 0.200 | 30 |
| 0.4–0.5 | 0.490 | 0.477 | 58,296 |
| 0.5–0.6 | 0.505 | 0.482 | 38,808 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,192 over 250 days; share of "up": 0.469
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.507 | 0.2504 | 0.6940 | – | – | – | – | – |
| logreg | 0.526 | 0.2503 | 0.6939 | 0.532 | 0.0005 | 0.219 | 0.554 | 14.46 |
| lgbm | 0.494 | 0.2519 | 0.6971 | 0.492 | -0.0059 | 0.140 | 0.524 | -3.03 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.268 | 0.312 | 160 |
| 0.3–0.4 | 0.376 | 0.443 | 2,010 |
| 0.4–0.5 | 0.476 | 0.442 | 45,074 |
| 0.5–0.6 | 0.528 | 0.496 | 45,924 |
| 0.6–0.7 | 0.629 | 0.487 | 3,919 |
| 0.7–0.8 | 0.717 | 0.400 | 105 |
