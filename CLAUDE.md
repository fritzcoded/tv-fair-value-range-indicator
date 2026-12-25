# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Impulse Fair Value Range" (short title FVR) is a TradingView indicator written in Pine Script v6. It detects **fair value ranges**: the consolidation zone a market forms after an unusually strong rise or fall (an impulse). It works on any instrument and any timeframe, and can show up to three timeframes in one chart.

Status: version 1.3.1. Milestones M0 to M9 (§13 of [docs/concept.md](docs/concept.md)) are done.

- **1.0** took over the rules of the owner's trial version: returned moves (§3.8), the drawn zone with tap numbers (§3.7, §3.9, §10.9), reopening (§4.5), 5 pending bars, a 55% cancel limit and no EXIT phase.
- **1.1** added the JSON alert format (§8.7, D9). Its rules and text alerts are those of 1.0.
- **1.2** changes three rules, first tried in the trial version: a range can start earlier (§3.10, D33), the drawn zone moves only from the second returned move on (§3.9, D34), and the range after a quiet exit needs an impulse of full strength (§4.4, D35). Round 5 of the labelled cases was the blind test, with criteria fixed in advance (§12.7).
- **1.3** asks more of a range before it forms: at most 40% pullback and taps at both edges, 2 + 1 (§3.11, D37). This is the owner's definition of a range and was not tested blind. The Core height is now also tested with the earlier start (§3.11), a fix. An impulse filter mutes alerts, by default those of ranges whose impulse did not start from a quiet phase (§3.12, §8.8, D38). Round 7 was its blind test.
- **1.3.1** changes one default: the impulse filter is "Both", so a range sends messages only if its impulse started from a quiet phase and has full strength (§8.8, D41). The engine and the harness are those of 1.3.0. The owner decided this after round 8, which tested the conditions of §3.11 blind: they hold together but keep only 80% of the accepted ranges, and they stay. A filter for impulses out of a sideways stretch keeps too few strong impulses and is not added (§12.7).
- **Targets of §12.7:** 1.3 meets none of the three. It draws 31 of 40 ranges and announces 27 of them with the default filter (1.2: 34 and 33), signals 14 of 30 breakouts (16 with the filter off, 1.2: 18) and sends 1.0 extra alerts per case with the default of 1.3.1 (41 on 40 cases, one too many; 1.3.0: 1.5, 1.2: 2.3). The README names the measured rates. The suite rates of 1.3 (§12.5) are the ceilings for later rule changes (D40).
- **Dropped rules:** the three-bar breakout (H5) failed rounds 4 and 5 (D32, D33), breakouts by the closes failed round 6 (D39). Don't propose them again without new evidence.
- **Next:** more labelled cases from real use, with labelled sideways stretches. All 40 cases are known now, so a new rule needs new charts.

The history of every change is in the "Changes" sections of the concept.

## Ground rules

- **Self-contained.** Work only from this repository and public documentation, such as the TradingView Pine Script reference. Do not read, reference or reuse code, notes or strategy material from other directories on this machine, even if they cover the same topic.
- **Public repository.** Everything here is published on GitHub. Commit nothing that isn't meant to be public: no personal data, account details, local paths, private trading setups or market data exported from TradingView.
- **English only.** This covers code, identifiers, input labels, tooltips, alert messages, comments, commit messages and docs.
- **Document every function.** Put a Pine doc block directly above each function in every script (indicator, harness, probes):
  - `// @function`: what it does, with the concept section it implements.
  - `// @param`: one line for every parameter, in order. Say if the function changes the argument in place.
  - `// @returns`: what comes back, for tuples every element. Leave it out only if the function returns nothing useful.
  - The Pine Editor shows these blocks when you hover over a call.
