# Calibration cases

These are the labelled ranges behind the calibration of §12.7 in the [concept](../../docs/concept.md). The project owner confirmed each label on a review page. 40 of 83 proposed cases were confirmed; 34 of the 43 others were rejected because the impulse is too weak.

- **No market data in this file.** Only symbols, bar times and labels. All times are bar open times in UTC; daily cases show the date of the bar's open in UTC.
- **Rounds:** the first 14 cases also served to find the rule changes of M8 (D18, D20), and all 18 cases of rounds 1 to 3 were known when the rules of version 1.0 were chosen. Round 4 was picked by a script and labelled after version 1.0.0 was released, to test two more rules (§12.7, D32). No rule of 1.0 was fitted to it. Round 5 was picked by a script and labelled on 2026-12-22, after the new rules of version 1.2 and the criteria for them were fixed (§12.7, D33 to D35). No value was changed on it. Rounds 6 and 7 (2026-12-23) judged single alerts and impulses on new charts and added no labelled range (§12.7, D38, D39). Round 8 (2026-12-25) judged ranges and impulses on new charts after version 1.3.0 was released, to test its pullback and tap conditions (§12.7, D41). It added no labelled range either. All 40 cases were known when the rules of version 1.3 were chosen.
- **Sessions:** the stock charts include extended trading hours, as the bar times of cases 9 and 23 show.
- **Not covered yet:** labelled sideways stretches without a range. So far only the generated suites N1 to N3 (§12.5) test them.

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
| 19 | 4 | BINANCE:LINKUSDT | 4H | 2025-12-02 08:00 to 2025-12-03 00:00 | 2025-12-03 08:00 to 2025-12-08 08:00 | none |
| 20 | 4 | CBOT:ZC1! | 5m | 2026-12-17 09:10 to 09:40 | 2026-12-17 09:45 to 12:20 | 2026-12-17 12:25, down |
| 21 | 4 | OANDA:HK33HKD | 15m | 2026-09-25 18:00 to 2026-09-28 01:30 | 2026-09-28 01:45 to 18:45 | 2026-09-29 01:15, down |
| 22 | 4 | OANDA:GBPAUD | 4H | 2024-06-07 05:00 to 2024-06-09 21:00 | 2024-06-10 01:00 to 2024-06-12 05:00 | 2024-06-12 09:00, down |
| 23 | 4 | NYSE:KO | 1H | 2025-10-21 10:00 to 13:00 | 2025-10-21 14:00 to 2025-10-23 12:00 | 2025-10-23 13:00, down |
| 24 | 4 | BINANCE:ADAUSDT | 15m | 2026-11-05 14:00 to 15:00 | 2026-11-05 15:15 to 2026-11-06 04:00 | none |
| 25 | 4 | OANDA:ESPIXEUR | 5m | 2026-11-09 08:00 to 08:25 | 2026-11-09 08:30 to 12:20 | none |
| 26 | 4 | OANDA:EURCAD | 1H | 2026-09-02 10:00 to 14:00 | 2026-09-02 15:00 to 2026-09-04 11:00 | 2026-09-04 12:00, up |
| 27 | 5 | BINANCE:BNBUSDT | 1H | 2026-11-05 12:00 to 15:00 | 2026-11-05 16:00 to 2026-11-08 20:00 | 2026-11-08 21:00, down |
| 28 | 5 | OANDA:US2000USD | 4H | 2026-04-30 05:00 to 17:00 | 2026-04-30 21:00 to 2026-05-05 09:00 | 2026-05-05 13:00, up |
| 29 | 5 | ICEUS:KC1! | 5m | 2026-11-12 09:45 to 10:00 | 2026-11-12 10:05 to 11:40 | 2026-11-12 11:45, up |
| 30 | 5 | OANDA:UK100GBP | 5m | 2026-12-04 10:40 to 11:05 | 2026-12-04 11:10 to 13:15 | 2026-12-04 13:20, up |
| 31 | 5 | OANDA:JP225USD | 15m | 2026-10-15 14:00 to 15:00 | 2026-10-15 15:15 to 2026-10-16 04:00 | none |
| 32 | 5 | NASDAQ:AMD | 1H | 2026-05-28 11:00 to 14:00 | 2026-05-28 15:00 to 2026-05-29 23:00 | 2026-06-01 08:00, down |
| 33 | 5 | NYMEX:PL1! | 4H | 2025-02-14 07:00 to 19:00 | 2025-02-16 23:00 to 2025-02-26 11:00 | none |
| 34 | 5 | OANDA:USDNOK | 1H | 2026-12-10 13:00 to 15:00 | 2026-12-10 16:00 to 2026-12-11 13:00 | 2026-12-11 14:00, up |
| 35 | 5 | NYSE:CAT | 4H | 2025-07-22 12:00 to 2025-07-23 12:00 | 2025-07-23 16:00 to 2025-08-07 08:00 | 2025-08-07 12:00, down |
| 36 | 5 | NASDAQ:AMZN | 5m | 2026-12-15 12:15 to 12:40 | 2026-12-15 12:45 to 15:00 | 2026-12-15 15:05, down |
| 37 | 5 | BINANCE:XRPUSDT | 1D | 2026-08-19 to 2026-08-23 | 2026-08-24 to 2026-10-17 | none |
| 38 | 5 | BINANCE:ETCUSDT | 4H | 2025-10-01 04:00 to 20:00 | 2025-10-02 00:00 to 2025-10-06 20:00 | none |
| 39 | 5 | BINANCE:DOGEUSDT | 1D | 2025-05-08 to 2025-05-10 | 2025-05-11 to 2025-05-29 | 2025-05-30, down |
| 40 | 5 | ICEUS:SB1! | 15m | 2026-08-19 16:30 to 2026-08-20 08:15 | 2026-08-20 08:30 to 13:15 | 2026-08-20 13:30, up |

