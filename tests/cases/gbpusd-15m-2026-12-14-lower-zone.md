# Calibration case 2: GBPUSD 15m, the lower zone, 2026-12-10 to 2026-12-14

The project owner marked this zone while reviewing M3 on the live chart. It led to the quiet continuation (decision D12) and to taps (decision D13); see "Changes after M3" in the [concept](../../docs/concept.md). It continues the [reference case](gbpusd-15m-2026-12-11.md) and uses its pixel scale (13.62 px per pip, measured upward).

## Source

- **Chart:** a screenshot of a GBPUSD 15-minute chart, taken on 2026-12-14. The screenshot is not part of the repository.
- **Owner's marking:** a hand-drawn zone from about 153 to 399 px. It is the lower zone of the reference case.
- **No market data in this file.** Only pixel values, bar times and events are recorded.

## What happens in the zone

Price trades in the zone twice. Times are bar open times in UTC.

| Time | What happens |
|---|---|
| 2026-12-10 19:45 | The range above the zone ends: price leaves it slowly downward, in the direction of the impulse that built it. |
| 2026-12-10 21:00 to 2026-12-11 07:15 | **First visit.** Price moves sideways in the zone for about ten hours. |
| 2026-12-11 07:30 | Price leaves the zone upward with a strong bar (#8 of the reference case). |
| 2026-12-11 17:30 to 2026-12-14 07:00 | **Second visit.** After the breakdown of the reference case, price returns and moves sideways in the zone again (r2 of the reference case, which starts at #48 and forms at #53). |
| 2026-12-14 07:15 | A down bar closes at 195 px. That is below the dense part of the second visit, but still inside the marked zone. |
| 2026-12-14 07:45 | A down bar closes at -7 px, below the marked zone. |

## Labels

Proposed from the owner's marking and remarks, and confirmed by the owner on 2026-12-14 (decision D11).

| Label | Expected |
|---|---|
| Range on the first visit | detected, with edges close to the marked zone |
| Range on the second visit | detected (r2) |
| Breakout of the second visit | on 2026-12-14 07:45, the first strong close below the marked zone; 07:15 is too early |

## Measured

### M3

- **First visit:** no range. The engine was IDLE after the quiet end of 2026-12-10 19:45, and no new impulse fired.
- **Second visit:** r2 forms on 2026-12-11 18:45. Its Core later moves up inside the zone. BREAKOUT_DOWN on 2026-12-14 07:15.

### M3a

Full history, without a calculation start. Edges converted to pixels.

| Time (UTC) | Core mode | Taps mode |
|---|---|---|
| 2026-12-10 22:15 | FORMING r0: Core 155 to 230 px, taps 1/1 | the same |
| 2026-12-10 22:30 | TAP_TOP; the Core grows to 155 to 381 px | the same; Taps 155 to 381 px |
| 2026-12-11 07:30 | BREAKOUT_UP from Core 176 to 342 px, n = 41, taps 4/3 | BREAKOUT_UP from Taps 155 to 381 px |
| 2026-12-11 18:45 | FORMING r2: Core 153 to 232 px, taps 2/1 | the same |
| 2026-12-14 03:45 | TAP_TOP, taps 3/1; Core 274 to 356 px, Taps 153 to 377 px | the same |
| 2026-12-14 06:45 | TAP_TOP, taps 4/1 | the same |
| 2026-12-14 07:15 | BREAKOUT_DOWN from Core 257 to 377 px, n = 55, taps 4/1 | the bar joins as a bottom tap, taps 4/2 |
| 2026-12-14 07:45 | IMPULSE | IMPULSE, BREAKOUT_DOWN from Taps 153 to 377 px, n = 57, taps 4/2 |

- **First visit:** detected in both modes through the quiet continuation. At its breakout the tap envelope (155 to 381 px) is close to the marked zone (153 to 399 px); the Core (176 to 342 px) is narrower.
- **Second visit, Core mode:** the breakout stays on 07:15. The Core has moved up to 257 to 377 px, so a close at 195 px is a strong close below it.
- **Second visit, Taps mode:** the tap envelope keeps the bottom that the range tested at its start (153 px, the bottom of the marked zone). The 07:15 bar is a tap, and the breakout comes at 07:45, as labelled.
- **Top edge:** the tap envelope ends at 377 px, 22 px (1.6 pips) below the top of the marked zone.

### M4

Full history, without a calculation start, default inputs. Both visits stay on the chart as past ranges.

| Time (UTC) | Core mode | Taps mode |
|---|---|---|
| 2026-12-11 08:15 | r0 enters the ledger as BROKEN upward, Core 176 to 342 px | the same, Taps 155 to 381 px |
| 2026-12-11 16:15 | REENTRY into r0 | the same |
| 2026-12-11 16:30 | | ACCEPTED r0 |
| 2026-12-11 18:15 | ACCEPTED r0 | |
| 2026-12-14 07:45 | CONSUMED r0, cut at 08:00 | the same |

- **r0:** drawn from 2026-12-10 21:00 to 2026-12-14 08:00, dotted once consumed. The second visit lies inside it.
- **r2:** after its breakout it enters the ledger as BROKEN downward and UNTESTED: Core 257 to 377 px in Core mode, Taps 153 to 377 px in Taps mode.

### M5

- **Link:** r2 links to r0 on its forming bar (2026-12-11 18:45 UTC), with ov 71% in Core mode and 97% in Taps mode. The forming alert names r0.
- **Two ranges, not one:** the second visit is not merged into the first. Its edges stay its own (Core 153 to 232 px at forming, later 257 to 377 px), as the owner expects: the zone is the same, the fair value inside it has shifted.

### M6

The 15m chart with a second timeframe of 1H, default inputs otherwise. Times are 1H bar open times in UTC. Each event appears on the first 15m bar after its 1H bar has closed, one hour later.

| 1H bar | Event | Shown on the 15m chart at |
|---|---|---|
| 2026-12-11 02:00 | FORMING on the first visit: Core 176 to 353 px, taps 1/2 | 03:00 |
| 2026-12-11 07:00 | BREAKOUT_UP decided by a strong bar, together with a new impulse; Core 145 to 352 px | 08:00 |
| 2026-12-14 00:00 | FORMING on the second visit: Core 276 to 378 px, linked to the first-visit range with ov 75% | 01:00 |
| 2026-12-14 07:00 | BREAKOUT_DOWN, Core 276 to 378 px, taps 2/2 | 08:00 |

- **First visit:** the 1H range forms about four hours after the 15m range (2026-12-10 22:15). Its Core lies inside the marked zone.
- **Second visit:** a separate 1H range, linked to the first one, as on 15m.
- **Breakout:** the 1H breakout of the second visit reaches the chart at 08:00, right after the 15m bar of 07:45 that carries the labelled breakout.
- **T2:** with a calculation start of 2026-11-01, the 1H timeframe requested on this 15m chart gave the same 20 events (from 2026-12-10 12:00) and the same 9 ledger records as the indicator on a 1H chart.

### M8

Full history, without a calculation start, default inputs, with the two-bar breakout (decision D20).

- **First visit, Core mode:** BREAKOUT_UP on 2026-12-11 07:15, one bar earlier than before, decided by two bars. The frozen range is the same: Core 176 to 342 px, n = 41, taps 4/3.
- **First visit, Taps mode:** unchanged, BREAKOUT_UP on 07:30 by a strong bar.
- **Second visit:** unchanged in both modes: 2026-12-14 07:15 in Core mode, 07:45 in Taps mode, as labelled.