- **README.md is the public documentation.** Update it in the same change whenever features, inputs, alerts, usage or project status change. Write it for TradingView users, not for people developing this repo. Development notes belong in this file instead.
- **Contributions.** [CONTRIBUTING.md](CONTRIBUTING.md) and the forms in `.github/ISSUE_TEMPLATE/` are for other people. Keep them in line with the test procedure below.
- **License.** The repository is under the Mozilla Public License 2.0 ([LICENSE](LICENSE)). Every script starts with `//@version=6`, followed by the license notice. Add it to new scripts too.
- **Version number.** It stands in the header of `src/fair_value_range.pine` and in the README status. Change both together. [docs/tradingview-description.txt](docs/tradingview-description.txt) names it too. After a rule change, measure the cases in [tests/cases/calibration.md](tests/cases/calibration.md) again and update the README's known limits and the description.
- **TradingView description.** [docs/tradingview-description.txt](docs/tradingview-description.txt) is the text for publishing the script on TradingView. TradingView's script publishing rules apply: English, plain ASCII, its own formatting tags, no links to other websites (GitHub included), no calls for comments, and every claim backed by a measurement.
- **docs/concept.md is the specification.** To change a rule, change it there first, then in the code and in the harness. Its expected values (§12.5, §12.6) are the golden master for every test.

## Tooling

There is no local build, lint or test toolchain. Pine Script compiles only inside TradingView.

