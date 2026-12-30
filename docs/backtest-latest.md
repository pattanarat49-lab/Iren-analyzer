# IREN probability backtest (alpaca data)

Generated 2026-12-30T02:54:37+00:00 · data 2024-12-30T13:16:00+00:00 → 2026-12-29T20:59:00+00:00

> For education only. Not financial advice. Past out-of-sample results do not guarantee
> future performance. No trading costs or slippage are modelled.

Method: expanding-window walk-forward (5 test blocks over the last 50 % of days), training
purged by label end time, calibration on the most recent 20 % of each training window,
baseline = the training window's base rate of "up". Edge requires the model's Brier score
to beat the baseline with 95 % confidence (day-block bootstrap) on at least 20 test days.

## Summary

| Horizon | Best model | Accuracy | Baseline acc. | Brier | Baseline Brier | Brier diff 95% CI | AUC | Test days | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 5m | lgbm | 0.517 | 0.523 | 0.2491 | 0.2495 | [-0.00081, -0.00005] | 0.514 | 250 | ⚠️ **no proven edge** |
| 15m | lgbm | 0.507 | 0.519 | 0.2500 | 0.2497 | [-0.00023, +0.00076] | 0.503 | 250 | ⚠️ **no proven edge** |
| 1h | logreg | 0.499 | 0.517 | 0.2502 | 0.2499 | [-0.00010, +0.00072] | 0.489 | 250 | ⚠️ **no proven edge** |
| eod | logreg | 0.504 | 0.501 | 0.2505 | 0.2507 | [-0.00265, +0.00226] | 0.517 | 250 | ⚠️ **no proven edge** |

## 5m (5 นาที)

- Test rows: 97,680 over 250 days; share of "up": 0.477
- Verdict: ความแม่นยำของโมเดลไม่สูงกว่าการเดาแบบง่าย

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.523 | 0.2495 | 0.6922 | – | – | – | – | – |
| logreg | 0.520 | 0.2492 | 0.6917 | 0.513 | 0.0011 | 0.031 | 0.606 | 0.57 |
| lgbm | 0.517 | 0.2491 | 0.6912 | 0.514 | 0.0018 | 0.037 | 0.597 | 0.34 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.198 | 0.062 | 16 |
| 0.2–0.3 | 0.256 | 0.298 | 1,445 |
| 0.3–0.4 | 0.375 | 0.450 | 129 |
| 0.4–0.5 | 0.477 | 0.479 | 76,787 |
| 0.5–0.6 | 0.514 | 0.486 | 19,265 |
| 0.6–0.7 | 0.606 | 0.421 | 38 |

## 15m (15 นาที)

- Test rows: 97,670 over 250 days; share of "up": 0.481
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.519 | 0.2497 | 0.6926 | – | – | – | – | – |
| logreg | 0.503 | 0.2503 | 0.6937 | 0.500 | -0.0021 | 0.028 | 0.522 | -0.98 |
| lgbm | 0.507 | 0.2500 | 0.6931 | 0.503 | -0.0010 | 0.037 | 0.556 | -1.04 |

Calibration (lgbm): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.282 | 0.220 | 191 |
| 0.3–0.4 | 0.361 | 0.423 | 1,224 |
| 0.4–0.5 | 0.479 | 0.487 | 82,289 |
| 0.5–0.6 | 0.524 | 0.458 | 13,934 |
| 0.6–0.7 | 0.612 | 0.688 | 32 |

## 1h (1 ชั่วโมง)

- Test rows: 97,626 over 250 days; share of "up": 0.483
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.517 | 0.2499 | 0.6929 | – | – | – | – | – |
| logreg | 0.499 | 0.2502 | 0.6935 | 0.489 | -0.0012 | 0.024 | 0.482 | -0.16 |
| lgbm | 0.512 | 0.2505 | 0.6943 | 0.515 | -0.0025 | 0.056 | 0.537 | 1.61 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.3–0.4 | 0.397 | 0.167 | 18 |
| 0.4–0.5 | 0.491 | 0.490 | 77,135 |
| 0.5–0.6 | 0.508 | 0.456 | 20,473 |

## eod (จบวัน (ราคาปิด))

- Test rows: 97,684 over 250 days; share of "up": 0.479
- Verdict: Brier score ของโมเดลไม่ได้ดีกว่าการเดาแบบง่าย (base rate) อย่างมีนัยสำคัญทางสถิติ

| Model | Accuracy | Brier | Log loss | AUC | Brier skill | Confident share (p≥0.55 or ≤0.45) | Confident accuracy | Mean signed fwd return (bp) |
|---|---|---|---|---|---|---|---|---|
| baseline | 0.501 | 0.2507 | 0.6945 | – | – | – | – | – |
| logreg | 0.504 | 0.2505 | 0.6941 | 0.517 | 0.0010 | 0.182 | 0.530 | 5.18 |
| lgbm | 0.484 | 0.2522 | 0.6977 | 0.492 | -0.0059 | 0.107 | 0.516 | -14.57 |

Calibration (logreg): predicted vs observed frequency of "up"

| Predicted bin | Mean predicted | Observed | Rows |
|---|---|---|---|
| 0.2–0.3 | 0.267 | 0.326 | 46 |
| 0.3–0.4 | 0.382 | 0.474 | 958 |
| 0.4–0.5 | 0.474 | 0.466 | 34,438 |
| 0.5–0.6 | 0.523 | 0.485 | 59,879 |
| 0.6–0.7 | 0.632 | 0.551 | 2,208 |
| 0.7–0.8 | 0.727 | 0.368 | 155 |
