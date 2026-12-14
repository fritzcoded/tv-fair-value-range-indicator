# Fair Value Range Indicator

A TradingView indicator that finds **fair value ranges**. A fair value range is the zone where price moves sideways after an unusually strong rise or fall.

> **Status:** in development. The concept is complete and implementation has started. There is no usable script yet.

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

## Planned alerts

One TradingView alert ("Any alert() function call") covers all timeframes. Each message names the symbol, the timeframe, the range edges and the close.

- **Range forming:** a new range has formed after an impulse.
- **Breakout:** price closes outside a range with a strong move.
- **Failed breakout:** price closes back inside the range within three bars of a breakout.
- **Early warning** (optional, off by default): price on the chart's timeframe moves beyond a higher-timeframe range before that higher-timeframe bar has closed.

## Usage

Installation instructions will follow with the first release.

## Development

The script is written in Pine Script v6. The full specification is in [docs/concept.md](docs/concept.md).

During development the script is compiled and tested on live charts through [TradingView MCP Bridge](https://github.com/tradesdontlie/tradingview-mcp). This is a third-party MCP server, not affiliated with TradingView, that lets an AI coding assistant work with a locally running TradingView Desktop app. You don't need it to use the indicator.

## Disclaimer

This indicator is for educational and informational purposes only. It is not financial advice.
