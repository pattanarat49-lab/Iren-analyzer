# IREN probability backtest (alpaca data)

Generated 2026-12-12T11:56:08+00:00 · data 2024-12-12T14:30:00+00:00 → 2026-12-11T21:55:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.520 | 0.522 | 0.2487 | 0.2495 | [-0.00108, -0.00052] | 0.517 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.520 | 0.520 | 0.2493 | 0.2497 | [-0.00078, +0.00014] | 0.515 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.501 | 0.520 | 0.2501 | 0.2498 | [-0.00012, +0.00067] | 0.499 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.522 | 0.482 | 0.2504 | 0.2504 | [-0.00265, +0.00284] | 0.533 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,070 over 250 days; share of "up": 0.478
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.522 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.522 | 0.2489 | 0.6909 | 0.518 | 0.0026 | 0.019 | 0.656 | 0.95 |
| lgbm | 0.520 | 0.2487 | 0.6905 | 0.517 | 0.0032 | 0.042 | 0.591 | 0.61 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.199 | 0.000 | 3 |
| 0.2–0.3 | 0.242 | 0.172 | 841 |
| 0.3–0.4 | 0.361 | 0.384 | 138 |
| 0.4–0.5 | 0.478 | 0.478 | 77,364 |
| 0.5–0.6 | 0.516 | 0.494 | 18,723 |
| 0.6–0.7 | 0.600 | 1.000 | 1 |

## 15m (15 นาที)

- Test rows: 97,066 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2497 | 0.6925 | – | – | – | – | – |
| logreg | 0.514 | 0.2496 | 0.6924 | 0.506 | 0.0002 | 0.022 | 0.567 | 0.54 |
| lgbm | 0.520 | 0.2493 | 0.6918 | 0.515 | 0.0013 | 0.031 | 0.586 | 1.46 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.276 | 0.142 | 247 |
| 0.3–0.4 | 0.364 | 0.419 | 1,080 |
| 0.4–0.5 | 0.481 | 0.478 | 78,301 |
| 0.5–0.6 | 0.518 | 0.500 | 17,427 |
| 0.6–0.7 | 0.607 | 0.818 | 11 |

## 1h (1 ชั่วโมง)

- Test rows: 97,059 over 250 days; share of "up": 0.480
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.520 | 0.2498 | 0.6927 | – | – | – | – | – |
| logreg | 0.501 | 0.2501 | 0.6933 | 0.499 | -0.0011 | 0.008 | 0.550 | 0.44 |
| lgbm | 0.512 | 0.2503 | 0.6938 | 0.505 | -0.0022 | 0.018 | 0.409 | 2.15 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.373 | 0.382 | 34 |
| 0.4–0.5 | 0.490 | 0.483 | 57,925 |
| 0.5–0.6 | 0.505 | 0.477 | 39,100 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,062 over 250 days; share of "up": 0.471
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.482 | 0.2504 | 0.6939 | – | – | – | – | – |
| logreg | 0.522 | 0.2504 | 0.6941 | 0.533 | -0.0002 | 0.180 | 0.537 | 15.77 |
| lgbm | 0.493 | 0.2518 | 0.6968 | 0.492 | -0.0056 | 0.135 | 0.524 | -2.12 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.274 | 0.331 | 151 |
| 0.3–0.4 | 0.374 | 0.478 | 3,543 |
| 0.4–0.5 | 0.478 | 0.446 | 44,751 |
| 0.5–0.6 | 0.528 | 0.493 | 45,597 |
| 0.6–0.7 | 0.624 | 0.484 | 3,012 |
| 0.7–0.8 | 0.706 | 0.750 | 8 |
