# Fair Value Range Indicator

A TradingView indicator that finds **fair value ranges**. A fair value range is the zone where price moves sideways after an unusually strong rise or fall.

> **Status:** early development version. It works on the chart's own timeframe: it detects ranges, draws the current range and sends alerts when a range forms, breaks out or fails to break out. Past ranges, overlaps and higher timeframes are not available yet.

## Idea

After a strong impulse move, a market often pauses and trades sideways in a range before its next move. The indicator:

- **Detects impulse moves** that are unusual for the instrument. Each move is measured against the instrument's own volatility, so the indicator works on any market: forex, indices, commodities, crypto or stocks.
- **Draws the range** that forms after the impulse. A faint outline appears as soon as a pause starts. Once the pause qualifies as a range, a solid box replaces the outline and updates on every closed bar.
- **Offers two kinds of range edges:**
  - **Core** (default): the dense zone where most candle bodies trade. Single wicks may stick out.
  - **Full:** the highest high to the lowest low.
- **Shows past ranges.** A past range extends to the right until price has traded through it on both sides. It disappears once it has aged out. Ranges that price hasn't revisited yet are highlighted.
- **Marks overlaps.** When price returns to an older range and forms a new one inside it, the overlap is shown as a band and named in the alert.
- **Shows up to three timeframes in one chart**, each in its own colour. Example: 15m ranges with the 1H and 4H ranges on top.
- **Never repaints.** Every decision is taken on a closed bar. Past ranges are exactly what you would have seen live.

## Alerts

One TradingView alert with the condition "Any alert() function call" covers every alert type. Each message names the symbol, the timeframe, the range edges and the close. Times are in the exchange's time zone. Alerts are sent when the bar closes. Examples (illustrative values):

- **Range forming:** a new range has formed after an impulse.
  `FVR | EURUSD 15m | RANGE FORMING after UP impulse | Core 1.10250 - 1.10380 | since 2026-03-02 04:00 (6 bars)`
- **Breakout:** price closes outside a range with a strong move. The message says whether one strong bar or an impulse decided it, and whether the move continues the impulse that built the range or reverses it.
  `FVR | EURUSD 15m | BREAKOUT DOWN (strong bar, reversal) | from Core 1.10250 - 1.10370 | close 1.10220`
- **Failed breakout:** price closes back inside the range within three bars of a breakout.
- **Planned:** an optional early warning when price on the chart's timeframe moves beyond a higher-timeframe range before that higher-timeframe bar has closed.

A range can also end quietly, without an alert: price leaves it slowly, the range thins out, or it gets too old. A small circle marks that bar.

## Usage

1. Open the Pine Editor in TradingView, paste the contents of [src/fair_value_range.pine](src/fair_value_range.pine) into a new indicator and click "Add to chart".
2. To get alerts, create one alert on the indicator with the condition "Any alert() function call".

**On the chart:**

- **Candidate:** a dotted outline while the bars after an impulse are tested as a range.
- **Forming range:** a solid box with its bar count. "Migrating up" or "migrating down" means the range's value zone is drifting.
- **Unconfirmed breakout:** the box turns dashed and freezes. The breakout is confirmed three bars later, or fails if price closes back inside.
- **Markers:** a diamond when a range forms, a triangle for a breakout, an x for a failed breakout and a circle for a quiet end.

**Inputs:**

| Input | Default | Meaning |
|---|---|---|
| Boundaries | Core | Core: the zone where most candle bodies of the range lie. Full: from the lowest low to the highest high. |
| Impulse size (K) | 3.0 | How strong a move must be to count as an impulse, in units of the instrument's typical bar range. |
| Minimum range bars (M) | 6 | How many sideways bars a range needs before it forms. |
| Alert: range forming / breakout | on / on | Which alerts are sent. |
| Show candidates | on | Draws the dotted candidate outline. |
| Show other boundary | off | Also outlines the boundary type that is not selected. |
| Calculation start | off | Ignores bars before this time, so charts with different loaded history show the same ranges. |
| Debug mode | off | Shows the internal values in the Data Window, an event table and Pine Logs. |

## Development

The script is written in Pine Script v6. The full specification is in [docs/concept.md](docs/concept.md).

During development the script is compiled and tested on live charts through [TradingView MCP Bridge](https://github.com/tradesdontlie/tradingview-mcp). This is a third-party MCP server, not affiliated with TradingView, that lets an AI coding assistant work with a locally running TradingView Desktop app. You don't need it to use the indicator.

## Disclaimer

This indicator is for educational and informational purposes only. It is not financial advice.
