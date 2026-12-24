# IREN probability backtest (alpaca data)

Generated 2026-12-24T02:52:40+00:00 · data 2024-12-23T14:54:00+00:00 → 2026-12-23T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.524 | 0.2488 | 0.2495 | [-0.00095, -0.00026] | 0.517 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.514 | 0.520 | 0.2496 | 0.2497 | [-0.00057, +0.00046] | 0.511 | 250 | ⚠️ **no proven edge** |
| 1h | lgbm | 0.519 | 0.521 | 0.2501 | 0.2498 | [-0.00065, +0.00120] | 0.510 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.503 | 0.489 | 0.2506 | 0.2507 | [-0.00247, +0.00225] | 0.520 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,669 over 250 days; share of "up": 0.476
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.524 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.522 | 0.2490 | 0.6910 | 0.516 | 0.0020 | 0.027 | 0.626 | 0.78 |
| lgbm | 0.520 | 0.2488 | 0.6907 | 0.517 | 0.0025 | 0.030 | 0.621 | 0.66 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.198 | 0.000 | 3 |
| 0.2–0.3 | 0.258 | 0.272 | 1,286 |
| 0.3–0.4 | 0.356 | 0.325 | 126 |
| 0.4–0.5 | 0.478 | 0.476 | 75,128 |
| 0.5–0.6 | 0.513 | 0.492 | 21,125 |
| 0.6–0.7 | 0.605 | 1.000 | 1 |

## 15m (15 นาที)

- Test rows: 97,659 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.508 | 0.2499 | 0.6930 | 0.506 | -0.0010 | 0.025 | 0.510 | -0.05 |
| lgbm | 0.514 | 0.2496 | 0.6924 | 0.511 | 0.0002 | 0.032 | 0.575 | -0.01 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.285 | 0.315 | 248 |
| 0.3–0.4 | 0.360 | 0.394 | 1,250 |
| 0.4–0.5 | 0.479 | 0.479 | 71,499 |
| 0.5–0.6 | 0.515 | 0.487 | 24,662 |

## 1h (1 ชั่วโมง)

- Test rows: 97,614 over 250 days; share of "up": 0.479
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.504 | 0.2502 | 0.6935 | 0.499 | -0.0015 | 0.024 | 0.472 | 1.56 |
| lgbm | 0.519 | 0.2501 | 0.6933 | 0.510 | -0.0011 | 0.032 | 0.536 | 3.45 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.296 | 0.667 | 18 |
| 0.3–0.4 | 0.351 | 0.538 | 943 |
| 0.4–0.5 | 0.488 | 0.471 | 69,802 |
| 0.5–0.6 | 0.518 | 0.496 | 26,636 |
| 0.6–0.7 | 0.631 | 0.484 | 215 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,673 over 250 days; share of "up": 0.471
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.489 | 0.2507 | 0.6945 | – | – | – | – | – |
| logreg | 0.503 | 0.2506 | 0.6944 | 0.520 | 0.0004 | 0.176 | 0.540 | 2.96 |
| lgbm | 0.506 | 0.2517 | 0.6965 | 0.495 | -0.0038 | 0.145 | 0.519 | -3.56 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.233 | 0.627 | 153 |
| 0.3–0.4 | 0.384 | 0.394 | 680 |
| 0.4–0.5 | 0.478 | 0.458 | 36,741 |
| 0.5–0.6 | 0.525 | 0.474 | 57,692 |
| 0.6–0.7 | 0.624 | 0.595 | 2,280 |
| 0.7–0.8 | 0.730 | 0.378 | 127 |