In case 6 the owner later corrected the range's start and removed the breakout: the range goes on for longer than shown. In case 20 the owner moved the proposed impulse. In case 22 the owner noted that the range is very short. In case 21 the market pauses between the range's last bar and the breakout bar.

## Results of versions 1.3.0 and 1.3.1, all rounds

Version 1.3.0, measured in TradingView on 2026-12-24 on the full chart history, with the same tool and the same definitions as rounds 1 to 3 below. The cases were measured twice, with the default impulse filter of 1.3.0 ("Quiet start") and with the filter off. Version 1.3.1 changes only this default, to "Both". Its columns are worked out from the measurement with the filter off, which names the impulse flags of every message; 1.3.1 itself was not measured again. Worked out the same way, "Quiet start" gives exactly its measured values. This is not a blind test: all 40 cases were known when the rules of version 1.3 were chosen (§12.7, sixth pass).

"Range drawn" is the column "Range found" of the sections below. "Range announced" means that this range also sends an alert for a new range. Results that differ from 1.2.0 are bold, with the result of 1.2.0 in brackets. "Muted" means that the default filter holds the alert back, in 1.3.0 as in 1.3.1; with the filter off it is sent. "With failed breakouts" means with "Alert: failed breakout" on.

| # | Chart | Range drawn | Range announced | Breakout signalled | Extra alerts, 1.2.0 | Extra alerts, filter off | Extra alerts, "Quiet start" | "Quiet start" with failed breakouts | Extra alerts, "Both" | "Both" with failed breakouts | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | OANDA:EURUSD 1H | yes | yes | yes | 1 | 1 | 1 | 2 | 1 | 2 |  |
| 2 | OANDA:USDJPY 15m | no | no | no | 4 | 5 | 4 | 6 | 4 | 6 | an older range continues there; the breakout alert on the labelled bar belongs to that range |
| 3 | OANDA:XAUUSD 15m | yes | yes | yes | 1 | 0 | 0 | 0 | 0 | 0 | the range starts 1 bar late |
| 4 | NYMEX:CL1! 1D | yes | yes | no | 0 | 0 | 0 | 0 | 0 | 0 | the breakout bar is too weak; the range goes on |
| 5 | BINANCE:BTCUSDT 4H | yes | **muted** (yes) | no | 1 | 2 | 2 | 2 | 2 | 2 | muted: no quiet start; the labelled range is wider than the Core, and the range ends quietly two bars before the label |
| 6 | BINANCE:ETHUSDT 5m | no | no | - | 2 | 2 | 2 | 2 | 2 | 2 | no range forms after the impulse |
| 7 | OANDA:AUDUSD 5m | yes | yes | yes | 3 | 3 | 3 | 3 | 0 | 0 |  |
| 8 | COMEX:SI1! 1H | yes | yes | yes | 2 | 0 | 0 | 0 | 0 | 0 |  |
| 9 | NASDAQ:MSFT 4H | **no** (yes) | **no** (yes) | **no** (yes) | 2 | 2 | 0 | 0 | 0 | 0 | lost: the pullback is 42 to 44% on every bar on which the range could form |
| 10 | CME_MINI:ES1! 15m | **no** (yes) | **no** (yes) | **no** (yes) | 1 | 0 | 0 | 0 | 0 | 0 | lost: one tap at each edge up to the breakout |
| 11 | BINANCE:BTCUSDT 1D | yes | yes | no | 4 | 4 | 4 | 5 | 4 | 5 | the labelled range is wider than the Core; a first breakout fails, the second comes 3 bars too early |
| 12 | NASDAQ:NVDA 5m | yes | yes | no | 1 | 1 | 1 | 1 | 0 | 0 | the range ends quietly 5 bars after the label |
| 13 | CME_MINI:NQ1! 1H | yes | **muted** (yes) | **muted** (yes) | 0 | 0 | 0 | 0 | 0 | 0 | muted: no quiet start |
| 14 | OANDA:EURJPY 4H | yes | yes | yes | 1 | 1 | 1 | 1 | 1 | 1 |  |
| 15 | OANDA:GBPUSD 1H | yes | yes | - | 4 | 3 | 3 | 4 | 3 | 4 |  |
| 16 | BINANCE:ETHUSDT 1D | yes | yes | - | 2 | 2 | 2 | 3 | 1 | 2 |  |
| 17 | OANDA:GBPUSD 5m | no | no | no | 5 | 3 | 1 | 1 | 0 | 0 | the range starts 3 bars early, so the case counts as missed; its breakout on the labelled bar is muted (no quiet start) |
| 18 | BINANCE:ETHUSDT 1H | yes | **muted** (yes) | no | 3 | 3 | 2 | 2 | 1 | 1 | muted: no quiet start; the breakout comes 6 bars late |
| 19 | BINANCE:LINKUSDT 4H | **no** (yes) | **no** (yes) | - | 3 | 3 | 3 | 4 | 0 | 0 | lost: at most one tap at each edge |
| 20 | CBOT:ZC1! 5m | no | no | no | 0 | 0 | 0 | 0 | 0 | 0 | no range forms after the impulse |
| 21 | OANDA:HK33HKD 15m | yes | yes | yes | 1 | 1 | 1 | 2 | 1 | 2 |  |
| 22 | OANDA:GBPAUD 4H | yes | yes | yes | 2 | 1 | 1 | 1 | 1 | 1 |  |
| 23 | NYSE:KO 1H | yes | yes | yes | 4 | 4 | 2 | 3 | 2 | 3 |  |
| 24 | BINANCE:ADAUSDT 15m | yes | yes | - | 1 | 1 | 1 | 2 | 1 | 2 |  |
| 25 | OANDA:ESPIXEUR 5m | **yes** (no) | **yes** (no) | - | 3 | 4 | 4 | 4 | 2 | 2 | the range starts 1 bar early; in 1.2.0 it started 5 bars late and did not count (it formed 2 bars sooner) |
| 26 | OANDA:EURCAD 1H | yes | yes | yes | 5 | 1 | 1 | 2 | 1 | 2 |  |
| 27 | BINANCE:BNBUSDT 1H | **yes** (no) | **yes** (no) | **yes** (no) | 3 | 2 | 0 | 0 | 0 | 0 | the range starts 1 bar early; in 1.2.0 an older range covered it |
| 28 | OANDA:US2000USD 4H | yes | yes | no | 2 | 2 | 2 | 2 | 1 | 1 | the breakout alert comes 4 bars late |
| 29 | ICEUS:KC1! 5m | yes | **muted** (yes) | **muted** (yes) | 0 | 0 | 0 | 0 | 0 | 0 | muted: no quiet start |
| 30 | OANDA:UK100GBP 5m | yes | yes | yes | 2 | 2 | 2 | 2 | 2 | 2 |  |
| 31 | OANDA:JP225USD 15m | yes | yes | - | 1 | 0 | 0 | 0 | 0 | 0 | forms 28 bars later than in 1.2.0, because the second tap at one edge comes late |
| 32 | NASDAQ:AMD 1H | **no** (yes) | **no** (yes) | **no** (yes) | 3 | 0 | 0 | 0 | 0 | 0 | lost: one tap at each edge up to the breakout |
| 33 | NYMEX:PL1! 4H | yes | yes | - | 5 | 5 | 5 | 5 | 1 | 1 |  |
| 34 | OANDA:USDNOK 1H | yes | yes | yes | 1 | 1 | 0 | 0 | 0 | 0 |  |
| 35 | NYSE:CAT 4H | yes | yes | yes | 4 | 4 | 4 | 5 | 2 | 3 | the range starts 1 bar early (1.2.0: 2 bars late); a first breakout upwards fails |
| 36 | NASDAQ:AMZN 5m | yes | yes | no | 3 | 3 | 2 | 3 | 2 | 3 | a first breakout fails, the second comes 7 bars too early |
| 37 | BINANCE:XRPUSDT 1D | yes | yes | - | 6 | 2 | 2 | 3 | 2 | 3 |  |
| 38 | BINANCE:ETCUSDT 4H | yes | yes | - | 4 | 4 | 4 | 6 | 4 | 6 |  |
| 39 | BINANCE:DOGEUSDT 1D | yes | yes | yes | 1 | 1 | 0 | 0 | 0 | 0 |  |
| 40 | ICEUS:SB1! 15m | **no** (yes) | no | no | 1 | 1 | 0 | 0 | 0 | 0 | lost: no tap at the second edge while the pullback is below 40% |

