# Reversal 3.5-alpaca-paper.1

Latest checkpoint (ET): `2026-12-30 11:13:46 EST`
Last slot: `early_entry_1110`

## Alpaca Paper Account

- Status: `ACTIVE`
- Cash: `$72,903.90`
- Portfolio value: `$72,903.90`
- Strategy capital cap: `$10,000.00`
- Options level: `3`

## Open / Pending Positions

_None_

## Closed Trades

```text
ticker     contract_symbol entry_trade_date_et exit_trade_date_et  entry_option_price  exit_option_price  contracts     pnl  return_pct                  exit_reason
   CEG  CEG261120C00270000          2026-10-16         2026-10-19               17.10              14.00          2  -620.0  -18.128655        stop_loss_hit_at_scan
   ADP  ADP261120C00290000          2026-10-19         2026-10-20                9.70              10.80          5   550.0   11.340206 take_profit_day1_hit_at_scan
  TEAM TEAM261120C00230000          2026-10-22         2026-10-23               18.80              16.70          2  -420.0  -11.170213        stop_loss_hit_at_scan
   WMT  WMT261127C00119000          2026-10-27         2026-10-28                4.65               3.70         10  -950.0  -20.430108        stop_loss_hit_at_scan
  MSTR MSTR261218C00140000          2026-10-28         2026-10-30               15.50               8.80          3 -2010.0  -43.225806        stop_loss_hit_at_scan
   CEG  CEG261218C00260000          2026-10-30         2026-11-02               19.70              22.60          2   580.0   14.720812 take_profit_day1_hit_at_scan
   CEG  CEG261218C00260000          2026-11-02         2026-11-03               18.20              21.00          2   560.0   15.384615 take_profit_day1_hit_at_scan
  MDLZ MDLZ261218C00067500          2026-11-03         2026-11-04                1.40               1.65         35   875.0   17.857143 take_profit_day1_hit_at_scan
  ORLY ORLY261218C00095000          2026-11-05         2026-11-05                2.00               1.55         25 -1125.0  -22.500000        stop_loss_hit_at_scan
  MDLZ MDLZ261218C00065000          2026-11-06         2026-11-16                3.20               2.45         15 -1125.0  -23.437500        stop_loss_hit_at_scan
  QCOM QCOM261218C00170000          2026-11-16         2026-11-17               11.15               9.05          4  -840.0  -18.834081        stop_loss_hit_at_scan
   APP  APP261218C00400000          2026-11-17         2026-11-18               31.30              27.60          1  -370.0  -11.821086        stop_loss_hit_at_scan
   APP  APP270115C00380000          2026-11-19         2026-11-20               38.50              30.20          1  -830.0  -21.558442        stop_loss_hit_at_scan
   APP  APP270115C00420000          2026-12-02         2026-12-04               37.10              25.60          1 -1150.0  -30.997305        stop_loss_hit_at_scan
  AMGN AMGN270115C00480000          2026-12-03         2026-12-04               20.00              23.50          2   700.0   17.500000 take_profit_day1_hit_at_scan
  NXPI NXPI270115C00250000          2026-12-08         2026-12-10               20.50              15.30          2 -1040.0  -25.365854        stop_loss_hit_at_scan
  CRWD CRWD270115C00232500          2026-12-11         2026-12-15               18.35              13.65          2  -940.0  -25.613079        stop_loss_hit_at_scan
   PEP  PEP270115C00140000          2026-12-15         2026-12-16                3.15               1.75         15 -2100.0  -44.444444        stop_loss_hit_at_scan
  MCHP MCHP270219C00067500          2026-12-29         2026-12-30                6.00               5.30          8  -560.0  -11.666667        stop_loss_hit_at_scan
  QCOM QCOM270129C00165000          2026-12-28         2026-12-30                8.35               6.80          5  -775.0  -18.562874        stop_loss_hit_at_scan
```

## Recent Events

```text
                    timestamp_et             slot            event_type                                                                                                                                                                                  detail
2026-12-30T11:13:46.867563-05:00 early_entry_1110    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:07:36.555750-05:00 early_entry_1105    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:07:36.555750-05:00             exit           exit_filled                                                       {"contract_symbol": "QCOM270129C00165000", "exit_price": 6.8, "pnl": -775.0, "reason": "stop_loss_hit_at_scan", "ticker": "QCOM"}
2026-12-30T10:53:59.637454-05:00 early_entry_1050    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:53:59.637454-05:00      manage_1100  exit_order_submitted       {"alpaca_order_id": "49cf4b92-c2e4-4090-88aa-805b97d2db13", "contract_symbol": "QCOM270129C00165000", "limit_price": "6.60", "reason": "stop_loss_hit_at_scan", "ticker": "QCOM"}
2026-12-30T10:26:45.871059-05:00 early_entry_1025    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:20:43.433569-05:00 early_entry_1020    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:14:37.882101-05:00 early_entry_1010    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:08:37.260780-05:00 early_entry_1005    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:02:34.924767-05:00 early_entry_1000    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T09:32:13.259953-05:00             exit           exit_filled                                                       {"contract_symbol": "MCHP270219C00067500", "exit_price": 5.3, "pnl": -560.0, "reason": "stop_loss_hit_at_scan", "ticker": "MCHP"}
2026-12-29T16:08:51.677172-05:00      manage_1600  exit_order_submitted       {"alpaca_order_id": "cfb308d3-39e4-4811-8c98-1ed98b2caa9d", "contract_symbol": "MCHP270219C00067500", "limit_price": "4.00", "reason": "stop_loss_hit_at_scan", "ticker": "MCHP"}
2026-12-29T15:02:06.263154-05:00       entry_1500          entry_filled                                                                                       {"contract_symbol": "MCHP270219C00067500", "contracts": 8, "filled_price": 6.0, "ticker": "MCHP"}
2026-12-29T14:56:05.340195-05:00       entry_1500 entry_order_submitted {"alpaca_order_id": "ec74ce96-250c-4ec6-9851-235562255627", "contract_symbol": "MCHP270219C00067500", "contracts": 8, "entry_mode": "regular", "limit_price": "6.00", "ticker": "MCHP"}
2026-12-29T14:50:08.047630-05:00       entry_1500         entry_skipped                                       {"entry_mode": "regular", "option_liquidity_status": "low_open_interest,low_volume", "reason": "no_trade_low_option_liquidity", "ticker": "NXPI"}
2026-12-28T15:07:12.746821-05:00       entry_1500          entry_filled                                                                                      {"contract_symbol": "QCOM270129C00165000", "contracts": 5, "filled_price": 8.35, "ticker": "QCOM"}
2026-12-28T15:01:12.911029-05:00       entry_1500 entry_order_submitted {"alpaca_order_id": "4aa2cdbd-d7b6-4d19-b090-ed1f3498b46f", "contract_symbol": "QCOM270129C00165000", "contracts": 5, "entry_mode": "regular", "limit_price": "8.35", "ticker": "QCOM"}
2026-12-28T14:55:17.099324-05:00       entry_1500         entry_skipped                                                         {"entry_mode": "regular", "option_liquidity_status": "wide_spread", "reason": "no_trade_low_option_liquidity", "ticker": "WDC"}
2026-12-28T14:49:18.319982-05:00       entry_1500         entry_skipped                                                         {"entry_mode": "regular", "option_liquidity_status": "wide_spread", "reason": "no_trade_low_option_liquidity", "ticker": "WDC"}
2026-12-28T11:56:48.096286-05:00 early_entry_1155    early_entry_shadow                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```