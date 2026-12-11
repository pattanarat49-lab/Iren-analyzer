# IREN probability backtest (alpaca data)

Generated 2026-12-11T11:41:10+00:00 · data 2024-12-11T14:30:00+00:00 → 2026-12-10T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.522 | 0.2487 | 0.2495 | [-0.00110, -0.00058] | 0.517 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.514 | 0.520 | 0.2494 | 0.2497 | [-0.00064, +0.00007] | 0.513 | 250 | ⚠️ **no proven edge** |
| 1h | lgbm | 0.508 | 0.519 | 0.2501 | 0.2498 | [-0.00038, +0.00113] | 0.507 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.516 | 0.481 | 0.2506 | 0.2505 | [-0.00287, +0.00328] | 0.525 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,035 over 250 days; share of "up": 0.478
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.522 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.523 | 0.2488 | 0.6906 | 0.517 | 0.0030 | 0.020 | 0.656 | 1.05 |
| lgbm | 0.520 | 0.2487 | 0.6904 | 0.517 | 0.0034 | 0.032 | 0.616 | 0.86 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.200 | 1.000 | 1 |
| 0.2–0.3 | 0.241 | 0.161 | 822 |
| 0.3–0.4 | 0.365 | 0.330 | 103 |
| 0.4–0.5 | 0.479 | 0.477 | 76,737 |
| 0.5–0.6 | 0.512 | 0.497 | 19,366 |
| 0.6–0.7 | 0.606 | 0.500 | 6 |

## 15m (15 นาที)

- Test rows: 97,025 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.516 | 0.2496 | 0.6923 | 0.507 | 0.0004 | 0.021 | 0.569 | 0.83 |
| lgbm | 0.514 | 0.2494 | 0.6919 | 0.513 | 0.0012 | 0.022 | 0.588 | 0.55 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.290 | 0.144 | 167 |
| 0.3–0.4 | 0.362 | 0.362 | 674 |
| 0.4–0.5 | 0.483 | 0.482 | 81,945 |
| 0.5–0.6 | 0.520 | 0.480 | 14,239 |

## 1h (1 ชั่วโมง)

- Test rows: 96,981 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.503 | 0.2501 | 0.6934 | 0.497 | -0.0013 | 0.007 | 0.583 | 0.88 |
| lgbm | 0.508 | 0.2501 | 0.6933 | 0.507 | -0.0011 | 0.022 | 0.518 | 0.48 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.351 | 0.542 | 594 |
| 0.4–0.5 | 0.488 | 0.479 | 64,745 |
| 0.5–0.6 | 0.512 | 0.482 | 31,492 |
| 0.6–0.7 | 0.627 | 0.600 | 150 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,039 over 250 days; share of "up": 0.471
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.481 | 0.2505 | 0.6941 | – | – | – | – | – |
| logreg | 0.516 | 0.2506 | 0.6945 | 0.525 | -0.0006 | 0.225 | 0.548 | 11.30 |
| lgbm | 0.492 | 0.2520 | 0.6972 | 0.488 | -0.0060 | 0.137 | 0.520 | -6.58 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.176 | 0.000 | 6 |
| 0.2–0.3 | 0.262 | 0.345 | 148 |
| 0.3–0.4 | 0.373 | 0.470 | 3,998 |
| 0.4–0.5 | 0.476 | 0.453 | 43,528 |
| 0.5–0.6 | 0.528 | 0.486 | 45,741 |
| 0.6–0.7 | 0.631 | 0.494 | 3,485 |
| 0.7–0.8 | 0.761 | 0.759 | 133 |
