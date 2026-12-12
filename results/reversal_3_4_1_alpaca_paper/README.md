# Reversal 3.5-alpaca-paper.1

Latest checkpoint (ET): `2026-12-11 20:36:56 EST`
Last slot: `share_ext_2035`

## Alpaca Paper Account

- Status: `ACTIVE`
- Cash: `$73,611.32`
- Portfolio value: `$76,591.32`
- Strategy capital cap: `$10,000.00`
- Options level: `3`

## Open / Pending Positions

```text
ticker status entry_mode     contract_symbol  contracts  entry_option_price  current_option_price current_price_source  current_exit_signal_price  current_quote_reliable  position_value  unrealized_pnl  unrealized_return_pct  business_days_held
  CRWD   open    regular CRWD270115C00232500          2               18.35                17.675          bid_ask_mid                     17.675                    True          3535.0          -135.0              -3.678474                   0
```

## Closed Trades

```text
ticker     contract_symbol entry_trade_date_et exit_trade_date_et  entry_option_price  exit_option_price  contracts     pnl  return_pct                  exit_reason
   CEG  CEG261120C00290000          2026-10-12         2026-10-13               18.70              21.30          2   520.0   13.903743 take_profit_day1_hit_at_scan
  SNPS SNPS261120C00500000          2026-10-13         2026-10-14               25.50              20.00          1  -550.0  -21.568627        stop_loss_hit_at_scan
   CEG  CEG261120C00270000          2026-10-15         2026-10-16               19.50              17.10          2  -480.0  -12.307692        stop_loss_hit_at_scan
  CSCO CSCO261120C00115000          2026-10-14         2026-10-19                5.85               2.96          8 -2312.0  -49.401709        stop_loss_hit_at_scan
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
```

## Recent Events

```text
                    timestamp_et             slot            event_type                                                                                                                                                                                   detail
2026-12-11T14:58:04.680772-05:00       entry_1500          entry_filled                                                                                      {"contract_symbol": "CRWD270115C00232500", "contracts": 2, "filled_price": 18.35, "ticker": "CRWD"}
2026-12-11T14:52:02.818870-05:00       entry_1500 entry_order_submitted {"alpaca_order_id": "a80301fe-7863-4f92-96b1-c05a89fb0968", "contract_symbol": "CRWD270115C00232500", "contracts": 2, "entry_mode": "regular", "limit_price": "18.40", "ticker": "CRWD"}
2026-12-11T11:59:24.484803-05:00 early_entry_1155    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:53:13.626683-05:00 early_entry_1150    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:47:07.743741-05:00 early_entry_1145    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:41:01.770805-05:00 early_entry_1140    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:34:55.044743-05:00 early_entry_1130    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:28:46.073693-05:00 early_entry_1125    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:22:41.699574-05:00 early_entry_1120    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:16:34.814967-05:00 early_entry_1115    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:10:27.466859-05:00 early_entry_1110    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:04:26.271899-05:00 early_entry_1100    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:58:21.125144-05:00 early_entry_1055    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:52:16.493834-05:00 early_entry_1050    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:46:11.804902-05:00 early_entry_1045    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:40:04.604493-05:00 early_entry_1040    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:34:03.859106-05:00 early_entry_1030    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:28:00.509544-05:00 early_entry_1025    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:21:47.835236-05:00 early_entry_1020    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:15:41.911702-05:00 early_entry_1015    early_entry_shadow                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```