# Calibration cases

These are the labelled ranges behind the calibration of §12.7 in the [concept](../../docs/concept.md). The project owner confirmed each label on a review page. 18 of 38 proposed cases were confirmed; most of the others were rejected because the impulse is too weak.

- **No market data in this file.** Only symbols, bar times and labels. All times are bar open times in UTC; daily cases show the date of the bar's open in UTC.
- **Rounds:** the first 14 cases also served to find the rule changes of M8 (D18, D20). Only round 3 was labelled after the last rule was fixed.
- **Not covered yet:** sideways stretches without a range. They follow after version 1.0 (D25).

## Labels

| # | Round | Symbol | Timeframe | Impulse | Range | Breakout |
|---|---|---|---|---|---|---|
| 1 | 1 | OANDA:EURUSD | 1H | 2026-12-01 11:00 to 17:00 | 2026-12-01 18:00 to 2026-12-02 15:00 | 2026-12-02 16:00, down |
| 2 | 1 | OANDA:USDJPY | 15m | 2026-12-09 19:00 to 19:45 | 2026-12-09 20:00 to 2026-12-10 00:45 | 2026-12-10 01:00, down |
| 3 | 1 | OANDA:XAUUSD | 15m | 2026-12-11 06:15 to 08:00 | 2026-12-11 08:15 to 14:30 | 2026-12-11 14:45, down |
| 4 | 1 | NYMEX:CL1! | 1D | 2026-10-29 to 2026-11-05 | 2026-11-08 to 2026-12-09 | 2026-12-10, down |
| 5 | 1 | BINANCE:BTCUSDT | 4H | 2026-11-05 08:00 to 12:00 | 2026-11-05 16:00 to 2026-11-10 08:00 | 2026-11-10 12:00, down |
| 6 | 1 | BINANCE:ETHUSDT | 5m | 2026-12-14 22:30 to 22:45 | 2026-12-14 22:50 to 2026-12-15 04:00 | none |
| 7 | 2 | OANDA:AUDUSD | 5m | 2026-12-14 14:25 to 14:45 | 2026-12-14 14:50 to 16:50 | 2026-12-14 16:55, down |
| 8 | 2 | COMEX:SI1! | 1H | 2026-11-25 16:00 to 23:00 | 2026-11-26 00:00 to 2026-11-27 00:00 | 2026-11-27 01:00, up |
| 9 | 2 | NASDAQ:MSFT | 4H | 2026-09-25 12:00 to 20:00 | 2026-09-28 08:00 to 2026-10-05 08:00 | 2026-10-05 12:00, up |
| 10 | 2 | CME_MINI:ES1! | 15m | 2026-12-14 15:30 to 17:15 | 2026-12-14 17:30 to 20:30 | 2026-12-14 20:45, down |
| 11 | 2 | BINANCE:BTCUSDT | 1D | 2026-08-19 to 2026-08-21 | 2026-08-22 to 2026-09-20 | 2026-09-21, up |
| 12 | 2 | NASDAQ:NVDA | 5m | 2026-12-11 16:05 to 16:20 | 2026-12-11 16:30 to 17:45 | 2026-12-11 17:50, up |
| 13 | 2 | CME_MINI:NQ1! | 1H | 2026-11-25 16:00 to 18:00 | 2026-11-25 19:00 to 2026-11-27 01:00 | 2026-11-27 02:00, up |
| 14 | 2 | OANDA:EURJPY | 4H | 2026-10-22 01:00 to 09:00 | 2026-10-22 13:00 to 2026-11-02 02:00 | 2026-11-02 06:00, up |
| 15 | 3 | OANDA:GBPUSD | 1H | 2026-12-04 11:00 to 16:00 | 2026-12-04 17:00 to 2026-12-08 16:00 | none |
| 16 | 3 | BINANCE:ETHUSDT | 1D | 2026-01-29 to 2026-02-03 | 2026-02-05 to 2026-04-16 | none |
| 17 | 3 | OANDA:GBPUSD | 5m | 2026-12-14 14:25 to 14:50 | 2026-12-14 14:55 to 16:50 | 2026-12-14 16:55, down |
| 18 | 3 | BINANCE:ETHUSDT | 1H | 2026-11-30 21:00 to 2026-12-01 02:00 | 2026-12-01 04:00 to 15:00 | 2026-12-01 16:00, down |

In case 6 the owner later corrected the range's start and removed the breakout: the range goes on for longer than shown.

## Results of version 1.0.0

Default inputs, measured in TradingView on 2026-12-20 on the full chart history, with a copy of the script that lists its alerts and events. The definitions are the same as for 0.9.1 below. As a control, version 0.9.3 was measured with the same tool: it finds 14 ranges and 8 breakouts with 23 extra alerts, one alert more than published for 0.9.1 (case 5).

By default version 1.0.0 sends no alerts for failed breakouts. The last column of numbers shows the extra alerts with that switch on, which is the fair comparison with 0.9.3.

