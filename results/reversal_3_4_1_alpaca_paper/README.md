# Reversal 3.5-alpaca-paper.1

Latest checkpoint (ET): `2027-01-01 07:09:03 EST`
Last slot: `share_ext_0705`

## Alpaca Paper Account

- Status: `ACTIVE`
- Cash: `$68,173.02`
- Portfolio value: `$72,353.02`
- Strategy capital cap: `$10,000.00`
- Options level: `3`

## Open / Pending Positions

```text
ticker status entry_mode     contract_symbol  contracts  entry_option_price  current_option_price current_price_source  current_exit_signal_price  current_quote_reliable  position_value  unrealized_pnl  unrealized_return_pct  business_days_held
  DXCM   open    regular DXCM270219C00085000         11                 4.3                  4.15          bid_ask_mid                       4.15                    True          4565.0          -165.0              -3.488372                   0
```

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
                    timestamp_et           slot    event_type                                                       detail
2027-01-01T07:09:03.740587-05:00 share_ext_0705 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T07:04:00.194966-05:00 share_ext_0700 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:58:56.977863-05:00 share_ext_0655 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:53:53.388674-05:00 share_ext_0650 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:48:49.807497-05:00 share_ext_0645 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:43:46.069293-05:00 share_ext_0640 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:38:42.628307-05:00 share_ext_0635 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:33:38.915464-05:00 share_ext_0630 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:21:28.745021-05:00 share_ext_0620 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:16:25.012986-05:00 share_ext_0615 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:11:21.429567-05:00 share_ext_0610 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:06:18.041818-05:00 share_ext_0605 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T06:01:14.652898-05:00 share_ext_0600 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T05:56:11.218205-05:00 share_ext_0555 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T05:51:07.668562-05:00 share_ext_0550 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T05:46:04.513537-05:00 share_ext_0545 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T05:41:00.964080-05:00 share_ext_0540 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T05:35:57.603302-05:00 share_ext_0535 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T05:30:54.190738-05:00 share_ext_0530 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T05:25:51.014008-05:00 share_ext_0525 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
```