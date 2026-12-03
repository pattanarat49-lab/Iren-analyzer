# IREN probability backtest (alpaca data)

Generated 2026-12-03T21:40:53+00:00 · data 2024-12-03T14:30:00+00:00 → 2026-12-03T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.521 | 0.521 | 0.2487 | 0.2496 | [-0.00116, -0.00056] | 0.518 | 250 | ✅ edge |
| 15m | lgbm | 0.519 | 0.519 | 0.2494 | 0.2497 | [-0.00074, +0.00009] | 0.517 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.509 | 0.519 | 0.2499 | 0.2498 | [-0.00023, +0.00042] | 0.501 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.520 | 0.449 | 0.2509 | 0.2506 | [-0.00305, +0.00384] | 0.536 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 96,994 over 250 days; share of "up": 0.479
- Verdict: โมเดลดีกว่าการเดาแบบง่ายอย่างมีนัยสำคัญในการทดสอบย้อนหลังแบบ walk-forward

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2496 | 0.6923 | – | – | – | – | – |
| logreg | 0.522 | 0.2488 | 0.6906 | 0.518 | 0.0031 | 0.023 | 0.627 | 1.07 |
| lgbm | 0.521 | 0.2487 | 0.6904 | 0.518 | 0.0035 | 0.044 | 0.587 | 0.97 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.190 | 0.133 | 248 |
| 0.2–0.3 | 0.228 | 0.151 | 544 |
| 0.3–0.4 | 0.376 | 0.375 | 128 |
| 0.4–0.5 | 0.479 | 0.476 | 74,068 |
| 0.5–0.6 | 0.514 | 0.501 | 22,005 |
| 0.6–0.7 | 0.610 | 0.000 | 1 |

## 15m (15 นาที)

- Test rows: 96,984 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.516 | 0.2495 | 0.6921 | 0.511 | 0.0008 | 0.024 | 0.572 | 0.93 |
| lgbm | 0.519 | 0.2494 | 0.6918 | 0.517 | 0.0014 | 0.036 | 0.559 | 1.24 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.293 | 0.082 | 49 |
| 0.3–0.4 | 0.357 | 0.377 | 1,243 |
| 0.4–0.5 | 0.482 | 0.477 | 73,477 |
| 0.5–0.6 | 0.514 | 0.500 | 22,215 |

## 1h (1 ชั่วโมง)

- Test rows: 96,939 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.509 | 0.2499 | 0.6929 | 0.501 | -0.0004 | 0.005 | 0.641 | 3.46 |
| lgbm | 0.512 | 0.2501 | 0.6933 | 0.503 | -0.0011 | 0.028 | 0.507 | 2.81 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.377 | 0.579 | 133 |
| 0.4–0.5 | 0.492 | 0.482 | 76,130 |
| 0.5–0.6 | 0.504 | 0.478 | 20,676 |

## eod (จบวัน (ราคาปิด))

- Test rows: 96,998 over 250 days; share of "up": 0.469
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.449 | 0.2506 | 0.6943 | – | – | – | – | – |
| logreg | 0.520 | 0.2509 | 0.6951 | 0.536 | -0.0012 | 0.226 | 0.545 | 15.68 |
| lgbm | 0.490 | 0.2527 | 0.6987 | 0.490 | -0.0084 | 0.187 | 0.519 | -10.98 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.164 | 0.268 | 41 |
| 0.2–0.3 | 0.270 | 0.400 | 285 |
| 0.3–0.4 | 0.371 | 0.454 | 3,239 |
| 0.4–0.5 | 0.475 | 0.447 | 43,040 |
| 0.5–0.6 | 0.530 | 0.494 | 45,648 |
| 0.6–0.7 | 0.622 | 0.458 | 4,597 |
| 0.7–0.8 | 0.727 | 0.203 | 148 |
