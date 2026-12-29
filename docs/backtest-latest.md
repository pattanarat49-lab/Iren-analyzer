# IREN probability backtest (alpaca data)

Generated 2026-12-29T04:20:26+00:00 · data 2024-12-30T13:16:00+00:00 → 2026-12-28T21:00:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.517 | 0.523 | 0.2490 | 0.2495 | [-0.00085, -0.00012] | 0.514 | 249 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.507 | 0.519 | 0.2500 | 0.2497 | [-0.00024, +0.00077] | 0.503 | 249 | ⚠️ **no proven edge** |
| 1h | logreg | 0.499 | 0.517 | 0.2502 | 0.2499 | [-0.00010, +0.00069] | 0.490 | 249 | ⚠️ **no proven edge** |
| eod | logreg | 0.504 | 0.501 | 0.2505 | 0.2507 | [-0.00277, +0.00212] | 0.517 | 249 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,222 over 249 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.520 | 0.2492 | 0.6916 | 0.513 | 0.0013 | 0.031 | 0.608 | 0.56 |
| lgbm | 0.517 | 0.2490 | 0.6911 | 0.514 | 0.0020 | 0.037 | 0.599 | 0.35 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.198 | 0.062 | 16 |
| 0.2–0.3 | 0.255 | 0.287 | 1,371 |
| 0.3–0.4 | 0.375 | 0.450 | 129 |
| 0.4–0.5 | 0.477 | 0.479 | 76,431 |
| 0.5–0.6 | 0.514 | 0.486 | 19,237 |
| 0.6–0.7 | 0.606 | 0.421 | 38 |

## 15m (15 นาที)

- Test rows: 97,212 over 249 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6926 | – | – | – | – | – |
| logreg | 0.503 | 0.2502 | 0.6936 | 0.500 | -0.0019 | 0.027 | 0.525 | -0.98 |
| lgbm | 0.507 | 0.2500 | 0.6931 | 0.503 | -0.0010 | 0.036 | 0.559 | -1.00 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.282 | 0.220 | 191 |
| 0.3–0.4 | 0.361 | 0.421 | 1,174 |
| 0.4–0.5 | 0.479 | 0.487 | 81,905 |
| 0.5–0.6 | 0.524 | 0.459 | 13,910 |
| 0.6–0.7 | 0.612 | 0.688 | 32 |

## 1h (1 ชั่วโมง)

- Test rows: 97,169 over 249 days; share of "up": 0.483
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.517 | 0.2499 | 0.6929 | – | – | – | – | – |
| logreg | 0.499 | 0.2502 | 0.6935 | 0.490 | -0.0012 | 0.024 | 0.482 | -0.07 |
| lgbm | 0.512 | 0.2505 | 0.6943 | 0.515 | -0.0026 | 0.057 | 0.537 | 1.58 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.397 | 0.167 | 18 |
| 0.4–0.5 | 0.491 | 0.490 | 76,697 |
| 0.5–0.6 | 0.508 | 0.457 | 20,454 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,225 over 249 days; share of "up": 0.479
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.501 | 0.2507 | 0.6945 | – | – | – | – | – |
| logreg | 0.504 | 0.2505 | 0.6941 | 0.517 | 0.0010 | 0.183 | 0.530 | 5.08 |
| lgbm | 0.484 | 0.2522 | 0.6977 | 0.492 | -0.0060 | 0.107 | 0.516 | -14.68 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.267 | 0.326 | 46 |
| 0.3–0.4 | 0.382 | 0.474 | 958 |
| 0.4–0.5 | 0.474 | 0.466 | 34,149 |
| 0.5–0.6 | 0.523 | 0.484 | 59,709 |
| 0.6–0.7 | 0.632 | 0.551 | 2,208 |
| 0.7–0.8 | 0.727 | 0.368 | 155 |