- **Compile and run:** paste a script into the Pine Editor and click "Add to chart". Compiler errors appear in the editor console. Use Bar Replay to check bar-by-bar behaviour.
- **TradingView MCP Bridge:** use [TradingView MCP Bridge](https://github.com/tradesdontlie/tradingview-mcp) for chart access. It is not part of this repo. If its tools are available, use them to compile scripts, load them on a chart, set inputs, step through replay and read the Data Window, Pine Logs and screenshots.
  - **Setup:** register it with local scope, so no paths end up in the repo: `claude mcp add --scope local tradingview -- node <install-path>/src/server.js`.
  - **Requirement:** TradingView Desktop must run with `--remote-debugging-port=9222`.
- **Harness:** two test scripts (§12.2), because one script with all tests exceeds Pine's limit of 100,256 compiled tokens. The bridge's `pine check` doesn't report that error; only the chart does. The indicator itself has room: 1.3 still loads with 1,500 added lines of arithmetic. A measuring copy with all 40 cases in a `switch` went over the limit; with the cases in one string it loads.
  - **Cases:** [tests/harness/fvr_harness.pine](tests/harness/fvr_harness.pine) runs the reference case (§12.6) in Core, Full and Taps mode and the synthetic cases S1 to S44 (§12.5), 52 runs, plus the scan check of M1. Each run compares the key events, the state after the last bar, and two checksums over every output of every bar (V fixed at 67, and the free expanding V). It needs 3,185 bars (the first chart bar, 50 by default, plus 3,135).
  - **Suites:** [tests/harness/fvr_suites.pine](tests/harness/fvr_suites.pine) runs the sideways suites N1 to N3 in Core and Taps mode and compares the rates of §12.5 and a checksum. It needs 9,650 bars (50 plus 9,600).
  - **Running them:** they feed embedded or generated bars onto chart bars, so they run on any chart with enough bars. Read the result table at the top right (PASS or FAIL, one row per case).
  - **Engine copies:** both files hold a verbatim copy of the engine section of [src/fair_value_range.pine](src/fair_value_range.pine), meaning everything between `// ==== ENGINE BEGIN ====` and `// ==== ENGINE END ====`. After every engine change, copy that section over verbatim. To check the copies (no output means identical):
    `for f in fvr_harness fvr_suites; do diff <(sed -n '/==== ENGINE BEGIN ====/,/==== ENGINE END ====/p' src/fair_value_range.pine) <(sed -n '/==== ENGINE BEGIN ====/,/==== ENGINE END ====/p' tests/harness/$f.pine); done`
  - **After a rule change:** work out the new expected values first and write them into §12.5 and §12.6. A checksum only says that something differs; the event log and the state text of the same row say where.
- **Probes:** each file in [tests/probes/](tests/probes/) is a standalone script that answers one platform question (§12.3). Record each result below.
- **Reading results through the bridge:** Pine Logs can't be read through the bridge, so every test script also writes its result to a table, which `data tables` reads. Further notes:
  - The replay API exists only after `TradingViewApi.replayApi()` has resolved once.
  - Starting a replay can open a "resume last replay" dialog. Close it.
  - The study's `calculationTime()` gives the run time in ms, used for P7. It is a watched value: read it with `.value()`.
  - A hidden or covered TradingView window doesn't repaint the chart, so a page screenshot can show an old picture. `TradingViewApi.takeClientScreenshot()` renders the current state. Its image carries the account name: keep it out of the repo.
  - Don't change this indicator's inputs through the bridge (`indicator set`). It leaves the study in a "Can't parse pine" runtime error. For test runs, load a temporary copy with changed defaults instead.
  - With two TradingView tabs open, the bridge's command line and its MCP tools can address different tabs. The command line's screenshot can show a tab that doesn't render the script's drawings; the MCP `capture_screenshot` shows the visible tab, which can still run the previously loaded version. Check the study's legend before reading a screenshot.
  - Updating a script on the chart keeps the inputs of the version before, by position. A temporary copy with changed defaults therefore needs a fresh study: remove the test study first, then add the script again from the editor (Cmd+Enter). The bridge's smart compile can click Save instead, which opens a save dialog; cancel it.
  - The button "Add to chart" is found reliably by `[data-qa-id=add-script-to-chart]`. Its title is gone while the mouse is over it.
  - `setSymbol(symbol, {interval})` ignores the interval. Use `setSymbol(symbol, () => setResolution(period))`, and accept a result only if its table row names the script variant, the symbol and the period.
  - For T2 (a requested slot against a chart of that timeframe), set a calculation start in both temporary copies. Without it, the two charts load different history and their ranges can differ.
  - `pine new` only replaces the text in the open editor; the script that was open stays open. For a new script, use the editor's menu (title, "Create new", "Indicator") and check that the title has changed before you write anything.
  - A study keeps its saved inputs by position. Declare a new input last, and give it the `group` in which it should appear.
  - In a background tab TradingView doesn't redraw the legend. The study list and the tables are still correct.
  - Debug mode checks the invariants of §3.6. The debug table's first row shows the number of warnings per check, and the first 10 warnings follow as rows starting with "WARN".
  - A symbol expression such as `GBPUSD*1000` keeps the base symbol's tick size.
  - Bar Replay can load history bars that differ by one tick from the normal chart. When a history-versus-replay comparison (T1) differs, compare the bars' OHLC first.

## Architecture

The concept spells out every detail. These points span several sections:

- **Engine vs chart side.**
  - **Engine:** one deterministic state machine per timeframe slot, covering phases, the current range and the ledger of ended ranges. Its output depends only on the slot's own confirmed bars. It uses no drawings, no UDTs and no `varip`. barstate flags only decide when the state is exported, never the logic. All `[]` history references are taken unconditionally at the top of each bar (§2.2, §11.9).
  - **Chart side:** draws boxes, markers, alerts and the status table from the exported state only, and changes drawings and markers only in confirmed executions. One exception: a requested slot whose new state is present only on the live chart bar is also drawn in that bar's unconfirmed executions (§7.4). Native alerts go out in the confirmed execution, requested alerts on the first execution of the arrival bar (§8.3).
- **Slots.** There are up to three slots. A native slot runs the engine on the chart's bars. A requested (higher) slot runs the same engine inside `request.security()`: its per-bar fields are returned with `[1]` and `lookahead_on`, and its state array only on the last bar (§7).
- **One pass over history.** Every engine processes its history exactly once. Historical ranges are therefore exactly what a live user would have seen, and nothing is searched backwards (§5.1).
- **Units.** Every threshold is a multiple of V, the median true range, or V_r, the range's own unit. Never use points, pips or percent (§1.2).

## Reference case

GBPUSD 15m, 2026-12-11. The screenshot is not part of the repo. Its 65 digitised bars, measured in pixels, and the expected events for every bar are in §12.6.

The owner has confirmed that bar #30, the first strong close below the upper range's Core, is the expected breakout alert. The real bar times and the measured events are in [tests/cases/gbpusd-15m-2026-12-11.md](tests/cases/gbpusd-15m-2026-12-11.md).

## Platform probe results

Fill this table in M0. If a probe fails, update the concept first, using the fallbacks in §12.3.

| Probe | Result | Date |
|---|---|---|
| P1 Rollback and replay | Pass. Live and in Bar Replay (bar steps and 1-minute updates), `var` scalars, arrays and boxes are rolled back on every unconfirmed execution. Replay updates have isrealtime 1 and isconfirmed 0, and each replayed bar gets a confirmed execution. At the box limit, `box.all` briefly exceeds `max_boxes_count`. | 2026-12-14 |
| P2 Requested state | Pass. On GBPUSD 15m, a `var` counter and an array sum requested on 60 and D equal the native 60 and D charts. | 2026-12-14 |
| P3 Snapshot timing | Pass. Each requested field changes on the same chart bar as `timeframe.change()`: in history (1m and 15m), on every confirmed replay execution and live (5, 15 on 1m). In replay, fields can lag on unconfirmed executions, and the confirmed execution can run twice. | 2026-12-14 |
| P4 Session alignment | Pass. No D or W bar ends inside a chart bar on 15m and 1H: GBPUSD, AAPL (extended session), SPX, BTCUSDT. Forex Friday D bars close nominally inside the weekend pause. | 2026-12-14 |
| P5 Far-past boxes | Fail, fallback adopted. A box whose left edge lies 30 days before the first bar is drawn and clipped, but its text appears outside the box, at the right edge, twice. The renderer clamps the left edge to the first chart bar (concept §10.1). | 2026-12-14 |
| P6 Live alerts | Pass. On GBPUSD 1m, one alert on "Any alert() function call" for 32 full bars: exactly one "once per bar" and one "once per bar close" message per bar, each with all three lines. Latency 0 to 1 s after the bar open or close. | 2026-12-14 |
| P7 Structure and cost | Pass. The 24-element site with an array compiles. On GBPUSD 15m (21,646 bars, 3 requests of 5,000 bars) work factor 1 takes 8.9 s; the plan limit is 40 s (RE10110 between factors 6 and 10). Time grows by about 8.3 s per factor. | 2026-12-14 |
| P8 State export | Pass. For 60 and D, the state arrives exactly on the chart bars of the last slot bar in history, on every replay bar and live (slot 5 on 1m), with the content of the per-bar fields and without a runtime error. | 2026-12-14 |

## Test results

Results of the chart tests of §12.4 that need a live chart or a second chart.

| Test | Result | Date |
|---|---|---|
| T2 Requested equals native | Pass. GBPUSD, slot 60 on 15m against the native 60 chart, Calculation start 2026-11-01: 20 of 20 events from 2026-12-10 12:00 and 9 of 9 ledger records identical. | 2026-12-14 |
| T7 Live alerts | Pass. GBPUSD 1m with slots 1m, 5m and 15m (K = 2 for more events), one alert on "Any alert() function call". Four alerts fired, each once, with the script's text and the "bar closed" suffix: requested ones at the arrival bar's open (0 s), the native one at the bar close. Every execution of a requested arrival bar (26 to 29 per bar) carried the same full message from the first one. The native confirmed execution ran twice per bar, with the same message, and was sent once. | 2026-12-15 |
| Load with three slots | Pass. GBPUSD 15m with slots 15m, 1H and 4H: 375 boxes (limit 500), 3.7 s calculation time, no runtime error, 9/9/8 ledger records. | 2026-12-15 |
| Invariants (M7) | Pass. Debug mode on GBPUSD, BTCUSDT, AAPL, ES1! and XAUUSD, charts 5m (slots 1H, 4H), 1H (4H, D) and D (W, M): 0 warnings. A copy with every check deliberately broken raised warnings for all eight checks. | 2026-12-15 |
| T3 Live equals reload | Pass. GBPUSD 1m with slots 1m, 5m and 15m, debug on, 45 minutes live from 07:26 UTC, then a fresh reload: the 19 event and alert rows of the live window are identical, and so are the 10 ledger records except their age, one higher after the reload one bar later. | 2026-12-15 |
| T4 Start independence | Pass. GBPUSD 15m, Calculation start 2026-03-02 and 2026-03-30 (about 1,900 bars apart): per-day hashes of all events, statuses, Core edges, n and links are identical on all 214 days from the first day both runs start IDLE (2026-04-09). | 2026-12-15 |
| T5 Scale invariance | Pass. GBPUSD 15m against GBPUSD*1000: 221 event, alert and ledger rows identical, 656 prices exactly × 1000. The expression keeps GBPUSD's tick (0.00001), so the tick floors do not scale; they don't bind on GBPUSD. | 2026-12-15 |
| T6 Load and budget | Pass. GBPUSD 15m, slots 15m, 1H and 4H, 30 kept, debug on, 21,712 bars: 375 boxes (limit 500), 58 plots (limit 64), 4.2 s, no error, 0 invariant warnings. | 2026-12-15 |
| T8 Harness (M8) | Pass. Candidate restart at 0.75 V (D18): every suite of 12.5 and 12.6 passes on GBPUSD 15m. With the old 0.25 V in the harness, it fails at #46 and in S8, S27, N2 and N3. | 2026-12-15 |
| Reference day (M8) | Pass. GBPUSD 15m at the real V: all alerts from 2026-12-10 22:15 on are the same as before the new restart threshold, 0 invariant warnings. | 2026-12-15 |
| T9 Illiquid symbol | Pass. 1m, debug mode: ZO1! (tick 0.25, 11,720 bars) 115 ranges formed, 69 breakouts; PA1! (tick 0.5, 21,501 bars) 55 formed, 19 breakouts. Smallest V 4 ticks and smallest Core at forming 2 ticks on both: the floors bind and hold. | 2026-12-15 |
| T8 Harness with the two-bar breakout (M8) | Pass. D20: every suite of 12.5 and 12.6 passes on GBPUSD 15m, with S28. Counter-tests: without the two-bar clause, S28, N2 and N3 fail in both modes; without the gap guard on the first bar, only S28 fails. | 2026-12-16 |
| Reference day with the two-bar breakout (M8) | Pass. GBPUSD 15m at the real V: from 2026-12-10 22:15 on, only the breakout of the lower zone differs (Core mode 07:15 instead of 07:30 UTC, accepted by the owner). Taps mode is unchanged there. 0 invariant warnings in both modes. | 2026-12-16 |
| Failure rate of two-bar breakouts (M8) | Pass. 20 charts not used before, 421,811 bars: 89 of 800 two-bar breakouts end FAILED (11%), against 884 of 4,043 strong-bar breakouts (22%). | 2026-12-16 |
| Labelled cases with 0.9.0 (M8) | Targets missed (D21). The 18 cases of [tests/cases/calibration.md](tests/cases/calibration.md), default inputs: 14 of 18 ranges and 8 of 15 breakouts found, 29 extra alerts. 0 invariant warnings on all 18 charts. | 2026-12-16 |
| Alert texts and 12-bar rule (0.9.1) | Pass. GBPUSD 15m with slots 15m, 1H and 4H, all alerts on. With the minimum at 4 bars, all 204 messages match those of 0.9.0 field by field. With 12 bars, the 105 breakout, failed, mature and former-range messages are exactly the expected ones. Default inputs against a throwaway model on 8,200 bars: 115 of 116 new-range and breakout messages identical; the last one differs because of a rounding tie in the model (0.75 V), and 0.9.0 forms that range on the same bar as 0.9.1. 0 invariant warnings. Live: the first alert of a watchlist alert with 0.9.1 came 1 s after the bar close, with the text of §8.4 (range of 20 bars). | 2026-12-16 |
| After a failed breakout (§12.7) | No effect. Throwaway Pine study, 20 charts, 407,089 bars, criteria fixed in advance: 660 trades to the other Core edge, 67.3% reached, chance 67.2%. The trades of the study match a Python copy on 11 of 11. Failure rate by length: 21% for ranges with at least 12 bars, 21% for shorter ones. | 2026-12-16 |
| Pullback in the messages (0.9.2) | Pass. GBPUSD 15m with slots 15m, 1H and 4H, all alerts on, minimum 4 bars: without the new part, all 204 messages equal those of 0.9.1. Against a throwaway model no pullback differs in Core, Taps and Full mode (350 new-range and breakout messages found in both). The other differences are rounding ties and the model's warm-up on 4H. With the impulse of one slot hidden, its messages leave the part out. Live on 1m (two runs, 73 minutes, K = 2): all 4 alerts, one of them from a requested slot, equal a fresh calculation. On 34 arrival bars of requested slots, the pullback text never changed after the slot's fields had appeared. 0 invariant warnings. | 2026-12-17 |
| Arrival of two requested slots | Open. On GBPUSD 1m with slots 2m and 4m, the fields of both slots appeared on different executions in 8 of 11 bars on which both slots had a new bar (1 to 3 executions apart). All requested messages share one `alert()` call with `alert.freq_once_per_bar`, so the later message of two on the same bar is probably not sent. Not yet tested with a real alert. | 2026-12-17 |
| New display (0.9.3) | Pass. BTCUSD 15m, 22,334 bars, Relevance horizon 2000. With View "Detailed", Colours "Timeframe", Past ranges "Bands" and the POC off, the candidate equals 0.9.2 in debug mode: 40 event rows, 10 alert rows and 10 ledger records, and 10 boxes without their texts; with slots 15m, 1H and 4H 40 event rows, 10 alert rows, 29 ledger records and 30 boxes. 0 invariant warnings. Default look with three slots: 375 boxes, 93 labels, 273 lines, 90 linefills, 58 plots, 4.2 s, no error; the label colours match the way each of 30 ranges ended. POC against a throwaway model from the chart's bars: the same row on 13 of 13 ranges (10 on 15m, 3 on 1H); 2 prices differ by one tick, a rounding tie of half a tick. The engine section equals the harness copy. Not checked: the POC live against a reload, a chart without volume. | 2026-12-19 |
| T8 Harness (1.0) | Pass. BTCUSD 15m: cases 40 of 40 rows (1.5 s), suites 6 of 6 rates and checksums (8.7 s). Counter-test with 4 instead of 5 pending bars: 18 of 40 rows fail. | 2026-12-20 |
| Invariants (1.0) | Pass. Debug mode with three slots on GBPUSD, BTCUSD, AAPL, ES1! and XAUUSD, charts 5m (slots 1H, 4H), 1H (4H, D) and D (W, M): 0 warnings and 0 V mismatches on all 15 charts. | 2026-12-20 |
| T6 Load and budget (1.0) | Pass. GBPUSD 15m, slots 15m, 1H and 4H, 30 kept, debug on, 20,144 bars: 378 boxes and 393 labels (limits 500), 273 lines (limit 300), 90 linefills, 58 plots (limit 64), 3.0 s, no error. | 2026-12-20 |
| Reference day (1.0) | Pass. GBPUSD 15m at the real V, original feed, full history: alerts at #7, #25, #30 and #59 on the same bars and with the same edges as 0.9.3, confirmations two bars later (5 pending bars), 0 invariant warnings. On six other GBPUSD feeds both versions also agree with each other, but the breakout of the upper range comes at #30 on two of them and at #37 on four: the real V is at the edge of the robust span (§12.6.13). Compare the reference day only on the original feed. | 2026-12-20 |
| Labelled cases (1.0) | Targets missed (D25). The 18 cases of [tests/cases/calibration.md](tests/cases/calibration.md), default inputs, measured in TradingView with a copy of the script that lists its alerts: 14 of 18 ranges, 7 of 15 breakouts, 37 extra alerts (45 with "Alert: failed breakout" on). Control with 0.9.3 and the same tool: 14, 8 and 23, as published apart from one alert. 0 invariant warnings. | 2026-12-20 |
| Labelled cases, round 4 (1.0) | Targets missed (D32). Cases 19 to 26 of [tests/cases/calibration.md](tests/cases/calibration.md), default inputs, measured in TradingView with the copy that lists its alerts: 4 of 8 ranges, 3 of 5 breakouts, 22 extra alerts (28 with "Alert: failed breakout" on). 0.9.3 with the same tool: 4, 3 and 21. The throwaway model gives the same per case; with the two rules H4 and H5 (12.7) it finds the same and 25 extra alerts. Invariants not checked (debug mode off). | 2026-12-20 |
| T8 Harness (1.2) | Pass. EURCAD 15m: cases 44 of 44 rows (1.3 s), suites 6 of 6 rates and checksums (7.7 s). Counter-tests: without the earlier start (§3.10) 39 of 44 rows fail, with a drawn zone that moves from the first returned move on (§3.9) 32, without the strength condition (§4.4) 3 (S2, S21, S38). | 2026-12-22 |
| Reference day (1.2) | Pass. GBPUSD 15m at the real V, original feed, full history: alerts at #7, #23, #30 and #55, confirmations at #12 and #35. Against 1.0, measured again as a control, every range forms on the same bar and starts 2 to 5 bars earlier; the breakouts come on the same bars. 0 invariant warnings. | 2026-12-22 |
| Labelled cases (1.2) | Target for ranges met, targets for breakouts and extra alerts missed. All 40 cases of [tests/cases/calibration.md](tests/cases/calibration.md), default inputs, measured in TradingView with the copy that lists its alerts: 34 of 40 ranges, 18 of 30 breakouts, 92 extra alerts (114 with "Alert: failed breakout" on). Round 5 alone, the blind test: 13 of 14, 6 of 10 and 36 (43); 1.0 with the same tool: 10, 5 and 34 (39). The throwaway model gives the same per case on round 5. 0 invariant warnings. | 2026-12-22 |
| Invariants (1.2) | Pass. Debug mode with three slots on GBPUSD, BTCUSD, AAPL, ES1! and XAUUSD, charts 5m (slots 1H, 4H), 1H (4H, D) and D (W, M): 0 warnings and 0 V mismatches on all 15 charts. | 2026-12-22 |
| T6 Load and budget (1.2) | Pass. GBPUSD 15m, slots 15m, 1H and 4H, 30 kept, debug on, 20,287 bars: 378 boxes and 393 labels (limits 500), 273 lines (limit 300), 90 linefills, 58 plots (limit 64), 2.9 s, no error. | 2026-12-22 |
| Not run for 1.2 | T1 (history against replay), T2 (requested equals native), T3 and T7 (live) and T4, T5 and T9. The results above are from earlier versions. | 2026-12-22 |
| T8 Harness (1.3) | Pass. USDCHF 15m: cases 53 of 53 rows (2.3 s), suites 6 of 6 rates and checksums (10.5 s). Counter-tests: without the earlier start (§3.10) 48 of 53 rows fail, with a drawn zone that moves from the first returned move on (§3.9) 39, without the strength condition (§4.4) 2, without the pullback limit (§3.11) 2, without the tap condition (§3.11) 5, without the Core height of the whole range (§3.11) 1, without the impulse flags (§3.12) 3. | 2026-12-24 |
| Reference day (1.3) | Pass. GBPUSD 15m at the real V, original feed, full history (20,513 bars): every event of 1.2 on the same bar, with the same edges and texts (#7, #12, #19, #23, #30, #35, #53, #55). The impulse of r0 lacks strength and a quiet start, r1 lacks nothing, r2 lacks strength. The default filter mutes the breakout at #7; with the filter off all four messages come. 0 invariant warnings. | 2026-12-24 |
| Labelled cases (1.3) | All three targets missed (D37, D38). All 40 cases of [tests/cases/calibration.md](tests/cases/calibration.md), measured in TradingView with a copy that lists its alerts. Default inputs: 31 of 40 ranges drawn, 27 announced, 14 of 30 breakouts, 60 extra alerts (76 with "Alert: failed breakout" on). With the impulse filter off: 31 drawn, 31 announced, 16 breakouts, 74 extra alerts (91). The throwaway model gives the same per case, for the two other filter settings too. 0 invariant warnings. | 2026-12-24 |
| T2 Requested equals native (1.3) | Pass. Slot 60 on 15m charts against the native 60 chart, Calculation start 2026-11-02: GBPUSD, XAUUSD and BTCUSD, 3,086 slot bars with 597 event bars and 64 messages. Every field is identical, the flags of §3.12 included, and every message comes on the arrival bar. | 2026-12-24 |
| Invariants (1.3) | Pass. Debug mode with three slots on GBPUSD, BTCUSDT, AAPL, ES1! and XAUUSD, charts 5m (slots 1H, 4H), 1H (4H, D) and D (W, M): 0 warnings and 0 V mismatches on all 15 charts. | 2026-12-24 |
| T6 Load and budget (1.3) | Pass. GBPUSD 15m, slots 15m, 1H and 4H, 30 kept, debug on, 20,513 bars: 378 boxes and 393 labels (limits 500), 273 lines (limit 300), 90 linefills, 58 plots (limit 64), no error. 1.2 and 1.3 loaded in turn, four times each: 6.2 to 7.9 s and 6.5 to 7.4 s, with default inputs 2.9 to 4.3 s and 3.4 to 4.6 s. Single times from different days, such as the 2.9 s of 1.2 above, don't compare. | 2026-12-24 |
| T4 Start independence (1.3) | Pass. GBPUSD, XAUUSD and BTCUSD 15m, Calculation start 2026-10-05 and 2026-11-02 (about 1,800 to 2,700 bars apart): from the first bar of the criterion in §12.4 on, phases, states, drawn edges, taps, flags and messages are identical on 11,798 bars with 120 new ranges and 177 messages. Only 20 events of ranges from before that bar appear in the longer run alone, the last on 2026-11-13. | 2026-12-24 |
| T5 Scale invariance (1.3) | Pass. 15m, GBPUSD against GBPUSD*1000 (4,299 bars) and BTCUSD against BTCUSD*1000 (8,299 bars): all phases, states, events, taps, flags and messages (65 and 60) are identical, and every price × 1000. The expression keeps the base tick, so the tick floors don't scale; they don't bind here. | 2026-12-24 |
| T9 Illiquid symbol (1.3) | Pass after a fix. 1m, debug mode, ZO1! (tick 0.25) and PA1! (tick 0.5). In the first run, one range on each chart formed with a Core under 2 ticks: 1 tick on ZO1!, a single price on PA1!. The earlier start of 1.2 had been added after the height test. Since then, the height is also tested with the earlier start (§3.11). Second run: ZO1! 3,157 bars, 26 ranges formed, 19 breakouts; PA1! 23,403 bars, 38 formed, 22 breakouts. Smallest V 4 ticks and smallest Core at forming 2 ticks on both, 0 invariant warnings. Phase, key, status and n equal the throwaway model on every bar. | 2026-12-24 |
| T3 Live equals reload (1.3) | Pass. BTCUSDT 5 seconds with slots 5s, 30s and 1m, and BTCUSD 1m with slots 1m, 5m and 15m; K = 2, alerts from 6 bars, every alert class and debug mode on. 11 live sessions with a reload each (sessions cut off before the reload are not counted), 117 minutes in all, the longest 47 in one go: 630 event and alert rows (593 and 37). 1,245 live bars compared on all 22 outputs, 0 differences, 0 bars revised by the provider, 0 invariant warnings. A former-range message of a requested slot stands in the live log only: its state exists only on the slot's last bar (§7.2), so the log after a reload can't show it. Not covered: default inputs, JSON, alerts sent by TradingView, 1H, 4H and D slots, session breaks. | 2026-12-25 |
| Not run for 1.3 | T1 (history against replay), which has no result in this table, and T7 with a real alert (text or JSON) sent by TradingView. The result of T7 above is from an earlier version. | 2026-12-25 |
| Default filter "Both" (1.3.1) | Worked out, not measured again. The TradingView log of the 40 cases of 1.3 with the filter off names the impulse flags of every message. Applied to them, "Both" gives 31 ranges drawn, 27 announced, 14 of 30 breakouts and 41 extra alerts (56 with "Alert: failed breakout" on). The same way gives exactly the measured values of 1.3.0 for "Quiet start", and the throwaway model gives the same per case for all four settings. Reference day: "Both" mutes the messages at #7 and #55 and sends those at #23 and #30. | 2026-12-25 |
| Compile and engine copies (1.3.1) | Pass. The script compiles without errors, and the engine sections of both harness scripts are identical to the one of the script. | 2026-12-25 |
| Not run for 1.3.1 | Any run on a chart. Only a default, the version and the JSON build name change; the results of 1.3 above stand for the rest, with the same gaps (T1, T7). | 2026-12-25 |

## Pine Script pitfalls

See §11.9 of the concept. The ones that break things silently:
- History on a conditionally called function's parameter is kept per call site.
- A ternary cannot return a tuple.
- v6 evaluates `and`/`or` lazily, so `ta.*` calls inside them may be skipped.
- Comparisons with `na` are always false.
