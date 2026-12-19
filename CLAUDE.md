# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A TradingView indicator written in Pine Script v6. It detects **fair value ranges**: the consolidation zone a market forms after an unusually strong rise or fall (an impulse). It works on any instrument and any timeframe, and can show up to three timeframes in one chart.

Status: the concept is complete in [docs/concept.md](docs/concept.md). Implementation follows milestones M0 to M9 (§13 of the concept). M0 (platform probes), M1 (units and impulses), M2 (forming), M3 (endings, native alerts and markers), M3a (quiet continuation, taps and the Taps boundary), M4 (ledger of ended ranges), M5 (overlap links and the re-entry alert), M6 (higher timeframes, slim: early warning parked, D15), M7 (robustness: invariant checks, T3 to T6, T9) and M8 (calibration and the beta release v0.9.0, D21) are done. Version 0.9.1 adds a minimum length for alerts and new message texts (D22); the engine is the same as in 0.9.0. Version 0.9.2 adds the pullback to the messages (D23), again without an engine change. Version 0.9.3 adds a new display (D24): labels with tooltips, edge lines for past ranges, a compact view, colours by breakout direction and a POC line per range; the engine and the alerts are the same as in 0.9.2. Current milestone: **M9, version 1.0**. The beta misses the targets of §12.7, and the README names the measured rates. Version 1.0 needs more labelled cases from real use and labelled sideways stretches.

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
- **Harness:** [tests/harness/fvr_harness.pine](tests/harness/fvr_harness.pine) is the test runner (§12.2).
  - **Size limit:** the harness is close to Pine's limit of 100,256 compiled tokens. The bridge's `pine check` doesn't report this error; only the chart does. Keep check texts short, and build shared ones once per bar.
  - **Contents:** it holds a verbatim copy of the engine section of [src/fair_value_range.pine](src/fair_value_range.pine), meaning everything between `// ==== ENGINE BEGIN ====` and `// ==== ENGINE END ====`. After every engine change, copy that section over verbatim. To check that the copies match (no output means identical):
    `diff <(sed -n '/==== ENGINE BEGIN ====/,/==== ENGINE END ====/p' src/fair_value_range.pine) <(sed -n '/==== ENGINE BEGIN ====/,/==== ENGINE END ====/p' tests/harness/fvr_harness.pine)`
  - **Running it:** the harness feeds embedded cases onto chart bars, so it runs on any chart with at least 11,840 bars. Add it to a chart and read its result table at the top right (PASS or FAIL, one row per suite, with the first failure). Failed checks also go to Pine Logs.
    - **Case R:** the digitised reference bars of §12.6, on four engines (Core, Taps and Full at V = 67, and the free expanding V). It also checks the ledger record of r1 after #65 (§12.6.8).
    - **Synthetic cases (§12.5):** fed one after another on one engine, with a reset at each case start. Each case sets its boundary mode, N_keep and horizon, and compares its key events after the prefix with an expected string, plus the listed values and ledger records.
    - **Sideways suites N1 to N3:** generated in Pine with the PRNG of §12.5, 30 seeds 320 bars apart, each on a Core engine and a Taps engine. Their event rates must equal the two tables in §12.5.
- **Probes:** each file in [tests/probes/](tests/probes/) is a standalone script that answers one platform question (§12.3). Record each result below.
- **Reading results through the bridge:** Pine Logs can't be read through the bridge, so every test script also writes its result to a table, which `data tables` reads. Further notes:
  - The replay API exists only after `TradingViewApi.replayApi()` has resolved once.
  - Starting a replay can open a "resume last replay" dialog. Close it.
  - The study's `calculationTime()` gives the run time in ms, used for P7. It is a watched value: read it with `.value()`.
  - A hidden or covered TradingView window doesn't repaint the chart, so a page screenshot can show an old picture. `TradingViewApi.takeClientScreenshot()` renders the current state. Its image carries the account name: keep it out of the repo.
  - Don't change this indicator's inputs through the bridge (`indicator set`). It leaves the study in a "Can't parse pine" runtime error. For test runs, load a temporary copy with changed defaults instead.
  - With two TradingView tabs open, the bridge's command line and its MCP tools can address different tabs. The command line's screenshot can show a tab that doesn't render the script's drawings; the MCP `capture_screenshot` shows the visible tab, which can still run the previously loaded version. Check the study's legend before reading a screenshot.
  - Updating a script on the chart keeps the inputs of the version before, by position. A temporary copy with changed defaults therefore needs a fresh study: remove the test study first, then add the script again from the editor (Cmd+Enter). The bridge's smart compile can click Save instead, which opens a save dialog; cancel it.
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

The owner has confirmed that bar #30, the first strong close below the upper range's Core, is the expected breakout alert. The real bar times are still open (D10). Record them in `tests/cases/gbpusd-15m-2026-12-11.md`.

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

## Pine Script pitfalls

See §11.9 of the concept. The ones that break things silently:
- History on a conditionally called function's parameter is kept per call site.
- A ternary cannot return a tuple.
- v6 evaluates `and`/`or` lazily, so `ta.*` calls inside them may be skipped.
- Comparisons with `na` are always false.
