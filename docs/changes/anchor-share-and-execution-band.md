# Wider execution band, overshoot damping, and shrunk anchor share (robust revision)

Revision of the earlier PR head, which the desk check refused on hidden paths
(Δ −0.171 despite +0.385 on the public samples — public-sample overfit).
This revision shrinks the two changes that ablation showed were carrying the
overfit and drops one entirely:

- `strategy/joint-book.js`: `REFERENCE` stays at the head value 55 (the earlier
  55 → 75 was dropped; removing it was the single biggest robustness gain in
  leave-one-out ablation). `AVERSION` 38 → 37 keeps mean gross above the 0.5
  exposure floor with margin (public 0.562).
- `strategy/index.js`: `ANCHOR_W` 0.35 → 0.45 (shrunk from 0.65),
  `OUTER_HEAD_W` 0.3 → 0.15, `RAW_HEAD_W` 0.5 → 0.7, `QP_CAP` 1.0 → 1.3.
- `strategy/execution.js`: `BAND` 1.4 → 3.5 (wider no-trade band).
- `strategy/drift.js`: one-day overshoot damping, alpha subtracts
  `0.3 * nu * tanh(emaRet * 24 / denom)` with a 24h EMA of hourly returns.
- `strategy/trend-level.js`: `TRUST` 0.025 → 0.05.
- `strategy/drift-phases.js`: `NO_DRIFT` 0.25 → 0.1, `FADING` 0.0005 → 0.001.

## Local validation (32 public samples, paired vs head aafda5b)

- Public: ΔSharpe +0.257, candidate Sharpe 6.96 vs head 6.70, mean gross
  0.562, invested 99.4%, turnover ratio 1.019, double-cost Δ +0.241,
  peek ic_hour 0.008, floors pass.
- Robustness transforms (rotate 24/72/168h, phase +6/+12h, mirror,
  mirror+rotate48): Δ = +0.066 / +0.035 / +0.043 / +0.108 / +0.080 /
  +0.240 / +0.055 — all seven positive, mean +0.090, min +0.035.
  The refused earlier head had transform mean +0.103 with min −0.075
  (one negative) and still failed hidden paths at Δ −0.171, so these
  transforms are a weak proxy; no pass is guaranteed.
