# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A TradingView indicator written in Pine Script. It detects **fair value ranges**: the consolidation zone a market forms after an unusually strong rise or fall (an impulse move). It must work on any instrument and on any timeframe.

Status: concept stage, no code yet. Update this file once real structure exists.

## Ground rules

- **Self-contained.** Work only from this repository and public documentation, such as the TradingView Pine Script reference. Do not read, reference or reuse code, notes or strategy material from other directories on this machine, even if they cover the same topic.
- **Public repository.** Everything here is published on GitHub. Commit nothing that isn't meant to be public: no personal data, account details, local paths or private trading setups.
- **English only.** This covers code, identifiers, input labels, tooltips, alert messages, comments, commit messages and docs.

## Tooling

There is no local build, lint or test toolchain. Pine Script compiles only inside TradingView:

- Paste the script into the Pine Editor and click "Add to chart". Compiler errors appear in the editor console.
- Testing is visual, on real charts. Use **Bar Replay** to check bar-by-bar behaviour. This matters most for the live range-update logic, because history and live bars must give the same result.
- Target Pine Script v6 (`//@version=6`).

## Concept (from the project brief)

1. **Impulse detection.** Find a rise or fall that is abnormal for *that* market. Thresholds must be relative to the instrument's own volatility, never absolute points or pips, because the indicator has to work on any instrument. The exact definition is still open.
2. **Range detection after the impulse.** This is the core problem. The range must be drawn while it is still forming in the live market. After every confirmed bar close, the indicator checks whether the range boundaries have shifted. This update logic will need repeated testing and iteration.
3. **Historical ranges.** Past ranges are detected too. Still open: how far back to look, and how long a range stays relevant.
4. **Overlapping ranges.** Price sometimes returns into an old range and forms a new one on top of it. Overlaps must be marked visibly. The way to show this is still open.
5. **Multiple timeframes.** Ranges are determined per timeframe.
6. **Alerts.**
   - (a) A range is forming on timeframe X.
   - (b) Price is breaking out of a range. A breakout means a strong move out of the range, which should reuse the impulse criterion.

**Reference example: GBPUSD, 2026-12-11.** Price trades in a lower range, then a strong rally forms an upper range. A strong drop then takes price back into the old lower range. This single chart shows the impulse → range → breakout → return-to-old-range cycle. The red/green position box on that chart is a manual TradingView drawing, not indicator output.

## Pine Script constraints that shape the design

- **Repainting.** Change range state only on confirmed bars (`barstate.isconfirmed`). The live bar may show a provisional state, but confirmed history must never be changed afterwards.
- **Higher-timeframe data.** `request.security()` repaints unless you use the non-repainting pattern: request `expr[1]` with `lookahead = barmerge.lookahead_on`. Use this when a chart shows ranges from another timeframe.
- **Drawing limits.** Boxes, lines and labels are each capped at 500 per script (`max_boxes_count`, `max_lines_count` and `max_labels_count` in `indicator()`). How much history to keep, and how to clean up old ranges, must be designed around these caps.
- **Alerts.**
  - `alertcondition()` adds conditions with static messages to the alert dialog.
  - `alert()` supports dynamic messages, for example to include the timeframe and range bounds, and fires through the "Any alert() function call" alert.
