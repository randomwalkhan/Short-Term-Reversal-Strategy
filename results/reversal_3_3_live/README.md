# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 10:25:06 EST`
Last processed slot: `manage_1030`

## Active Configuration

- Universe: `qqq_plus_leverage_etfs` (`qqq_only_filtered + SOXL + UPRO + DRAM`)
- Lookback window: `60d`
- Minimum current drop: `> 0.5%`
- Recovery target: `70% of the signal-day drop`
- Success-rate gate: `>= 80%`
- Matched-signal gate: `>= 10`
- Positioning: `50%` target allocation per new entry, up to `2` concurrent tickers
- Entry scan: `3:00 PM ET`
- Early-entry mode: `shadow-only`; `10:00 AM-12:00 PM ET` 5-minute scans still log candidates when `early_entry_score >= 0.67`, success rate `>= 88%`, matched signals `>= 30`, early reclaim `>= 60%`, and recovery stability `>= 0.55`, but they do not open positions
- Exit scans: `9:30 AM ET` and every `30` minutes through `4:00 PM ET`; off-hours `5-minute` checkpoints continue mark-to-market updates for open positions, while any legacy share positions still held from older versions continue extended-hours take-profit and stop loss scans until flat
- Live exit ladder: `+15% / +15% / -10%`
- Option entry liquidity gate: `open interest >= 110`, `volume >= 20`, `spread <= 14%`
- Option exit safety: stale option `lastPrice` may be shown for mark-to-market, but take-profit / stop-loss triggers require an executable quote from bid/ask or bid
- Entry timing overlay: short-window technical-indicator score using a `5d` feature window; only trade when `timing_score >= 0.50`
- Trend-health gate: block candidates in a short-term down channel when 10d return <= `-1.5%` and either log-slope <= `-0.25%/day` below the 10d lookback average or lower-close streak >= `4`
- No-trade rule: if the option is unavailable or fails the liquidity gate, skip the signal rather than falling back into shares
- Extended-hours handling: open option positions continue to refresh their paper marks on off-hours checkpoints; legacy share positions, if any, can still trigger take-profit fills at the target price and stop loss exits at the current visible quote
- Practical live-paper adjustment: entries use the current option mark price; regular-session stop-loss exits book the planned stop level, with no intraday future path otherwise assumed
- Chart views: `Overall / 1D / 1W / 1M`, default open panel is `Overall`

## Portfolio Snapshot

- Cash: `$94,654.30`
- Equity: `$94,654.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           84.21               19            1.98              4.84        346.92               100.98         0.750          pass              0.367             40.1                           0.667               -1.11              0.247                  ok            True                  False
   TXN           87.50               16            2.17              4.28        280.36                79.57         0.681          pass              0.424             38.7                           0.627                4.67              0.588                  ok            True                  False
  UPRO           80.00               25            1.75              1.49        121.25                80.83         0.649          pass              0.253             29.2                           0.467               13.62              1.062                  ok            True                  False
  QCOM           86.21               29            1.27              1.44        161.35                66.06         0.584          pass              0.499             49.4                           0.605                7.25              0.277                  ok            True                  False
   AEP           92.86               14            0.55              0.50        129.47                15.70         0.574          pass              0.427              0.0                           0.183                3.06              0.311                  ok            True                  False
  NXPI           91.43               35            1.03              1.94        267.77                70.15         0.564          pass              0.712             61.5                           0.629               13.05              1.432                  ok            True                   True
  PANW           82.35               34            1.51              4.93        464.50                75.37         0.553          pass              0.353             25.1                           0.255               33.86              3.374                  ok            True                  False
  FAST           95.45               22            0.88              0.34         54.19                25.77         0.542          pass              0.534              0.0                           0.168                6.40              0.519                  ok            True                  False
    MU           80.00               10            6.91             35.18        712.00               122.53         0.542          pass              0.148             31.3                           0.754               13.85              1.642                  ok            True                  False
  VRTX           93.10               29            1.04              3.98        545.63                39.47         0.534          pass              0.625             31.8                           0.226                5.17              0.028                  ok            True                  False
   CEG           88.24               34            1.63              2.84        246.84                67.89         0.534          pass              0.572             46.2                           0.690                2.78              0.518                  ok            True                  False
   WDC           83.33               18            5.15             11.37        310.77               103.61         0.532          pass              0.305             36.4                           0.716               14.72              1.791                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     detail
2026-12-07T10:25:06.532858-05:00 early_entry_1025 early_entry_shadow  {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 1.03, "early_entry_score": 0.712, "early_reclaim_pct": 61.5, "entry_ask": 16.0, "entry_bid": 15.1, "entry_mode": "early", "entry_option_price": 15.55, "hypothetical_budget": 47327.15, "hypothetical_contracts": 30, "matched_signals": 35, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 5.79, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.629, "shadow_only": true, "success_rate": 91.43, "ticker": "NXPI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 1.03, "early_entry_score": 0.712, "early_reclaim_pct": 61.5, "matched_signals": 35, "recovery_stability_score": 0.629, "success_rate": 91.43, "ticker": "NXPI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:20:04.036267-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:15:06.411920-05:00 early_entry_1015 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "entry_ask": 15.7, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 14.95, "hypothetical_budget": 47327.15, "hypothetical_contracts": 31, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 10.03, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.699, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "matched_signals": 38, "recovery_stability_score": 0.699, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:10:07.011886-05:00 early_entry_1010 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "entry_ask": 16.5, "entry_bid": 14.6, "entry_mode": "early", "entry_option_price": 15.55, "hypothetical_budget": 47327.15, "hypothetical_contracts": 30, "matched_signals": 37, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 12.22, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.604, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "top_candidates": [{"current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "matched_signals": 37, "recovery_stability_score": 0.604, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:05:04.992152-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:00:06.296066-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T09:20:06.480437-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {'saved': 91, 'empty': 2}
2026-12-04T15:40:05.105749-05:00      manage_1530               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"asset_type": "option", "contract_symbol": "QCOM270115C00170000", "fill_price": 8.91, "pnl": -4950.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "QCOM"}
2026-12-04T15:10:05.191380-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-04T15:05:03.200501-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207102506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207102506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207102506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207102506)

</details>
