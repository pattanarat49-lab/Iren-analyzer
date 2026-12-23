# IREN probability backtest (alpaca data)

Generated 2026-12-23T02:41:39+00:00 · data 2024-12-23T14:30:00+00:00 → 2026-12-22T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.521 | 0.524 | 0.2489 | 0.2495 | [-0.00090, -0.00027] | 0.516 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.513 | 0.520 | 0.2496 | 0.2497 | [-0.00054, +0.00063] | 0.512 | 250 | ⚠️ **no proven edge** |
| 1h | lgbm | 0.515 | 0.521 | 0.2500 | 0.2498 | [-0.00063, +0.00129] | 0.510 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.508 | 0.489 | 0.2507 | 0.2505 | [-0.00271, +0.00310] | 0.529 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,448 over 250 days; share of "up": 0.476
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.524 | 0.2495 | 0.6921 | – | – | – | – | – |
| logreg | 0.523 | 0.2490 | 0.6910 | 0.515 | 0.0020 | 0.029 | 0.617 | 0.80 |
| lgbm | 0.521 | 0.2489 | 0.6908 | 0.516 | 0.0024 | 0.034 | 0.603 | 0.62 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.195 | 0.159 | 63 |
| 0.2–0.3 | 0.253 | 0.276 | 1,180 |
| 0.3–0.4 | 0.366 | 0.381 | 155 |
| 0.4–0.5 | 0.478 | 0.476 | 78,245 |
| 0.5–0.6 | 0.511 | 0.492 | 17,805 |

## 15m (15 นาที)

- Test rows: 97,438 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.515 | 0.2498 | 0.6928 | 0.507 | -0.0005 | 0.030 | 0.535 | 0.65 |
| lgbm | 0.513 | 0.2496 | 0.6924 | 0.512 | 0.0002 | 0.032 | 0.574 | 0.21 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.281 | 0.280 | 218 |
| 0.3–0.4 | 0.356 | 0.419 | 1,443 |
| 0.4–0.5 | 0.477 | 0.479 | 69,504 |
| 0.5–0.6 | 0.514 | 0.487 | 26,273 |

## 1h (1 ชั่วโมง)

- Test rows: 97,393 over 250 days; share of "up": 0.479
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.521 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.507 | 0.2501 | 0.6934 | 0.506 | -0.0014 | 0.035 | 0.454 | 0.94 |
| lgbm | 0.515 | 0.2500 | 0.6931 | 0.510 | -0.0009 | 0.056 | 0.536 | 3.09 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.299 | 0.667 | 3 |
| 0.3–0.4 | 0.360 | 0.556 | 933 |
| 0.4–0.5 | 0.488 | 0.474 | 70,777 |
| 0.5–0.6 | 0.520 | 0.487 | 25,433 |
| 0.6–0.7 | 0.645 | 0.583 | 247 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,452 over 250 days; share of "up": 0.469
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.489 | 0.2505 | 0.6942 | – | – | – | – | – |
| logreg | 0.508 | 0.2507 | 0.6948 | 0.529 | -0.0008 | 0.209 | 0.541 | 5.95 |
| lgbm | 0.502 | 0.2512 | 0.6957 | 0.500 | -0.0028 | 0.190 | 0.510 | 1.05 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.281 | 0.490 | 200 |
| 0.3–0.4 | 0.372 | 0.441 | 2,755 |
| 0.4–0.5 | 0.476 | 0.451 | 35,437 |
| 0.5–0.6 | 0.526 | 0.480 | 55,425 |
| 0.6–0.7 | 0.625 | 0.508 | 3,487 |
| 0.7–0.8 | 0.739 | 0.413 | 143 |
| 0.8–0.9 | 0.805 | 0.200 | 5 |
