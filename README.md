# Fair Value Range Indicator

A TradingView indicator that finds **fair value ranges**. A fair value range is the zone where price moves sideways after an unusually strong rise or fall.

> **Status:** beta, version 0.9.0. All planned features are in place, but the indicator still misses some ranges and many breakouts. Read [Known limits](#known-limits) before you rely on its alerts.

The indicator detects ranges, counts their taps, draws the current range and past ranges, marks a new range that forms inside an old one, and sends alerts when a range forms, breaks out or fails to break out. It does this for up to three timeframes in one chart: the chart's own and up to two higher ones.

## Idea

After a strong impulse move, a market often pauses and trades sideways in a range before its next move. The indicator:

- **Detects impulse moves** that are unusual for the instrument. Each move is measured against the instrument's own volatility, so the indicator works on any market: forex, indices, commodities, crypto or stocks.
- **Draws the range** that forms after the impulse. A faint outline appears as soon as a pause starts. Once the pause qualifies as a range, a solid box replaces the outline and updates on every closed bar.
- **Offers three kinds of range edges:**
  - **Core** (default): the dense zone where most candle bodies trade. Single wicks may stick out.
  - **Taps:** the widest zone the Core has covered, moved out to levels where price has turned twice.
  - **Full:** the highest high to the lowest low.
- **Counts taps.** A tap is a test of the top or bottom of the range. The counts show how well a range is established (see [Taps](#taps)).
- **Follows a move that continues slowly.** If price drifts out of a range in the direction of the impulse that built it, the next pause can become a new range, without a new impulse.
- **Shows past ranges.** A past range extends to the right until price has closed clearly beyond it on both sides; then it is cut at that bar. It disappears once price hasn't traded in it for a long time. Ranges that price hasn't revisited yet are highlighted.
- **Marks overlaps.** When price returns to an older range and forms a new one inside it, the overlap is shown as a band and named in the alert. The new range keeps its own edges: they are often a little shifted, because the market's fair value has moved since then. The link shows that this zone has stopped price before.
- **Shows up to three timeframes in one chart**, each in its own colour. Example: 15m ranges with the 1H and 4H ranges on top. Each higher timeframe is calculated on its own bars, so its ranges are the same as on a chart of that timeframe. A status table shows what each timeframe is doing.
- **Never repaints.** Every decision is taken on a closed bar. Past ranges are exactly what you would have seen live.

## Alerts

One TradingView alert with the condition "Any alert() function call" covers every alert type. Each message names the symbol, the timeframe, the range edges and the close. `taps 3/2` means three taps at the top and two at the bottom. Times are in the exchange's time zone. Alerts are sent when the bar closes. Examples (illustrative values):

- **Range forming:** a new range has formed after an impulse. If it forms inside an older range, the message names that range and how much of the smaller range lies in the overlap.
  `FVR | EURUSD 15m | RANGE FORMING after UP impulse | Core 1.10250 - 1.10380 | since 2026-03-02 04:00 (6 bars) | taps 2/1`
  `FVR | EURUSD 15m | RANGE FORMING after DOWN impulse | Core 1.10240 - 1.10330 | since 2026-03-04 09:00 (6 bars) | taps 1/1 | overlaps 15m range from 2026-03-02 04:00 (70%)`
- **Breakout:** price closes outside a range with a strong move. The message says what decided it: one strong bar, two bars that only together make a strong move (`two bars`), or an impulse. It also says whether the move continues the impulse that built the range or reverses it. The alert reports a breakout; it does not predict how far price will go.
  `FVR | EURUSD 15m | BREAKOUT DOWN (strong bar, reversal) | from Core 1.10250 - 1.10370 | close 1.10220 | taps 3/2`
- **Failed breakout:** price closes back inside the range within three bars of a breakout.
- **Range mature** (optional, off by default): a range has reached the chosen number of taps on each side.
  `FVR | EURUSD 15m | RANGE MATURE | Core 1.10250 - 1.10370 | taps 3/3`
- **Price in former range** (optional, off by default): price closes inside a past range for the first time since that range ended. Such a range is where price often stops and trades sideways again.
  `FVR | EURUSD 15m | PRICE IN FORMER RANGE | Core 1.10250 - 1.10370 | range from 2026-03-02 04:00 to 2026-03-02 09:15 | close 1.10300 | taps 3/2`

**Higher timeframes:** every timeframe that is switched on sends the same alerts. A higher timeframe's alert arrives at the start of the first chart bar after its own bar has closed, and ends with the time that bar closed:
`FVR | EURUSD 1H | BREAKOUT UP (impulse, reversal) | from Core 1.10250 - 1.10370 | close 1.10420 | taps 2/2 | 1H bar closed 10:00`
If several timeframes have an event at the same moment, they come in one alert, one line each.

A range can also end quietly, without an alert: price leaves it slowly, the range thins out, or it gets too old. A small circle marks that bar.

## Taps

A tap is a visit of the closing price to the top or bottom quarter of the range. The next tap on the same side counts only after price has closed back in the other half of the range. Taps therefore count how often price went to an edge and turned, not how many bars it spent there.

- **Counts:** the range's text and the alerts show the taps as top/bottom, for example `taps 3/2`. A small dot above or below a bar marks each tap.
- **Mature range:** a range with at least three taps on each side is labelled "mature". You can change the number, get an alert when a range becomes mature, and limit breakout alerts to mature ranges. By default the tap counts are only shown and don't decide whether an alert is sent.
- **Taps boundary:** with Boundaries set to Taps, the range's edges never move inward. An edge moves outward when the Core grows, or when price has turned twice at about the same level beyond the edge. A breakout is then signalled only beyond every edge the range has tested. Compared with Core, the breakout alert can come later, and a dip back to an old edge is not a breakout.

## Usage

1. Open the Pine Editor in TradingView, paste the contents of [src/fair_value_range.pine](src/fair_value_range.pine) into a new indicator and click "Add to chart".
2. To get alerts, create one alert on the indicator with the condition "Any alert() function call".
3. An alert keeps the script version and the inputs it was created with. After you update the script or change an input, delete the alert and create it again.

**On the chart:**

- **Candidate:** a dotted outline while the bars after an impulse are tested as a range. A small new high or low in the direction of the impulse belongs to the pause. A clear one shows that the impulse is still running, and the outline starts again.
- **Forming range:** a solid box with its bar count and its taps, such as "15m forming, 14 bars, taps 3/2". "Mature" means the range has enough taps on each side. "Migrating up" or "migrating down" means the range's value zone is drifting.
- **Unconfirmed breakout:** the box turns dashed and freezes. The breakout is confirmed three bars later, or fails if price closes back inside.
- **Past ranges:** a thin box from the range's start, extended to the right. A solid border means price hasn't come back into the range since it ended. A dashed border means price has closed inside it again (tested), or has closed inside it for at least two bars in a row (accepted). Once price has closed clearly beyond both edges, the box turns dotted and ends at that bar (consumed).
- **Range in old value:** when a forming range overlaps a past range by at least 30% of the smaller one, its text ends with "in old value". A dotted band marks the overlap and names the past range, and the past range's border gets thicker while the new range forms. A range links to at most two past ranges. The band stays after the new range has ended.
- **Colours:** each timeframe draws its boxes, bands and markers in its own colour, and its box texts start with the timeframe, such as "1H forming". A higher timeframe's boxes are placed by time, so they line up with that timeframe's bars.
- **Status table** (top right): one row per timeframe that is switched on, with its state (warm-up, idle, impulse, candidate or forming), the edges and bar count of its current range ("breakout pending" while a breakout is unconfirmed), and its last event. A higher timeframe's row describes its last closed bar. A timeframe that can't be used shows "disabled" and the reason: it is lower than the chart's timeframe, it repeats another timeframe, its bars don't end where chart bars end, or the chart type isn't standard candles or bars.
- **Markers:** a diamond when a range forms, a triangle for a breakout, an x for a failed breakout, a circle for a quiet end, a flag when price first returns into a past range and a small dot above or below a bar for a tap at the top or bottom.

**Inputs:**

| Input | Default | Meaning |
|---|---|---|
| Boundaries | Core | The edges used for the box, the breakout test and the alerts. Core: the zone where most candle bodies of the range lie. Taps: the widest zone the Core has covered, moved out to levels where price has turned twice. Full: from the lowest low to the highest high. |
| Impulse size (K) | 3.0 | How strong a move must be to count as an impulse, in units of the instrument's typical bar range. |
| Minimum range bars (M) | 6 | How many sideways bars a range needs before it forms. |
| Timeframe 1 | on, Chart, blue | The first timeframe, its colour and whether it is shown. "Chart" follows the chart's timeframe. |
| Timeframe 2 | off, 1H, orange | A second timeframe. It must be higher than the chart's timeframe. |
| Timeframe 3 | off, 4H, purple | A third timeframe. It must be higher than the chart's timeframe and differ from the others. |
| Ranges kept per timeframe | 10 | How many past ranges stay on the chart (up to 30). When there are more, consumed ranges are removed first, then tested ones, then untested ones, the oldest first in each group. |
| Relevance horizon (bars) | 500 | A past range disappears after this many bars of its own timeframe without price trading in it. |
| Alert: range forming / breakout | on / on | Which alerts are sent. The breakout alert includes failed breakouts. |
| Alert: price in former range | off | Sends an alert when price first closes inside a past range that it had not come back to since the range ended. |
| Show candidates | on | Draws the dotted candidate outline. |
| Second boundary | None | Also outlines another pair of edges (Core, Taps or Full) of the current range and of past ranges. |
| Show status table | on | Shows the status table at the top right. |
| Show taps | on | Shows the tap counts in the range's text and in the alerts, and a small dot on each tap bar. |
| Taps for a mature range | 3 | How many taps a range needs on each side to be called mature. |
| Alert: range mature | off | Sends an alert when a range becomes mature. |
| Breakout alerts: mature ranges only | off | Sends breakout and failed-breakout alerts only for ranges that were mature at the breakout. The markers stay. |
| Calculation start | off | Ignores bars before this time, so charts with different loaded history show the same ranges. |
| Debug mode | off | Shows the internal values in the Data Window, an event table and Pine Logs, and checks the indicator's internal rules. A broken rule appears as a warning in the table. |

**Adjusting it:** the defaults are the tested settings. For fewer and stronger ranges, raise "Impulse size (K)" in small steps, such as 3.25 or 3.5. If you see ranges that are too short, raise "Minimum range bars (M)".

## Known limits

The rules were checked on 18 charts on which a person had marked the range or confirmed a proposed one: forex, index futures, commodities, crypto and stocks, from 5 minutes to 1 day. In 15 of them the range ends with a breakout. The indicator ran with its defaults.

| Measured | Beta | Goal for version 1.0 |
|---|---|---|
| Ranges found, starting within two bars of the marked start | 14 of 18 (78%) | at least 80% |
| Breakouts signalled on the marked bar or the bar after | 8 of 15 (53%) | at least 80% |
| Extra alerts around the marked range | 1.6 per chart | at most 1 |

- **Small sample:** 18 charts are few, and most of them were also used to improve the rules. Expect weaker results on other charts. The charts and results are listed in [tests/cases/calibration.md](tests/cases/calibration.md).
- **Missed breakouts:** the typical reasons are a range that is found a few bars late or not at all, a Core that is narrower than the range you would draw by hand, and a breakout bar that is too weak. If the Core is too narrow for you, try the boundaries Taps or Full.
- **Failed breakouts:** on 20 other charts, about one breakout in five closed back inside the range within three bars (1,172 of 5,673).
- **No forecast:** after a breakout, price did not move further in its direction than chance would explain (10,367 breakouts on 31 charts). Use the alert as a hint to look at the chart, not as a trade signal.
- **Sideways markets:** the indicator can send alerts where you would see no range. In artificial sideways data it sends 1.4 to 1.7 alerts per 100 bars. On real charts this is not measured yet.
- **Chart types:** only standard candles and bars work, not Heikin Ashi, Renko or similar types.

Feedback from real use helps to reach version 1.0. Open a GitHub issue with the symbol, the timeframe, the time of the range and what you expected.

## Development

The script is written in Pine Script v6. The full specification is in [docs/concept.md](docs/concept.md).

During development the script is compiled and tested on live charts through [TradingView MCP Bridge](https://github.com/tradesdontlie/tradingview-mcp). This is a third-party MCP server, not affiliated with TradingView, that lets an AI coding assistant work with a locally running TradingView Desktop app. You don't need it to use the indicator.

## License

The indicator and all other files in this repository are published under the [Mozilla Public License 2.0](LICENSE). You may use, change and share them. If you share a changed version of a file, you must publish that file under the same license.

## Disclaimer

This indicator is for educational and informational purposes only. It is not financial advice.
