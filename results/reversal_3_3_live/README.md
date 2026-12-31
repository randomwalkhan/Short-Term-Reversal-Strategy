# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 10:10:04 EST`
Last processed slot: `manage_1000`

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

- Cash: `$35,520.90`
- Equity: `$70,520.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-250.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 35000.0         1.41            1.4       27.34         27.22          bid_ask_mid                        1.4                bid_ask_mid                    True          -250.0                  -0.71         94.12               34              0.62         30.96           34.13                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  DXCM           90.00               40            0.55              0.32         81.87                68.51         0.636            pass              0.699             56.1                           0.658                4.74              0.472                                 ok            True                  False
   APP           92.59               27            1.45              5.04        492.98                59.28         0.586            pass              0.649             47.2                           0.712                8.86              0.771                                 ok            True                  False
  CHTR          100.00               33            1.40              1.76        178.45                58.31         0.542            pass              0.683             25.3                           0.303                2.52              0.375                                 ok            True                  False
  ORLY           90.91               22            1.03              0.65         89.50                25.25         0.519            pass              0.511             29.3                           0.450                3.40              0.502                                 ok            True                  False
   CEG           84.62               39            0.53              1.01        270.56                48.82         0.507            pass              0.439             23.8                           0.240                6.96              0.362                                 ok            True                  False
  META           84.85               33            0.73              3.58        703.65                38.40         0.505            pass              0.464             43.6                           0.453                3.27              0.213                                 ok            True                  False
  SBUX           82.35               17            1.51              1.13        106.88                23.48         0.500 below_threshold              0.214             18.2                           0.253                5.11              0.554                                 ok            True                  False
  SOXL           61.76               34            1.84              0.46         35.22               184.58         0.841            pass              0.419             58.2                           0.597               -2.94             -1.710            downtrend_blocked_slope           False                  False
  PCAR          100.00               12            0.42              0.31        105.91                26.76         0.634            pass              0.628             50.4                           0.548                4.27              0.550                                 ok           False                  False
  MPWR           68.42               38            0.45              4.42       1402.09                79.93         0.630            pass              0.459             69.8                           0.692                1.09             -0.584                                 ok           False                  False
    MU           62.86               35            0.82              4.01        696.50                79.01         0.603            pass              0.420             64.5                           0.736              -13.61             -1.901 downtrend_blocked_slope_and_streak           False                  False
  MCHP           83.78               37            0.35              0.16         65.83                65.12         0.600            pass              0.559             72.6                           0.722               10.74              0.812                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-31T10:10:04.400485-05:00 early_entry_1010      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:05:06.255999-05:00 early_entry_1005      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:00:06.373812-05:00 early_entry_1000      early_entry_shadow {"contract_symbol": "CHTR270219C00180000", "current_drop_pct": 0.52, "early_entry_score": 0.866, "early_reclaim_pct": 72.2, "entry_ask": 17.8, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 16.0, "hypothetical_budget": 17760.45, "hypothetical_contracts": 11, "matched_signals": 39, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 218.0, "option_spread_pct": 22.5, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.551, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.562, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.866, "early_reclaim_pct": 72.2, "matched_signals": 39, "recovery_stability_score": 0.551, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.562, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T00:00:05.261493-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-12-30T14:54:31.977543-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"allocated_cash": 35250.0, "asset_type": "option", "contract_symbol": "CMCSA270219C00027000", "contracts": 250, "early_entry_score": 0.737, "entry_mode": "regular", "entry_option_price": 1.41, "execution_mode": "option", "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 630.0, "option_spread_pct": 4.26, "option_volume": 257.0, "success_rate": 94.12, "ticker": "CMCSA", "timing_score": 0.55}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"early_entry_score": 0.248, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 17.0, "option_spread_pct": 6.94, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "TTWO", "timing_score": 0.551}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"early_entry_score": 0.376, "option_liquidity_status": "low_open_interest", "option_open_interest": 68.0, "option_spread_pct": 2.06, "option_volume": 24.0, "reason": "no_trade_low_option_liquidity", "ticker": "WDC", "timing_score": 0.582}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"early_entry_score": 0.685, "option_liquidity_status": "low_volume", "option_open_interest": 218.0, "option_spread_pct": 12.6, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.582}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"early_entry_score": 0.561, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 37.0, "option_spread_pct": 11.32, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.587}
2026-12-30T14:54:31.977543-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-30", "training_samples": 6097, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231101004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231101004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231101004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231101004)

</details>