| Total | 1.2.0 | 1.3, filter off | 1.3.0, defaults ("Quiet start") | 1.3.1, defaults ("Both") | Target |
|---|---|---|---|---|---|
| Ranges drawn | 34 of 40 (85%) | 31 of 40 (78%) | 31 of 40 (78%) | 31 of 40 (78%) | at least 80% |
| Ranges announced | 33 of 40 (83%) | 31 of 40 (78%) | 27 of 40 (68%) | 27 of 40 (68%) | |
| Breakouts signalled | 18 of 30 (60%) | 16 of 30 (53%) | 14 of 30 (47%) | 14 of 30 (47%) | at least 80% |
| Extra alerts per case | 2.3 (92 in total; 114 with failed breakouts) | 1.9 (74 in total; 91 with failed breakouts) | 1.5 (60 in total; 76 with failed breakouts) | 1.0 (41 in total; 56 with failed breakouts) | at most 1 |

- **What changed:** a range now needs at least 2 taps on one side and 1 on the other, and a pullback of at most 40% (§3.11). The test of the Core height with the earlier start, also new in 1.3, changes none of the 40 cases. Five ranges are lost (cases 9, 10, 19, 32 and 40), and with them the breakouts of cases 9, 10 and 32. Two ranges are new (cases 25 and 27), and so is the breakout of case 27. The extra alerts fall by a fifth, by a third with the default filter of 1.3.0 and by more than half with that of 1.3.1.
- **What the filter mutes:** the ranges of cases 5, 13, 18 and 29 and the breakouts of cases 13 and 29. Their impulses did not start from a quiet phase (§3.12). "Both" mutes no other labelled range or breakout.
- **The target for extra alerts is missed by one:** "Both" leaves 41 extra alerts on 40 cases. The cases were proposed because of their large impulses, so they show too little of what this setting costs (§12.7).
- **The target for ranges is missed by one:** the rules draw 31 of 40 ranges, and 32 would be 80%. The rules follow the owner's definition of a range (§12.7, D37), which some of the older labels do not meet.

