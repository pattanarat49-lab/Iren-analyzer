# IREN probability backtest (alpaca data)

Generated 2026-12-02T17:40:42+00:00 · data 2024-12-02T14:30:00+00:00 → 2026-12-02T17:37:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.519 | 0.520 | 0.2487 | 0.2496 | [-0.00116, -0.00060] | 0.517 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.518 | 0.518 | 0.2494 | 0.2497 | [-0.00066, +0.00018] | 0.516 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.514 | 0.518 | 0.2498 | 0.2498 | [-0.00022, +0.00035] | 0.506 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.522 | 0.490 | 0.2506 | 0.2502 | [-0.00271, +0.00374] | 0.532 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 96,796 over 250 days; share of "up": 0.480
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2496 | 0.6924 | – | – | – | – | – |
| logreg | 0.522 | 0.2488 | 0.6907 | 0.518 | 0.0031 | 0.020 | 0.641 | 1.11 |
| lgbm | 0.519 | 0.2487 | 0.6904 | 0.517 | 0.0035 | 0.039 | 0.599 | 0.94 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.182 | 0.090 | 111 |
| 0.2–0.3 | 0.233 | 0.144 | 666 |
| 0.3–0.4 | 0.373 | 0.378 | 172 |
| 0.4–0.5 | 0.478 | 0.478 | 72,688 |
| 0.5–0.6 | 0.513 | 0.498 | 23,154 |
| 0.6–0.7 | 0.606 | 0.200 | 5 |

## 15m (15 นาที)

- Test rows: 96,786 over 250 days; share of "up": 0.482
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.518 | 0.2497 | 0.6926 | – | – | – | – | – |
| logreg | 0.517 | 0.2495 | 0.6921 | 0.509 | 0.0008 | 0.020 | 0.578 | 0.94 |
| lgbm | 0.518 | 0.2494 | 0.6920 | 0.516 | 0.0012 | 0.030 | 0.569 | 1.30 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.291 | 0.068 | 59 |
| 0.3–0.4 | 0.359 | 0.387 | 1,231 |
| 0.4–0.5 | 0.482 | 0.478 | 74,313 |
| 0.5–0.6 | 0.512 | 0.500 | 21,183 |

## 1h (1 ชั่วโมง)

- Test rows: 96,741 over 250 days; share of "up": 0.482
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.518 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.514 | 0.2498 | 0.6928 | 0.506 | -0.0002 | 0.004 | 0.604 | 3.06 |
| lgbm | 0.512 | 0.2501 | 0.6934 | 0.504 | -0.0014 | 0.024 | 0.542 | 3.32 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.377 | 0.556 | 144 |
| 0.4–0.5 | 0.493 | 0.483 | 90,511 |
| 0.5–0.6 | 0.503 | 0.468 | 6,086 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,012 over 250 days; share of "up": 0.473
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.490 | 0.2502 | 0.6935 | – | – | – | – | – |
| logreg | 0.522 | 0.2506 | 0.6945 | 0.532 | -0.0017 | 0.227 | 0.533 | 15.95 |
| lgbm | 0.498 | 0.2526 | 0.6985 | 0.494 | -0.0095 | 0.196 | 0.503 | -6.51 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.163 | 0.094 | 32 |
| 0.2–0.3 | 0.269 | 0.364 | 214 |
| 0.3–0.4 | 0.369 | 0.463 | 3,216 |
| 0.4–0.5 | 0.474 | 0.447 | 42,140 |
| 0.5–0.6 | 0.527 | 0.498 | 47,263 |
| 0.6–0.7 | 0.623 | 0.471 | 4,054 |
| 0.7–0.8 | 0.718 | 0.301 | 93 |
