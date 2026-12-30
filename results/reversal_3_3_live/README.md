# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 09:35:05 EST`
Last processed slot: `manage_0930`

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

- Cash: `$37,308.90`
- Equity: `$76,138.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$1,650.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 38830.0         16.9          17.65       291.0        292.59     last_price_stale                        NaN                unavailable                   False          1650.0                   4.44         88.46               26              1.42         51.18             0.0                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR          100.00               38            0.69              0.88        182.57                58.45         0.584          pass              0.663              6.0                           0.116                4.74              0.643                                 ok            True                  False
  PCAR          100.00               15            0.15              0.11        107.86                28.01         0.662          pass              0.682             61.0                           0.777                5.91              0.740                                 ok           False                  False
    MU           67.57               37            0.23              1.14        711.86                81.49         0.626          pass              0.325             27.6                           0.288               -4.36             -1.158 downtrend_blocked_slope_and_streak           False                  False
  CDNS           81.82               22            1.99              3.90        277.35                66.58         0.594          pass              0.188              0.0                           0.172               -9.53             -1.606            downtrend_blocked_slope           False                  False
  COST           71.43               14            0.24              1.81       1056.06                18.13         0.594          pass              0.169             27.6                           0.358                4.19              0.460                                 ok           False                  False
  SNPS           82.05               39            0.51              1.50        419.02                65.47         0.590          pass              0.307              0.0                           0.190               -6.64             -1.228            downtrend_blocked_slope           False                  False
  AMAT           65.79               38            0.47              0.98        297.62                69.60         0.584          pass              0.246              0.4                           0.213                2.24             -0.402                                 ok           False                  False
  KLAC           72.22               36            0.71              0.69        139.13                66.87         0.580          pass              0.246              4.8                           0.201                4.32             -0.242                                 ok           False                  False
   KHC           96.15               26            0.12              0.02         24.63                26.94         0.578          pass              0.820             85.0                           0.747                4.10              0.606                                 ok           False                  False
   PEP           95.24               21            0.43              0.43        141.67                21.20         0.572          pass              0.578             15.8                           0.237                2.82              0.425                                 ok           False                  False
  NVDA           65.79               38            0.98              0.96        139.70                69.10         0.564          pass              0.249              2.1                           0.086               16.37              1.238                                 ok           False                  False
 CMCSA           94.87               39            0.18              0.04         27.49                40.28         0.557          pass              0.848             67.5                           0.519                6.48              0.832                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-30T00:00:05.969072-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-29T15:10:04.894132-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T15:05:06.710195-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T15:00:05.891322-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:55:04.890912-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:50:06.104824-05:00       entry_1500                   entry {"allocated_cash": 37180.0, "asset_type": "option", "contract_symbol": "TXN270129C00290000", "contracts": 22, "early_entry_score": 0.417, "entry_mode": "regular", "entry_option_price": 16.9, "execution_mode": "option", "matched_signals": 26, "option_liquidity_status": "ok", "option_open_interest": 148.0, "option_spread_pct": 13.61, "option_volume": 85.0, "success_rate": 88.46, "ticker": "TXN", "timing_score": 0.584}
2026-12-29T14:50:06.104824-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.705, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 83.0, "option_spread_pct": 5.78, "option_volume": 5.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.585}
2026-12-29T14:50:06.104824-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.657, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 37.0, "option_spread_pct": 8.96, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.604}
2026-12-29T14:50:06.104824-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-29", "training_samples": 6101, "window": 5}
2026-12-29T11:33:45.619654-05:00 early_entry_1130      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230093505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230093505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230093505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230093505)

</details>