| # | Chart | Range found | Breakout found | Extra alerts, 0.9.3 | Extra alerts, 1.0.0 | 1.0.0 with failed breakouts | Note |
|---|---|---|---|---|---|---|---|
| 1 | OANDA:EURUSD 1H | yes | yes | 2 | 1 | 2 |  |
| 2 | OANDA:USDJPY 15m | no | no | 0 | 4 | 6 | an older range continues there; the breakout alert on the labelled bar belongs to that range |
| 3 | OANDA:XAUUSD 15m | no | no | 2 | 2 | 2 | the range starts 4 bars late, so the case counts as missed; the breakout alert comes on the labelled bar |
| 4 | NYMEX:CL1! 1D | yes | no | 0 | 0 | 0 | the breakout bar is too weak; the range goes on |
| 5 | BINANCE:BTCUSDT 4H | yes | no | 2 | 2 | 2 | the labelled range is wider than the Core; the range ends quietly two bars before the label |
| 6 | BINANCE:ETHUSDT 5m | no | - | 2 | 2 | 2 | no range forms after the impulse |
| 7 | OANDA:AUDUSD 5m | yes | yes | 2 | 3 | 3 |  |
| 8 | COMEX:SI1! 1H | no | no | 3 | 3 | 3 | the range starts 3 bars late, so the case counts as missed; the breakout alert comes on the labelled bar |
| 9 | NASDAQ:MSFT 4H | yes | yes | 0 | 1 | 1 |  |
| 10 | CME_MINI:ES1! 15m | yes | yes | 0 | 1 | 2 |  |
| 11 | BINANCE:BTCUSDT 1D | yes | no | 3 | 4 | 5 | the labelled range is wider than the Core; a first breakout fails, the second comes 3 bars too early |
| 12 | NASDAQ:NVDA 5m | yes | no | 2 | 1 | 1 | found since the cancel limit is 55%; the range ends quietly 5 bars after the label |
| 13 | CME_MINI:NQ1! 1H | yes | yes | 0 | 0 | 0 |  |
| 14 | OANDA:EURJPY 4H | yes | yes | 0 | 1 | 1 |  |
| 15 | OANDA:GBPUSD 1H | yes | - | 2 | 4 | 6 |  |
| 16 | BINANCE:ETHUSDT 1D | yes | - | 2 | 2 | 3 |  |
| 17 | OANDA:GBPUSD 5m | yes | yes | 0 | 3 | 3 |  |
| 18 | BINANCE:ETHUSDT 1H | yes | no | 1 | 3 | 3 | the breakout alert comes 6 bars late |

| Total | 0.9.3 | 1.0.0 | Target |
|---|---|---|---|
| Ranges found | 14 of 18 (78%) | 14 of 18 (78%) | at least 80% |
| Breakouts found | 8 of 15 (53%) | 7 of 15 (47%) | at least 80% |
| Extra alerts per case | 1.3 (23 in total) | 2.1 (37 in total; 45 with failed breakouts) | at most 1 |

## Results of version 0.9.1

Default inputs (Core, K = 3, M = 6, alerts from 12 bars on). The definitions are in §12.7:

- **Range found:** a range forms whose first bar lies within two bars of the labelled first bar.
- **Breakout found:** that range breaks out in the labelled direction on the labelled bar or the bar after, and the alert is sent.
- **Extra alerts:** all other new-range, breakout and failed-breakout alerts from 25 bars before the impulse to 20 bars after the breakout, or after the range if it has no breakout.

Version 0.9.2 only adds the pullback to the messages (D23). It sends the same alerts, so these results hold for it too.

The events were measured in TradingView on 2026-12-16 with version 0.9.0, on the full chart history. Version 0.9.1 has the same engine and only filters the alerts (D22), so its alerts were derived from these events. The bar on which a range reaches 12 bars comes from a throwaway model of the engine.

| # | Chart | Range found | Breakout found | Extra alerts, 0.9.0 | Extra alerts, 0.9.1 | Note |
|---|---|---|---|---|---|---|
| 1 | OANDA:EURUSD 1H | yes | yes | 2 | 2 |  |
| 2 | OANDA:USDJPY 15m | yes | yes | 0 | 0 |  |
| 3 | OANDA:XAUUSD 15m | no | no | 2 | 2 | the range starts 4 bars late, so the case counts as missed; the breakout alert comes on the labelled bar |
| 4 | NYMEX:CL1! 1D | yes | no | 0 | 0 | the breakout bar is too weak; the range goes on |
| 5 | BINANCE:BTCUSDT 4H | yes | no | 3 | 1 | the labelled range is wider than the Core; the range ends quietly two bars before the label |
| 6 | BINANCE:ETHUSDT 5m | no | - | 2 | 2 | no range forms after the impulse |
| 7 | OANDA:AUDUSD 5m | yes | yes | 2 | 2 |  |
| 8 | COMEX:SI1! 1H | no | no | 4 | 3 | the range starts 3 bars late, so the case counts as missed; the breakout alert comes on the labelled bar |
| 9 | NASDAQ:MSFT 4H | yes | yes | 0 | 0 |  |
| 10 | CME_MINI:ES1! 15m | yes | yes | 1 | 0 |  |
| 11 | BINANCE:BTCUSDT 1D | yes | no | 3 | 3 | the labelled range is wider than the Core; the breakout alert comes much too early |
| 12 | NASDAQ:NVDA 5m | no | no | 2 | 2 | no range: the pause gives back 51% of the impulse, the limit is 50% |
| 13 | CME_MINI:NQ1! 1H | yes | yes | 0 | 0 |  |
| 14 | OANDA:EURJPY 4H | yes | yes | 3 | 0 |  |
| 15 | OANDA:GBPUSD 1H | yes | - | 2 | 2 |  |
| 16 | BINANCE:ETHUSDT 1D | yes | - | 2 | 2 |  |
| 17 | OANDA:GBPUSD 5m | yes | yes | 0 | 0 |  |
| 18 | BINANCE:ETHUSDT 1H | yes | no | 1 | 1 | the breakout alert comes 6 bars late |

| Total | 0.9.0 | 0.9.1 | Target for version 1.0 |
|---|---|---|---|
| Ranges found | 14 of 18 (78%) | 14 of 18 (78%) | at least 80% |
| Breakouts found | 8 of 15 (53%) | 8 of 15 (53%) | at least 80% |
| Extra alerts per case | 1.6 (29 in total) | 1.2 (22 in total) | at most 1 |