## Results of version 1.2.0, all rounds

Default inputs, measured in TradingView on 2026-12-22 on the full chart history, with the same tool and the same definitions as rounds 1 to 3 below. 1.0.0 was measured with it too: cases 1 to 26 on 2026-12-20, cases 27 to 40 on 2026-12-22. Version 1.1.0 has the same detection rules as 1.0.0, so its results are the same.

Results that differ from 1.0.0 are bold, with the result of 1.0.0 in brackets. "With failed breakouts" is 1.2.0 with "Alert: failed breakout" on.

| # | Chart | Range found | Breakout found | Extra alerts, 1.0.0 | Extra alerts, 1.2.0 | 1.2.0 with failed breakouts | Note |
|---|---|---|---|---|---|---|---|
| 1 | OANDA:EURUSD 1H | yes | yes | 1 | 1 | 2 |  |
| 2 | OANDA:USDJPY 15m | no | no | 4 | 4 | 6 | an older range continues there; the breakout alert on the labelled bar belongs to that range |
| 3 | OANDA:XAUUSD 15m | **yes** (no) | **yes** (no) | 2 | 1 | 1 | the range starts 1 bar late (1.0.0: 4 bars) |
| 4 | NYMEX:CL1! 1D | yes | no | 0 | 0 | 0 | the breakout bar is too weak; the range goes on |
| 5 | BINANCE:BTCUSDT 4H | yes | no | 2 | 1 | 1 | the labelled range is wider than the Core; the range ends quietly two bars before the label |
| 6 | BINANCE:ETHUSDT 5m | no | - | 2 | 2 | 2 | no range forms after the impulse |
| 7 | OANDA:AUDUSD 5m | yes | yes | 3 | 3 | 3 |  |
| 8 | COMEX:SI1! 1H | **yes** (no) | **yes** (no) | 3 | 2 | 2 | the range starts on the labelled bar (1.0.0: 3 bars late) |
| 9 | NASDAQ:MSFT 4H | yes | yes | 1 | 2 | 3 |  |
| 10 | CME_MINI:ES1! 15m | yes | yes | 1 | 1 | 2 |  |
| 11 | BINANCE:BTCUSDT 1D | yes | no | 4 | 4 | 5 | the labelled range is wider than the Core; a first breakout fails, the second comes 3 bars too early |
| 12 | NASDAQ:NVDA 5m | yes | no | 1 | 1 | 1 | the range ends quietly 5 bars after the label |
| 13 | CME_MINI:NQ1! 1H | yes | yes | 0 | 0 | 0 |  |
| 14 | OANDA:EURJPY 4H | yes | yes | 1 | 1 | 1 |  |
| 15 | OANDA:GBPUSD 1H | yes | - | 4 | 4 | 6 |  |
| 16 | BINANCE:ETHUSDT 1D | yes | - | 2 | 2 | 3 |  |
| 17 | OANDA:GBPUSD 5m | **no** (yes) | **no** (yes) | 3 | 5 | 5 | lost: the range now starts 3 bars early, so the case counts as missed; the breakout alert comes on the labelled bar |
| 18 | BINANCE:ETHUSDT 1H | yes | no | 3 | 3 | 3 | the breakout alert comes 6 bars late |
| 19 | BINANCE:LINKUSDT 4H | yes | - | 3 | 3 | 4 |  |
| 20 | CBOT:ZC1! 5m | no | no | 0 | 0 | 0 | no range forms after the impulse |
| 21 | OANDA:HK33HKD 15m | yes | yes | 1 | 1 | 2 |  |
| 22 | OANDA:GBPAUD 4H | yes | yes | 2 | 2 | 2 |  |
| 23 | NYSE:KO 1H | yes | yes | 4 | 4 | 5 |  |
| 24 | BINANCE:ADAUSDT 15m | **yes** (no) | - | 2 | 1 | 2 | the range starts at most two bars from the label (1.0.0: 11 bars late) |
| 25 | OANDA:ESPIXEUR 5m | no | - | 3 | 3 | 3 | a range starts 5 bars late and ends quietly within the labelled range; the next one starts 24 bars late |
| 26 | OANDA:EURCAD 1H | **yes** (no) | **yes** (no) | 7 | 5 | 7 | the range starts 1 bar late (1.0.0: 5 bars) |
| 27 | BINANCE:BNBUSDT 1H | no | no | 3 | 3 | 5 | an older range continues there until 57 bars into the labelled one; the next range starts 78 bars late |
| 28 | OANDA:US2000USD 4H | yes | no | 2 | 2 | 2 | the breakout alert comes 4 bars late |
| 29 | ICEUS:KC1! 5m | yes | yes | 0 | 0 | 0 |  |
| 30 | OANDA:UK100GBP 5m | yes | yes | 2 | 2 | 2 |  |
| 31 | OANDA:JP225USD 15m | yes | - | 1 | 1 | 1 |  |
| 32 | NASDAQ:AMD 1H | yes | yes | 3 | 3 | 3 |  |
| 33 | NYMEX:PL1! 4H | **yes** (no) | - | 4 | 5 | 5 | the range starts at most two bars from the label (1.0.0: 4 bars late) |
| 34 | OANDA:USDNOK 1H | yes | yes | 1 | 1 | 1 |  |
| 35 | NYSE:CAT 4H | **yes** (no) | **yes** (no) | 5 | 4 | 5 | the range starts 2 bars late (1.0.0: 12 bars); a first breakout upwards fails |
| 36 | NASDAQ:AMZN 5m | **yes** (no) | no | 1 | 3 | 4 | the range starts 1 bar early (1.0.0: 9 bars late); a first breakout fails, the second comes 7 bars too early |
| 37 | BINANCE:XRPUSDT 1D | yes | - | 6 | 6 | 7 |  |
| 38 | BINANCE:ETCUSDT 4H | yes | - | 4 | 4 | 6 |  |
| 39 | BINANCE:DOGEUSDT 1D | yes | yes | 1 | 1 | 1 |  |
| 40 | ICEUS:SB1! 15m | yes | no | 1 | 1 | 1 | the range ends quietly 5 bars before the label |

