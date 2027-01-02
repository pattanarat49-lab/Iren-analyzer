# IREN probability backtest (alpaca data)

Generated 2027-01-02T02:49:16+00:00 · data 2025-01-02T14:13:00+00:00 → 2026-12-31T21:00:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.523 | 0.2491 | 0.2495 | [-0.00073, -0.00004] | 0.513 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.512 | 0.520 | 0.2499 | 0.2497 | [-0.00031, +0.00081] | 0.507 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.496 | 0.499 | 0.2502 | 0.2498 | [-0.00003, +0.00081] | 0.489 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.492 | 0.485 | 0.2517 | 0.2508 | [-0.00191, +0.00331] | 0.512 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,794 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.519 | 0.2493 | 0.6918 | 0.514 | 0.0008 | 0.031 | 0.612 | 0.35 |
| lgbm | 0.520 | 0.2491 | 0.6912 | 0.513 | 0.0016 | 0.043 | 0.579 | 0.61 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.264 | 0.312 | 1,485 |
| 0.3–0.4 | 0.347 | 0.371 | 232 |
| 0.4–0.5 | 0.477 | 0.476 | 75,949 |
| 0.5–0.6 | 0.513 | 0.490 | 20,126 |
| 0.6–0.7 | 0.603 | 1.000 | 2 |

## 15m (15 นาที)

- Test rows: 97,784 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6926 | – | – | – | – | – |
| logreg | 0.505 | 0.2503 | 0.6938 | 0.502 | -0.0024 | 0.029 | 0.523 | -0.71 |
| lgbm | 0.512 | 0.2499 | 0.6930 | 0.507 | -0.0009 | 0.040 | 0.555 | -0.15 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.277 | 0.312 | 240 |
| 0.3–0.4 | 0.361 | 0.417 | 1,478 |
| 0.4–0.5 | 0.478 | 0.482 | 78,225 |
| 0.5–0.6 | 0.519 | 0.478 | 17,825 |
| 0.6–0.7 | 0.613 | 0.875 | 16 |

## 1h (1 ชั่วโมง)

- Test rows: 97,739 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.499 | 0.2498 | 0.6928 | – | – | – | – | – |
| logreg | 0.496 | 0.2502 | 0.6936 | 0.489 | -0.0015 | 0.025 | 0.478 | -2.36 |
| lgbm | 0.510 | 0.2504 | 0.6939 | 0.508 | -0.0021 | 0.043 | 0.509 | 1.75 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.383 | 0.138 | 29 |
| 0.4–0.5 | 0.491 | 0.489 | 75,990 |
| 0.5–0.6 | 0.508 | 0.446 | 21,720 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,797 over 250 days; share of "up": 0.476
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.485 | 0.2508 | 0.6948 | – | – | – | – | – |
| logreg | 0.492 | 0.2517 | 0.6967 | 0.512 | -0.0034 | 0.162 | 0.492 | -1.44 |
| lgbm | 0.488 | 0.2536 | 0.7010 | 0.487 | -0.0110 | 0.140 | 0.504 | -9.55 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.268 | 0.343 | 102 |
| 0.3–0.4 | 0.375 | 0.444 | 1,393 |
| 0.4–0.5 | 0.476 | 0.478 | 31,622 |
| 0.5–0.6 | 0.521 | 0.475 | 61,582 |
| 0.6–0.7 | 0.642 | 0.496 | 2,833 |
| 0.7–0.8 | 0.725 | 0.352 | 264 |
| 0.8–0.9 | 0.802 | 0.000 | 1 |
