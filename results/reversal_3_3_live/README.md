# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 09:55:05 EST`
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

- Cash: `$37,308.90`
- Equity: `$75,863.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$1,375.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 38555.0         16.9          17.52       291.0        290.39          bid_ask_mid                      17.52                bid_ask_mid                    True          1375.0                    3.7         88.46               26              1.42         51.18           51.26                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   PEP           93.33               15            0.94              0.93        141.45                21.20         0.564            pass              0.488             14.2                           0.228                2.30              0.401                  ok            True                  False
   TXN           92.11               38            0.55              1.13        291.53                53.87         0.553            pass              0.604             13.2                           0.180               12.10              0.746                  ok            True                  False
  CTAS           95.65               23            0.70              1.14        231.33                22.39         0.549            pass              0.557              5.0                           0.148                6.31              0.597                  ok            True                  False
  ORLY           92.31               26            0.83              0.53         90.61                25.93         0.531            pass              0.488              0.0                           0.173                4.96              0.623                  ok            True                  False
   BKR           83.87               31            0.74              0.26         49.03                34.33         0.524            pass              0.325              9.9                           0.095               11.82              1.113                  ok            True                  False
   HON           91.43               35            0.54              0.89        235.80                28.10         0.501            pass              0.522              0.0                           0.289                8.11              0.909                  ok            True                  False
  META           82.76               29            1.13              5.73        719.62                37.43         0.500 below_threshold              0.307             18.8                           0.175                8.54              0.769                  ok            True                  False
  PCAR          100.00                4            0.97              0.73        107.60                28.01         0.666            pass              0.469              0.9                           0.096                5.04              0.702                  ok           False                  False
  DXCM           90.24               41            0.30              0.18         82.05                69.30         0.657            pass              0.550              3.8                           0.227                6.67              0.623                  ok           False                  False
  MCHP           83.78               37            0.42              0.20         67.29                65.85         0.619            pass              0.473             43.4                           0.304               18.20              1.511                  ok           False                  False
   XEL           87.50               16            0.29              0.16         79.66                18.73         0.590            pass              0.353             17.9                           0.309                3.84              0.497                  ok           False                  False
  CHTR          100.00               43            0.14              0.18        182.87                58.45         0.586            pass              0.903             81.3                           0.613                5.32              0.668                  ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230095505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230095505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230095505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230095505)

</details>