Round 5 is the only blind test of version 1.2.0:

| Total | 1.0.0, round 5 | 1.2.0, round 5 | Target |
|---|---|---|---|
| Ranges found | 10 of 14 (71%) | 13 of 14 (93%) | at least 80% |
| Breakouts found | 5 of 10 (50%) | 6 of 10 (60%) | at least 80% |
| Extra alerts per case | 2.4 (34 in total; 39 with failed breakouts) | 2.6 (36 in total; 43 with failed breakouts) | at most 1 |

Rounds 1 to 4 were known when the earlier start was found:

| Total | 1.0.0, rounds 1 to 4 | 1.2.0, rounds 1 to 4 | Target |
|---|---|---|---|
| Ranges found | 18 of 26 (69%) | 21 of 26 (81%) | at least 80% |
| Breakouts found | 10 of 20 (50%) | 12 of 20 (60%) | at least 80% |
| Extra alerts per case | 2.3 (59 in total; 73 with failed breakouts) | 2.2 (56 in total; 71 with failed breakouts) | at most 1 |

All 40 cases:

| Total | 1.0.0 | 1.2.0 | Target |
|---|---|---|---|
| Ranges found | 28 of 40 (70%) | 34 of 40 (85%) | at least 80% |
| Breakouts found | 15 of 30 (50%) | 18 of 30 (60%) | at least 80% |
| Extra alerts per case | 2.3 (93 in total; 112 with failed breakouts) | 2.3 (92 in total; 114 with failed breakouts) | at most 1 |

- **What changed:** the earlier start finds seven more ranges (cases 3, 8, 24, 26, 33, 35 and 36) and four more breakouts (cases 3, 8, 26 and 35). It loses the range and the breakout of case 17.
- **A rule that failed again** (§12.7): the three-bar breakout, now on top of the earlier start. On round 5 it loses the breakout of case 32 and finds none.

## Results of version 1.0.0, round 4

Default inputs, measured in TradingView on 2026-12-20 on the full chart history, with the same tool and the same definitions as rounds 1 to 3 below. Version 0.9.3 sends alerts for failed breakouts by default, version 1.0.0 doesn't. The last column of numbers shows 1.0.0 with that switch on.

| # | Chart | Range found | Breakout found | Extra alerts, 0.9.3 | Extra alerts, 1.0.0 | 1.0.0 with failed breakouts | Note |
|---|---|---|---|---|---|---|---|
| 19 | BINANCE:LINKUSDT 4H | yes | - | 0 | 3 | 4 | the extra alerts of 1.0.0 belong to older ranges; the impulse itself breaks out of one of them |
| 20 | CBOT:ZC1! 5m | no | no | 0 | 0 | 0 | no range forms after the impulse |
| 21 | OANDA:HK33HKD 15m | yes | yes | 2 | 1 | 2 | a breakout upwards fails 11 bars before the labelled one |
| 22 | OANDA:GBPAUD 4H | yes | yes | 1 | 2 | 2 |  |
| 23 | NYSE:KO 1H | yes | yes | 5 | 4 | 5 | a breakout upwards fails 14 bars before the labelled one |
| 24 | BINANCE:ADAUSDT 15m | no | - | 3 | 2 | 3 | the range starts 11 bars late |
| 25 | OANDA:ESPIXEUR 5m | no | - | 3 | 3 | 3 | a range starts 5 bars late and ends quietly within the labelled range; the next one starts 34 bars late |
| 26 | OANDA:EURCAD 1H | no | no | 7 | 7 | 9 | the range starts 5 bars late, so the case counts as missed; the breakout alert comes on the labelled bar |

| Total | 0.9.3 | 1.0.0 | Target |
|---|---|---|---|
| Ranges found | 4 of 8 (50%) | 4 of 8 (50%) | at least 80% |
| Breakouts found | 3 of 5 (60%) | 3 of 5 (60%) | at least 80% |
| Extra alerts per case | 2.6 (21 in total) | 2.8 (22 in total; 28 with failed breakouts) | at most 1 |

- **All 26 cases:** version 1.0.0 finds 18 of 26 ranges (69%) and 10 of 20 breakouts (50%), with 2.3 extra alerts per case (59 in total; 73 with failed breakouts). Version 0.9.3 finds 18 of 26 and 11 of 20, with 1.7 extra alerts per case (44 in total).
- **Two rules tested on this round** (§12.7, D32): an earlier range start and a three-bar breakout. They found 10 of the 15 breakouts of rounds 1 to 3, but on this round they found no breakout more and added three extra alerts in case 19. Neither was adopted.

## Results of version 1.0.0, rounds 1 to 3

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
