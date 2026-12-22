# Impulse Fair Value Range: Concept

This document specifies version 1 of the indicator "Impulse Fair Value Range" (short title FVR): what it computes, in which order, with which defaults, and how it is verified. It is the reference for `src/fair_value_range.pine`. Rules are changed here first and then in the code.

**Scope of version 1**

- Up to three timeframe slots per chart. Each slot uses the chart's timeframe or a higher one.
- Standard bar and candle charts only.
- Every decision is taken on a confirmed bar of the slot's timeframe. An earlier higher-timeframe signal, the early warning (7.5), is parked.
- An indicator only. It places no orders and reports no strategy statistics.

**Conventions**

- Every threshold is a multiple of the volatility unit V or of the range unit V_r (section 1), never points, pips or percent of price. Two tick floors guard against degenerate data: V is at least 4 ticks, and a Core must be at least 2 ticks tall to form.
- t counts bars of the slot's own timeframe. o_t, h_t, l_t and c_t are that bar's open, high, low and close.
- The walk-through numbers (12.6) are screen pixels digitised from a screenshot. They are not prices.
- D1 to D36 refer to the decisions at the end of this document.

## 1. Definitions

### 1.1 Terms

| Term | Meaning |
|---|---|
| Slot | One timeframe the indicator analyses. There are three slots (section 7). |
| Native slot | A slot whose timeframe equals the chart's. Its engine runs on the chart bars. |
| Requested slot | A slot with a higher timeframe. Its engine runs inside `request.security()`. |
| Engine | The per-slot state machine of sections 2 to 6, including the slot's ledger. The code is the same for every slot. |
| Chart side | Rendering, markers, alerts and the status table. It holds no range state of its own. |
| Counted bar | A slot bar with valid prices whose open time is at or after Calculation start. Only counted bars enter the engine. |
| Body | [bLo_t, bHi_t] = [min(o_t, c_t), max(o_t, c_t)]. |
| Impulse | An unusually large, efficient move of closes that is still at its extreme (section 2). Its direction is d = +1 or -1. |
| Origin O, extreme X | O is the close where the current impulse started. X is the most extreme close in direction d since then, tracked in IMPULSE and CANDIDATE. |
| Candidate | The bars after an impulse that are being tested as a range. Its first bar is s. |
| Range | A candidate that passed the forming test. Its first bar is s, which can lie before the candidate's first bar (3.10). Its key is the open time of s. It has n joined bars. |
| Joined bar | A bar whose body, true range, high and low belong to a candidate or range. |
| Core | [cBot, cTop]: the dense zone of the joined bodies (3.3). |
| Full | [fBot, fTop]: the lowest low and highest high of the joined bars. |
| Tap | One turn at an edge of the drawn zone: the close visits the top or bottom quarter of the zone, then comes back to its midline or leaves on the other side (3.7). |
| Taps (tap envelope) | [eB, eT]: the widest zone the Core has covered, moved out to levels that two visits have reached (3.7). |
| Returned move | A move of closes outside the active edges that came back inside, with or without a breakout. The second one on a side moves that edge (3.8). |
| Drawn zone | The active edges, moved out to levels that at least two moves outside have reached (3.9). It is the box on the chart and the zone at which taps are counted. No breakout, alert or overlap uses it. |
| Mature range | A range with at least N taps on each side (input, default 3). Maturity is a chart-side label and an optional alert filter; it changes no engine rule. |
| Active edges | [B, T]: Core, Taps or Full, chosen by the Boundaries input. They are used for breakouts, returned moves, overlap, relevance and alerts. |
| Acceptance zone | [zLo, zHi]: closes inside it may join a forming range (3.4). |
| Range record | rec: the largest absolute close-to-close move since s (4.1). |
| Ledger | The engine's list of a slot's ended ranges, with their relevance and links (section 5). |
| Reopened range | A range whose confirmed breakout came back soon and not from far. It continues as the same range (4.5). |
| State array | The engine's exported state: phase, candidate, current range, ledger and tap points (7.3). The chart side draws from it. |

### 1.2 Units

```
TR_t   = max(h_t, c_{t-1}) - min(l_t, c_{t-1})          (h_t - l_t on the first counted bar)
med(x) = the ceil(m/2)-th smallest of the m values x    (nearest-rank median)
L_t    = min(number of counted bars before t, 100)
V_t    = max( med(TR of those L_t bars), 4 * mintick )  defined once L_t >= 20
V_r,t  = max( V_t, 0.6 * med(TR of the bars joined before t) )
tau    = 0.25                                           (buffer, in units of V or V_r)
```

- V_t leaves out bar t, so a bar never changes the unit it is judged by. The engine keeps the TR of the last 100 counted bars in an array. It takes the nearest-rank median of that array before it adds bar t, so V does not depend on how `ta.*` functions treat na values. M1 checks it against a brute-force median over the TR history.
- V_r is evaluated on every candidate or range bar, from V_t and the TR sample committed after bar t-1. At a breakout it is frozen as vR.

**Why V:** a median of true ranges ignores the few impulse bars in its window, so a burst cannot raise its own threshold.

**Why an expanding window:** a fixed 100-bar window kept 1W slots in warm-up for two years and 1M slots for eight. From 20 bars on, even 8 impulse bars, the longest impulse window, cannot move the median off an ordinary bar.

**Why V_r:** measuring a range in its own bar size stops ordinary bars from breaking a range that formed in a fast market while the 100-bar median still lags.

**Why tick floors:** on illiquid symbols a 2-tick unit turned 6-tick moves into impulses and let Cores of identical doji closes form.

### 1.3 Phases, statuses and states

| Kind | Values | Scope |
|---|---|---|
| Phase | WARMUP, IDLE, IMPULSE, CANDIDATE, FORMING | one per slot engine |
| Range status | FORMING, PENDING, BROKEN, LEFT, DISSOLVED, STALE | one per range |
| Relevance | UNTESTED, TESTED, ACCEPTED, CONSUMED (EXPIRED ranges are deleted) | one per ended range |
| Event | flags such as IMPULSE, FORMING, BREAKOUT_DOWN, REENTRY (11.3) | per slot bar |

A slot has at most one range that is FORMING or PENDING. All its other ranges have ended and sit in the ledger. One of them can be taken back as the current range for a short time after its breakout (4.5).

While a range is PENDING, the phase already belongs to the next cycle (IMPULSE or CANDIDATE, 4.2).

## 2. Impulse detection

### 2.1 Scan

At slot bar t with unit U, the scan reads the closes window cw = (c_t, c_{t-1}, ..., c_{t-8}). It tests every window length N = 1 to 8 whose start c_{t-N} is a counted bar:

```
Delta_N = c_t - c_{t-N}
Path_N  = sum over j = t-N+1 .. t of abs(c_j - c_{j-1})
ER_N    = abs(Delta_N) / Path_N                    (0 if Path_N = 0)
K_N     = max(K, (2K/3) * sqrt(N))
Lead_N  = (Delta_N > 0 and c_t >= max(c_{t-N} .. c_{t-1}))
       or (Delta_N < 0 and c_t <= min(c_{t-N} .. c_{t-1}))
window N qualifies  if  abs(Delta_N) >= K_N * U  and  ER_N >= 0.6  and  Lead_N
```

An impulse fires if at least one window qualifies. N* is the qualifying N with the largest abs(Delta_N); on a tie the smaller N wins. Then d = sign(Delta_N*), O = c_{t-N*} and size = abs(Delta_N*) / U. The leading-extreme condition means both directions can never qualify on the same bar.

| N | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| K_N at K = 3 (in U) | 3.00 | 3.00 | 3.46 | 4.00 | 4.47 | 4.90 | 5.29 | 5.66 |

### 2.2 Where the scan is used

| Phase | Unit U | Purpose |
|---|---|---|
| IDLE | V_t | start a cycle |
| IMPULSE | V_t | detect an opposite impulse |
| CANDIDATE | V_r of the candidate | an opposite impulse cancels the candidate |
| FORMING | V_r of the range | breakout by impulse (4.1) |
| FORMING, on a strong-bar or two-bar breakout bar | V_t | does the breakout bar also complete an impulse (only for the IMPULSE event, 4.2) |

At the top of every bar, unconditionally, the engine builds cw from the history of its own close parameter. Entries before the first counted bar are na. The scan takes cw as an argument and keeps no state or history of its own. It may therefore be called conditionally and several times per bar, and every call sees the same closes.

Warm-up: the engine stays in WARMUP until 20 counted bars have closed. The status table shows the bars that remain.

### 2.3 Rationale

- **Why closes:** only the close is final when a bar is confirmed, so a wick cannot create or undo an impulse.
- **Why sqrt(N):** noise grows with the square root of time. Two strong bars in a row are the most common impulse shape, so N = 2 shares the one-bar threshold.
- **Why ER >= 0.6:** it rejects windows that are large only because they are long and noisy.
- **Why the leading extreme:** an old move that has already been given back cannot fire again.
- **Why the largest window:** it places O at the real start of the move.
- **Why the closes window:** Pine keeps a function parameter's history per call site, and only on bars where that call runs. A scan reading c[1] to c[8] from its own parameter would compare against its own earlier calls. On the reference this moved the Full-mode breakout from #32 to #37.

Reference check (12.6, V = 67 px): at #7, window N = 3 qualifies with 235 px = 3.51 V (threshold 3.46), ER 1.00 and origin #4 (264). Window N = 2 also qualifies (3.18 V) but is smaller.

## 3. Range formation and live update

### 3.1 Order of evaluation per slot bar

1. Compute TR, V and cw (every bar, no conditions).
2. A range that ended on the previous bar leaves the current-range fields; it is in the ledger since then. If the phase is WARMUP, switch to IDLE once V exists, then process the bar normally. Bars that are not counted change nothing.
3. Update the relevance of ended ranges (5.3). Then run the reopening check (4.5).
4. Follow a move outside the active edges (3.8), with the edges and the status before this bar's rules. Then, if a range is PENDING, run the pending check (4.3). FAILED switches the phase to FORMING for step 5.
5. Apply the rules of the current phase (3.2). The first matching rule wins. A FORMING bar that is an excursion, a no-join or a join then updates the tap envelope (3.7). After that, a returned move that ended in step 4 moves the edge, if the range is still FORMING (3.8).
6. If a range is FORMING, update its overlap links (6.2). If a range is FORMING or PENDING, update its drawn zone (3.9) and count its taps (3.7).
7. A range that ended on this bar enters the ledger. Apply expiry and retention (5.4). If a range is FORMING or PENDING, update rec (4.1).
8. Output the per-bar fields and, on the export bar, the state array (7.3).

The native engine runs these steps on every execution. Rollback discards everything except the closing execution (7.2).

### 3.2 Phase rules

**IDLE:** if an impulse fires with U = V, go to IMPULSE with d and O from the scan and X = c_t. Event IMPULSE.

**IMPULSE (direction d)**

| # | Condition | Action | Events |
|---|---|---|---|
| 1 | impulse with U = V fires in -d | d = -d; O from the scan; X = c_t | IMPULSE |
| 2 | d * (c_t - X) > 0 | X = c_t | none |
| 3 | d * (X - c_t) > 0.55 * abs(X - O) | IDLE | CANCEL |
| 4 | otherwise | CANDIDATE with s = t; bar t joins (n = 1) | CANDIDATE |

**CANDIDATE**

| # | Condition | Action | Events |
|---|---|---|---|
| 1 | d * (c_t - X) >= 0.75 * V_t | IMPULSE; X = c_t; candidate discarded | RESTART |
| 2 | impulse with U = V_r fires in -d | IMPULSE(-d); O from the scan; X = c_t; discarded | CANCEL, IMPULSE |
| 3 | d * (X - c_t) > 0.55 * abs(X - O) | IDLE; discarded | CANCEL |
| 4 | otherwise | if d * (c_t - X) > 0, X = c_t; bar t joins; then rules 5 and 6 | none |
| 5 | n >= M, ER_cand <= 0.5, Core not empty and at least 2 ticks tall, cross >= 2, after a quiet exit also full strength (4.4), and no range is PENDING or was confirmed on this bar | FORMING; the start can move back (3.10); key = open time of s | FORMING |
| 6 | n >= 4M | IDLE; discarded | CANCEL |

```
ER_cand = abs(c_t - c_s) / sum over j = s+1 .. t of abs(c_j - c_{j-1})        (0 if the sum is 0)
mid     = (max + min of the candidate's closes) / 2
cross   = #{ j in s+1 .. t : sgn(c_j - mid) != sgn(c_{j-1} - mid) },  sgn(x) = +1 if x >= 0 else -1
```

**FORMING** (edges as committed after t-1; V_r per 1.2)

| # | Condition | Action | Events |
|---|---|---|---|
| 1 | breakout (4.1) | range PENDING and frozen; slot enters IMPULSE (4.2) | BREAKOUT_UP or _DOWN, plus BO_IMPULSE or IMPULSE |
| 2 | c_t > max(zHi, T + tau * V_r) or c_t < min(zLo, B - tau * V_r) | excursion; the bar does not join. If at least M of the last 2M FORMING bars were excursions, the range ends LEFT, unless the exit is deferred. After LEFT the slot enters IMPULSE on the side of the exit (4.4) | EXCURSION; LEFT or DEFER |
| 3 | n >= 300, or t - s + 1 >= 600 | STALE; slot IDLE; the bar does not join | STALE |
| 4 | c_t outside [zLo, zHi] (not possible in Core mode) | the bar does not join and does not count as an excursion | NOJOIN |
| 5 | otherwise | compute the Core with bar t. If it is empty, or the density floor fails (3.3), the range is DISSOLVED with the edges of t-1 and the slot goes IDLE. Otherwise commit the Core, Full, n + 1, the TR sample and the shift code | DISSOLVED or none |

The excursion window holds the last 2M bars evaluated by rules 2, 4 and 5. It is cleared on FORMING and on FAILED.

Rationale:

- **55% cancel:** a pullback clearly deeper than half the impulse means the move was rejected. Up to 0.9.3 the limit was 50%. One labelled range was cancelled at 51% (12.7, D26).
- **Restart at 0.75 V:** a close that far beyond the old extreme shows the impulse is still running. Smaller probes belong to the pause but still move X. Up to M7 the threshold was tau = 0.25 V. On the labelled cases that restarted the candidate inside the pause, so ranges began 4 to 11 bars late (12.7, D18). The earlier start (3.10) takes back what a restart still cuts off.
- **M = 6:** the shortest length tested that forms both reference ranges on the expected bars. At M = 5 both form one bar earlier. At M = 4 the #38 bounce forms at #41 and sends a false breakout at #47 (12.6.13).
- **Rotation:** a pause rotates around its middle, while a counter-move travels end to end. Two crossings reject a six-bar bounce (S19); both reference ranges have 2.
- **ER_cand <= 0.5:** closes that still travel efficiently are a slow continuation.
- **4M timeout:** a pause unsettled after four minimum lengths is no longer the reaction to this impulse.
- **One range at a time:** a candidate that could form while the breakout before it is PENDING keeps its bars and forms after the confirmation. With M = 6 and 5 pending bars this cannot happen; it matters from M = 5 down.
- **M of the last 2M:** a range that price has left for half its recent bars is over. Counting only consecutive excursions let a range survive by joining one bar in six.
- **Age cap:** n counts only joined bars, so without the cap a range mostly traded outside could live for thousands of bars.
- **NOJOIN:** in Full mode the zone can lie inside the Full box, and a close inside the box must not count as leaving (S18). In Taps mode the same applies to a close inside the buffer just beyond a tap edge.

### 3.3 Core and Full

```
cov(p) = #{joined i : bLo_i <= p} - #{joined i : bHi_i < p}    bodies containing price p
P_n    = max over p of cov(p)                                  peak coverage
T_n    = max(2, min(ceil(0.25 * n), ceil(0.5 * P_n)))          coverage threshold
cBot   = lowest bLo_i with cov(bLo_i) >= T_n;  cTop = highest bHi_i with cov(bHi_i) >= T_n
fBot, fTop = lowest low and highest high of the joined bars
density floor: once n >= 2M, the range dissolves if P_n < ceil(n / 8)
learned edges: cBot = min(cBot, floor),  cTop = max(cTop, ceiling)                (3.8, 4.5; only if they exist)
```

- The Core is empty only when no two bodies overlap. Otherwise fBot <= cBot <= cTop <= fTop. A thinner patch inside the Core does not split it.
- The learned edges do not enter the test for an empty Core or the density floor.
- P_n is attained at a body low. Body lows and highs are kept in two sorted arrays, so each cov(p) needs two binary searches.

- **Why a peak-relative threshold:** coverage counts the bodies crossing a price. In a persistent range that count stays far below a fixed share of all bars, so the 25% rule shrank the Core to a sliver (S16). The 25% share still caps the threshold in short ranges. On r1 both rules agree on every bar, and the Core matches the marked zone (872 to 1002 px) within 2 px.
- **Why the density floor:** a relative threshold no longer empties the Core in a slow drift. The floor ends a range whose densest price holds fewer than one bar in eight (S9, D3).
- **Why Full:** it serves users who trade a range's extremes.

### 3.4 Acceptance zone

```
zLo = max( fBot - tau * V_r,  cBot - 1.25 * V_r )
zHi = min( fTop + tau * V_r,  cTop + 1.25 * V_r )
Taps mode:  zLo = min(zLo, eB),  zHi = max(zHi, eT)
```

Closes outside the zone never join. They count as excursions only if they are also more than tau * V_r beyond the active edge. **Why:** a close within 1.25 units of the Core still trades around value. Without the limit, slow grinds stretched Full to 10 to 20 units in simulation. A height cap dissolved valid ranges when the unit was small. **Why the zone contains the tap envelope in Taps mode:** a close inside the active edges belongs to the range, also after the Core has moved away from an old edge.

### 3.5 Live update and shift code

- After each joined bar, the Core and Full are recomputed from all joined bars. Their edges can move in both directions, but the Core always covers the learned edges (3.8). The tap envelope only grows (3.7).
- Excursion, no-join, stale and breakout bars never change the Core, Full, n or the TR sample. Excursion and no-join bars can change the tap envelope (3.7), the drawn zone (3.9) and the tap counts. A returned move can move an edge on any bar on which the range stays FORMING (3.8).
- The forming box runs from the open of s to the close of the last joined bar. The candidate box runs from the open of s to the close of the candidate's last bar. The live bar is never drawn into either.

The shift code is set on every bar that joins a FORMING range, including the forming bar itself (code 0 there). Candidate bars carry no shift code.

| Bit | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|---|
| Meaning | T rose | T fell | B rose | B fell | migrating up | migrating down | other boundary changed |

"Shifted" means one of bits 1 to 8 is set. There is no hysteresis. Bit 64 means: in Core mode Full changed, in Full mode the Core changed, in Taps mode the Core or Full changed. An edge that moves on a bar that does not join, or through a returned move, is not flagged; a returned move has its own event (MOVED). The migration test runs when n >= 2M and n - M >= nForm (n at the forming bar). It compares R, the Core of the last M joined bodies under the rule of 3.3, with E, the committed Core after joined bar n - M. If less than half of R's height lies inside E, it sets bit 16 when R's midpoint is above E's, and bit 32 otherwise. If R has zero height, the test asks whether R lies outside E.

### 3.6 Invariants (checked in debug mode)

| # | Invariant |
|---|---|
| I1 | The confirmed output for slot bar t depends only on slot bars up to t. |
| I2 | Once a range leaves FORMING, its edges and n never change again, and its status changes only from PENDING to BROKEN, or back to FORMING: by FAILED within 5 bars (4.3), or by a reopening within 24 bars of the breakout bar (4.5). Both resume the same range. Only ledger fields (relevance, cut, age) change after the end. |
| I3 | fBot <= cBot <= cTop <= fTop, and eB <= cBot and cTop <= eT. |
| I4 | At most one FORMING or PENDING range per slot. |
| I5 | A bar that does not join changes only the excursion window, rec, the tap envelope, the drawn zone and the tap counts, unless it ends a returned move that moves an edge (MOVED, 3.8). |
| I6 | Each key emits FORMING exactly once. A reopened range emits REOPEN instead. |
| I7 | The chart side changes drawings, markers and its own state only in confirmed executions, and draws only from exported state. |
| I8 | Each slot bar's events are applied at most once, and exactly once when the slot bar and the slot bar after it each contain a chart bar. A requested slot bar is applied on the first chart bar of the next slot bar, so a gap in the chart's data that covers a whole slot bar drops the events of the slot bar before it. This affects history only; the slot's own state is unaffected. |

**Runtime checks.** In debug mode the chart side checks these invariants in confirmed executions, per slot, on each slot bar it commits. "Unchanged" compares with the slot's previous committed bar.

| # | Check |
|---|---|
| I2 | While the range stays PENDING with the same key, cBot, cTop, fBot, fTop, eB, eT and n are unchanged. Every ended record of the native state keeps its end, status, edges (Core, Full, Taps) and n from bar to bar. |
| I3 | On every slot bar with a FORMING or PENDING range, and for every record of the native state. |
| I4 | The native state holds at most one FORMING or PENDING record, and only as its first record. |
| I5 | On an EXCURSION or NOJOIN bar on which the range stays FORMING with the same key, without FAILED and MOVED, the Core, Full and n are unchanged. V_r is not compared: it follows V on every bar (1.2). |
| I6 | No key emits FORMING twice. The slot keeps the last 50 formed keys. |
| I8 | Native: the committed slot bar is the chart bar itself. Requested, from the second commit on: its tOpen is greater than lastEvent (at most once). If its tOpen is later than the previous arrival bar, slot bars were skipped; that is allowed only across a gap in the chart's data, so the chart bar before the arrival must lie before the committed slot bar (exactly once). |

Two rule checks run with them: V is at least 4 ticks (native slot, §1.2), and a range forms only with a Core of at least 2 ticks (§3.2).

- **Native state:** for I2 to I4, debug mode exports the native state after every bar. Drawings are still rendered only on the export bar.
- **Not checked at runtime:** I1 is tested by T1 to T4. I7 follows from the structure of the chart side (§11.8).
- **Output:** each violation is a warning: `log.warning`, a counter per check in the debug table's first row, and the first 10 warnings as table rows.

### 3.7 Taps and the tap envelope

A tap is a visit of the close to the outer quarter of the range, followed by a turn. The engine follows visits in two places:

- **The tap envelope** E = [eB, eT] follows visits of its own outer quarters and moves outward to levels that two visits have reached. E is the third boundary variant ("Taps"), next to Core and Full.
- **The tap counts** follow visits of the outer quarters of the drawn zone (3.9), the box that the user sees. They are shown, exported and used for maturity (1.1). They change no edge.

**Visits.** For a zone [zB, zT]:

```
w   = 0.25 * (zT - zB)         tap band
mid = (zB + zT) / 2            midline
top band:    c_t >= zT - w     bottom band: c_t <= zB + w
```

Each side has an armed flag (armed at the start), the number of visits, and the level of its running visit. A close is evaluated once per side:

| # | Condition | Action |
|---|---|---|
| 1 | the close is in the side's band and the side is armed | a visit starts: number + 1; the side is disarmed; level = c_t |
| 2 | the close is in the band and the side is disarmed | the running visit continues: level = the more extreme of level and c_t |
| 3 | the close is at or beyond the midline, away from the side (top: c_t <= mid; bottom: c_t >= mid), and the side is disarmed | the visit is complete and the side is armed again |

**Tap envelope.** Every FORMING bar that is an excursion, a no-join or a join (rules 2, 4 and 5 of 3.2, except a bar on which the range ends) is evaluated with E as committed after t-1:

- **Events:** a visit that starts emits TAP_TOP or TAP_BOTTOM.
- **Pairing:** each side has at most one pending level. If a completed visit's level lies beyond the edge and a pending level of that side lies within tau * V_r of it, the edge moves out to the outer of the two levels and the pending level is cleared. Otherwise the level becomes the pending level.
- **Start:** at FORMING, E is the forming Core. The candidate's closes are then replayed in bar order. TAP flags on the forming bar refer to the forming bar itself. If the start then moves back (3.10), E takes in the new Core; the closes taken back are not replayed for E.
- **Joined bars:** after the visit rules, eB = min(eB, cBot) and eT = max(eT, cTop) with the new Core. A pending level that no longer lies beyond the edge is dropped. E never shrinks.
- **Failed breakout, reopening:** before the bar is evaluated, the breakout side gets a visit as in rules 1 and 2. Its level is the most extreme close since the breakout bar.
- **Frozen:** breakout bars and PENDING bars are not evaluated.
- **Taps mode:** E is the active boundary. In Core and Full mode, E is computed in the same way and exported, but it changes no rule.

**Tap counts.** The visits are followed at the drawn zone after the bar:

- **Closes:** every close of the range counts: those from its first bar to the forming bar, including the ones the earlier start skips (3.10), and every bar on which the range is FORMING or PENDING, whether it joins or not.
- **Counted turns:** a visit counts as a tap once it is complete (rule 3), or once price has left the range on the other side. "Left" means an unconfirmed or confirmed breakout, or the exit side of LEFT. A running visit does not count, and neither does one that led out of the range on its own side.
- **Recount:** when the drawn zone changes, all closes of the range are counted again with the new zone. A count can therefore fall.
- **Tap point:** the bar with the most extreme close of the visit, the first one on a tie. The engine keeps its side, open time, close, and high (top) or low (bottom), for the numbers on the chart (10.9).
- **End:** the counts and the points freeze when the range ends. A reopening continues them, and the furthest close of the excursion counts as one close of the range (4.5).

Rationale:

- **Quarter bands and the midline:** a tap is a touch and a turn. Counting every close near an edge counted one slow visit several times; requiring a close back in the other half between two taps counts rotations, as the forming test does.
- **Counted at the box, and only after the turn (D27):** the owner reads taps off the box on the chart. Up to 0.9.3 the counts used E, which is not drawn in Core mode, and a tap counted on its first close. Numbers then stood at bars that did not look like a turn, and a breakout counted as a tap of its own side.
- **Completed visits move the envelope's edge:** a level counts only after price has turned away from it. A close that merely passes a pending level does not move the edge.
- **Two visits, within tau * V_r:** one close beyond the edge is a spike. A second turn at the same level shows that the market accepts the wider range; the range's edge is then where price turned twice (S22).
- **E never shrinks:** an edge that was tested stays part of the range's history. In Taps mode a pullback to an old edge is therefore not a breakout, while Core mode signals it early.
- **Counts change no rule:** a hard minimum tap count would suppress most breakouts. In 24 markets only 24% of them come from a mature range (12.7). Maturity is a label and an optional alert filter (D13).

### 3.8 Returned moves

Price often leaves a range and comes back. One such move is noise; the second one on the same side shows that the market accepts the wider range. The edge then moves.

```
U    = V_r while FORMING, vR while PENDING
out  = +1 if c_t > T + tau * U;  -1 if c_t < B - tau * U;  0 otherwise        (edges after t-1)
```

- **Running move:** a close with out != 0 starts a move on that side or continues it. The move keeps its furthest close and the wick of that bar (high above, low below). A close on the other side starts a new move there, and the old one is dropped.
- **End:** a close inside [B, T] ends the move; it is now a returned move. A close between an edge and its buffer neither continues nor ends it.
- **Breakouts count too:** the move is followed while the range is PENDING. A failed breakout is a returned move.
- **Level:** from the second returned move on one side, the level is the second-furthest of the furthest closes of all returned moves on that side. At least two moves have reached it.
- **Effect:** if the range is still FORMING after the bar's rules (3.2), the level becomes a learned edge: a floor (below) or a ceiling (above) of the Core that stays for the rest of the range (3.3). The Full takes in the wick of the bar with that close, and the tap envelope takes in the new Core (3.7). Event MOVED, only if an edge has changed.
- **All boundary modes:** the moves are judged at the active edges, and the Core, Full and tap envelope change in every mode.
- **A new range** starts without returned moves. A reopened range keeps its own (4.5). An excursion that led to the reopening is not added.

Rationale:

- **Why the second move, and its level:** the owner's rule (D28). With one move, a spike would set the edge.
- **Why the second-furthest:** two moves have reached this level. The furthest one was reached once.
- **Why it applies to breakouts:** without the rule, a range whose edge lies too far inside sends the same failed breakout again and again.
- **Cost:** in 24 markets the edge moves in 34% of the ranges (12.7). A slow, wide grind can drag the edge along (S4, 14.1).

### 3.9 Drawn zone

The box on the chart shows the range as a trader would draw it: with the levels that price has tried more than once. The drawn zone is [min(B, zoneB), max(T, zoneT)], with the active edges after the bar and two levels that may be missing.

- **Outside the zone:** a close more than tau * V_r beyond the drawn zone. Such closes form a move on that side; its closes are counted and its furthest close is kept.
- **Return:** a close inside the drawn zone ends the move. It is a returned move if it had at most 3 closes outside (FVR_ZONE_BARS), or if it had a breakout. A longer move without a breakout is dropped.
- **With a breakout:** a move is marked if the range is PENDING on one of its bars, or if a breakout or FAILED falls on one.
- **Level:** the first returned move on a side changes nothing. From the second one on, the zone's level on that side is the second-furthest of the furthest closes of all returned moves there, as in 3.8.
- **Start:** a new range starts without returned moves. It replays its closes from its first bar to the forming bar, with the edges and V_r of the forming bar. Moves in that stretch count.
- **Timing:** evaluated at the end of every bar on which the range is FORMING or PENDING, with the edges after the bar. The levels freeze with the range. A reopening continues them and the returned moves.
- **Use:** the box, the edge lines and the label (10.1), the tap counts (3.7), and the question whether price is in a former range again (10.7). Breakouts, alerts, relevance and overlap use the active edges. The messages name the active edges.

**Difference from 3.8:** the returned moves of 3.8 are judged at the active edges and move the Core. They exclude the candidate's closes, but include long moves. The drawn zone is judged at its own edges and includes the closes before the forming bar. The two can therefore differ (S34).

**Why a zone of its own (D27):** the owner's hand-drawn boxes include short spikes of closes. As breakout edges, those levels would delay breakouts; as a drawing they explain the taps. **Why at most 3 closes:** a longer stay outside is a trade at other prices, not a test of the edge. **Why the second move (D34):** in 1.0 and 1.1 a single short move outside moved the box, and a single failed breakout can be such a move. The owner reads one move as noise. The box now follows the principle of 3.8: a level counts once two moves have reached it.

### 3.10 Earlier start

The pause after an impulse often begins before the candidate that forms. A new extreme inside the pause restarts the candidate (3.2), and the bars before it are lost. When a range forms, its first bar therefore moves back.

- **First candidate:** f is the first bar of the first candidate that a RESTART has discarded, also if it had only one bar. The search for f starts anew with each of these events: IMPULSE, a breakout, CANCEL, FORMING, FAILED, REOPEN, LEFT, DISSOLVED and STALE. Without f, the first bar stays.
- **Way back:** from the bar before the candidate that forms, bar by bar back to f, at most to the 150th bar before the forming bar (FVR_BACK_BARS).
- **Join:** a bar joins if its close lies in the acceptance zone of 3.4, without the extension of Taps mode, with V_r of the forming bar. The Core and Full take in every bar that joins, so the zone is that of the range as it has grown so far.
- **Skip:** up to 3 bars in a row outside the zone are passed over (FVR_BACK_GAP). They do not join. The fourth one ends the way back.
- **Result:** the earliest bar that joined is the new first bar s, and the key is its open time. The Core, Full, n and the TR sample contain the joined bars. nForm is the new n (3.5).
- **Unchanged:** the forming test (rule 5 of 3.2) sees the candidate's own bars only, so the range forms on the same bar as without this rule. The impulse and rec (4.1) stay.
- **Taps and drawn zone:** see 3.7 and 3.9.
- **All boundary modes** use the same first bar.

Rationale:

- **Why:** most hand-drawn ranges that 1.0 misses are found by it, but with a first bar 3 to 11 bars late (12.7, D33). A labelled range counts as detected only if the first bar matches within 2 bars.
- **Why only back to the first candidate:** before it, the impulse was still running. A trial that went back to the impulse by the zone alone took in bars of the impulse; it found 8 instead of 14 of the first 18 labelled ranges.
- **Why the skip:** the new extreme that restarted the candidate lies outside the zone by its nature.
- **No new look at the past:** the bars taken back are those of the same impulse, and the range still forms on the forming bar. Nothing is drawn or announced earlier than in 1.0.
- **Cost:** a longer range has a wider Core, and an exit can then count as quiet (S16, S27, 14.1).

## 4. Breakout detection

### 4.1 Condition

```
sigma    = +1 if c_t >= T + tau * V_r;  -1 if c_t <= B - tau * V_r;  0 otherwise
eligible = sigma * (o_t - c_{t-1}) <= 0.5 * V_r  or  sigma * (c_t - o_t) >= 1.0 * V_r     (gap guard)
strong   = eligible and sigma * (c_t - c_{t-1}) >= 1.5 * V_r and sigma * (c_t - (h_t + l_t) / 2) >= 0
           and sigma * (c_t - c_{t-1}) > rec
impulse  = eligible and the scan with U = V_r fires in sigma
two-bar  = eligible, and bar t-1 is eligible by the same test, and both moves point outward
           (sigma * (c_t - c_{t-1}) > 0 and sigma * (c_{t-1} - c_{t-2}) > 0)
           and sigma * (c_t - c_{t-2}) >= 2.0 * V_r and sigma * (c_t - active edge) >= 1.5 * V_r
breakout = sigma != 0 and (strong or impulse or two-bar)
rec      = max over j = s .. t-1 of abs(c_j - c_{j-1})
```

rec includes every bar since the candidate's first bar: candidate, joined, excursion, no-join, failed-breakout and pending bars. In the formula, s is that bar. Bars taken back by the earlier start (3.10) don't count for rec. The strong test runs first, then the impulse test, then the two-bar test. BO_IMPULSE is set only when the impulse test decided.

- **Buffer:** a quarter unit beyond the edge separates a breakout from noise at the edge.
- **Strong-bar clause:** one decisive bar is the most common breakout shape.
- **Range record:** the largest bar a range has absorbed is part of its rotation. In the choppy suite N1, the record cuts breakout alerts from 1.67 to 0.57 per 100 bars. It keeps the reference breakout up to V = 105 px, where a factor of 2.0 would keep it only to 79 px (12.5, D1).
- **Gap guard:** a session gap is repricing, not a strong move (S17).
- **Impulse clause:** "strong move" means the same as in impulse detection.
- **Two-bar clause (D20):** some breakouts are spread over two bars, and neither is strong on its own. Up to M8 such a range ended quietly or broke out late.
  - The required distance of 1.5 V_r replaces the range record: the close has to be well clear of the edge, not only beyond the buffer.
  - The gap guard covers both bars. Otherwise a session gap on the first bar would count as half of the move (S28).
- **Breakout half:** a bar that closes back in the other half has met resistance.

### 4.2 Effects

- The range freezes at the values committed after t-1. The breakout bar does not join, and vR = V_r of bar t.
- The status becomes PENDING, with boDir = sigma, the breakout kind (strong bar, impulse or two bars) and k = 0. The breakout is a continuation if sigma = rDir, else a reversal.
- The next cycle starts at once: the slot enters IMPULSE(sigma) with X = c_t and O = the far active edge.
- **Events:** BO_IMPULSE if the impulse test decided. After a strong-bar or two-bar breakout the scan with U = V runs on the same bar and emits IMPULSE if it fires in sigma. Neither changes the phase.
- The breakout draws a marker and can send an alert (8.2).

**Why O is the far edge:** the 55% cancel then refers to the whole move out of value. **Why the cycle starts at once (D26):** up to 0.9.3, a strong-bar or two-bar breakout led to a phase EXIT, in which an impulse had to fire within 8 bars. Clear ranges right after a breakout were missed that way. A breakout is itself the abnormal move that a new range must follow (S15).

### 4.3 Pending, failed and confirmed

On each later bar while PENDING, k = k + 1.

- **FAILED:** the close is back inside (sigma = -1 and c_t >= B, or sigma = +1 and c_t <= T, using the frozen edges). The same range returns to FORMING with its frozen values, the next-cycle state is discarded, the excursion window is cleared, and bar t is evaluated with the FORMING rules.
  - boDir and the breakout kind keep the failed breakout until the next breakout replaces them, so the FAILED alert can name its direction.
  - A failed breakout counts as a visit for the tap envelope (3.7) and as a returned move (3.8).
- **CONFIRMED:** otherwise, at k = 5. The range becomes BROKEN and enters the ledger.

No new range forms while a breakout is pending, nor on the bar that confirms it (3.2).

**Why 5 bars (D26):** up to 0.9.3 a breakout was confirmed after 3 bars. Price often came back on the fourth or fifth, and the range was already over. The longer wait also means that more breakouts are called failed: 34% instead of 23% (12.7). Within the first 3 bars the share is almost the same (24%).

### 4.4 Quiet endings

| Status | Trigger | Edges | Alert | Marker |
|---|---|---|---|---|
| LEFT | at least M of the last 2M FORMING bars were excursions, and not deferred | after the last joined bar | no | circle |
| DISSOLVED | the Core would be empty, or the density floor fails | after t-1 | no | circle |
| STALE | n = 300 or the range is 600 slot bars old | after the last joined bar | no | circle |

**Deferral:** LEFT waits while the exit looks like an impulse in the making:

```
L = t - (last joined bar),  D = side * (c_t - c_last),  ER = abs(c_t - c_last) / path of the last L closes
defer if L < 8 and D >= L * K_8 * V_r / 8 and ER >= 0.6          (K_8 = 5.66 at K = 3)
```

A deferred bar logs DEFER, and the breakout clauses can still signal (S14). Slower exits never become impulses and end quietly (S5). Quiet endings send no alert, because they carry no trade signal (D5).

**After a quiet exit:** if a range ends LEFT, the slot enters IMPULSE(side) with X = c_t and O = the far active edge, as after a breakout, but without an IMPULSE event. This holds on both sides. The next pause can become a candidate, but a range forms from it only if an impulse of full strength stands behind it:

```
S(X) = max over N = 1 .. 24 of  abs(Delta_N) / (K_N * V_t)        Delta_N, K_N, ER_N as in 2.1, on the bar that set X;
                                                                  V_t of the forming bar
       over the windows in direction d with ER_N >= 0.6 and X as the most extreme close;  0 if there is none
exit against rDir:       S = S(X)
exit on the side of rDir: S = max( S(X), S of the range that ended )
rule 5 of 3.2 needs S >= 1.0
```

- **Meaning:** S = 1 is a move that is just large enough for an impulse of its length. The scan of 2.1 looks back 8 bars, this measure 24 (FVR_LEG_WINDOW), so it also sees a slow but steady move.
- **S of a range** is the S with which it formed, whatever started its cycle. After an impulse or a breakout no minimum applies. The value is kept until the next range forms; a reopening brings back that of its range (4.5).
- **Too weak:** the candidate goes on and is tested again on every bar, until it forms, restarts or ends by the rules of 3.2 (S21, S38). A new impulse or breakout ends the condition.
- After DISSOLVED or STALE the slot goes IDLE.

**Why both sides (D35):** a slow exit can be the impulse of the next range, also against the old one. Up to 1.1 the slot went IDLE after an exit against rDir, and on a real chart the next range then began much too late (S37). **Why full strength:** up to 1.1 a quiet exit on the side of rDir counted as an impulse without any test. On another real chart a mere drift upwards became a range (S38). **Why the old impulse counts on its own side:** an exit on that side can be the same impulse going on (S20). An exit against it gives that move back.

### 4.5 Reopening

A confirmed breakout can still come back. If it does so soon and not from far, the old range continues instead of a new one beside it.

When a range becomes BROKEN, the engine keeps its data. On each later bar, after the relevance step (5.3), the range reopens if all of these hold:

- The bar is at most 24 bars after the breakout bar (FVR_REOPEN_BARS).
- The last two closes lie inside its active edges.
- No close since the breakout bar lay more than 2.0 V_r beyond the edge (FVR_REOPEN_FAR; the range's frozen V_r).
- Its record is still in the ledger and not CONSUMED.

If the time, the distance or the ledger condition fails, the range is dropped for good. The engine keeps one such range at a time: while one is kept, a later range that becomes BROKEN cannot reopen.

**Effects:**

- Event REOPEN. The status is FORMING again, with the key, n, rec, bodies, links, returned moves (3.8, 3.9) and strength (4.4) from the breakout, and the phase is FORMING. The bar is then evaluated with the FORMING rules.
- **Edge:** the furthest close of the excursion becomes a learned edge on the breakout side (3.8). The Full takes in the lowest low or the highest high since the breakout bar on that side.
- **Excursion:** its bars do not join. It counts as a visit for the tap envelope, and its furthest close counts as one close of the range for the taps (3.7).
- **Ledger:** the range's record and all records after it leave the ledger. A range that has formed since, also the current one, and a candidate are discarded: they were part of the same trading.
- **Alerts:** none. The range is not announced as new again (8.2).

Rationale:

- **Why:** on BTCUSD, price broke out of a range, was confirmed and came back an hour later. The chart then showed two ranges for what the owner sees as one (D29).
- **Why two closes:** one close inside is a first return (REENTRY, 5.3). The second one is trading inside.
- **Why the limits:** a breakout that went far, or that came back late, has done its work. The range is then a former range (S30, S31).

## 5. Historical ranges

### 5.1 One pass over history

Each engine runs once over its slot's history, from the first counted bar to now. Historical ranges are exactly those a live user would have seen, and there is no backward search.

| Slot | History processed |
|---|---|
| Native | all loaded chart bars |
| Requested | the last 5,000 slot bars (`calc_bars_count = 5000`), independent of the chart |

The ledger is in the engine, so requested slots show ranges that formed before the chart's first bar. With Calculation start set, charts with different loaded history show the same ranges, provided each slot's own history reaches back to that start. **Why one pass:** a range found by looking back would differ from the live one, which is repainting.

### 5.2 Ledger record

A range enters its slot's ledger on CONFIRMED or on its quiet ending, and leaves it again if it reopens (4.5). Until then it lives in the engine's scalars and is exported as the first record. A record holds:

- key, end time and cut time
- status, relevance, rDir, boDir and breakout kind
- the edges, vR, n and the last shift code
- the indices of its final bar and of its last acceptance event
- insideRun and the sides seen since the end
- up to two links with ov
- the open time of its re-entry bar

The layout is in 7.3. The record is built at the end of the range's end bar. Its relevance is UNTESTED, its cut time and re-entry time are na, its links are the ones it made while FORMING (6.2), and its seen sides start with the side on which it ended: the breakout side for BROKEN, the exit side for LEFT, and no side for DISSOLVED and STALE.

### 5.3 Relevance

Relevance is evaluated from the bar after the end is final: after CONFIRMED for breakouts, and after the ending bar for quiet endings. Inside means B <= c <= T with the frozen active edges.

| From | To | Condition |
|---|---|---|
| (ended) | UNTESTED | the end is final |
| UNTESTED | TESTED | first close inside; REENTRY |
| UNTESTED, TESTED or ACCEPTED | ACCEPTED | second consecutive close inside, or a forming range links to it |
| any | CONSUMED | since the end, both a close >= T + tau * vR and a close <= B - tau * vR. The breakout or exit side counts as seen. The box is cut |
| any | EXPIRED, deleted | age > horizon (default 500 slot bars) |

Age counts slot bars since the last acceptance event. Acceptance events are:

- the end bar (the breakout bar for breakouts)
- every close that is the second or later consecutive close inside
- a new link

Details:

- **Order:** the relevance step runs on every counted bar, before the pending check (11.5). A range that ends on bar t is evaluated from bar t + 1 on.
- **Per range:** first the inside test (insideRun, TESTED, ACCEPTED, acceptance events), then the seen sides and CONSUMED.
- **Expiry** runs with retention at the end of the bar (3.1, step 7), so a link made on the same bar (step 6) renews a range before its age is tested.
- **Events:** REENTRY, ACCEPTED, CONSUMED and EXPIRED are emitted only on the transition. If several ranges have the same event on one bar, the flag is set once.
- **CONSUMED is final:** a consumed range has no further relevance changes and no acceptance events. Its cut time is the close time of the consuming bar, and it expires when its age exceeds the horizon.

**Why:** a range stays relevant until price trades through it, and trading inside it renews it. A consumed range has been traded through on both sides, so trading inside it later says nothing about its value.

### 5.4 Retention

Each slot keeps at most N_keep ended ranges (input, default 10, maximum 30). Expired records go first. Beyond N_keep, records are removed in this order: CONSUMED, then TESTED and ACCEPTED, then UNTESTED, each oldest end first. Retention runs at the end of every bar, after a range that ended on that bar has entered the ledger. Removing a record sends no event. **Why:** an untested range is the one traders expect price to revisit.

## 6. Overlap and re-entry

### 6.1 Re-entry

The first close inside an UNTESTED range emits REENTRY, records the bar's open time in the range and shows a flag marker. With "Alert: price in former range" on, it also sends an alert (8.2). **Why:** an untested range is where price is likely to stop and trade sideways again, so the first return to it is worth a notice even before a new range forms.

### 6.2 Overlap links

On every bar on which a range N is FORMING after the phase rules, the engine compares N with every ended range O of the same slot that is not CONSUMED and not yet linked:

```
I  = [ max(B_N, B_O), min(T_N, T_O) ]
ov = height(I) / max( min(height_N, height_O), mintick )      (0 if I is empty);   link if ov >= 0.3
```

N gets at most 2 links, largest ov first. ov is recomputed every bar, and a link stays even if ov drops. A new link emits LINK, makes O ACCEPTED and resets its age. Details:

- **Edges:** N's active edges after the bar against O's frozen active edges.
- **Not yet linked** means not linked to N. An old range can be linked by several later ranges.
- **Order:** on each FORMING bar the existing links get their current ov first. Then new links are added while N has fewer than 2, each time the unlinked O with the largest ov (ties: the oldest end first). The link with the larger current ov comes first.
- **Events:** LINK once per bar. ACCEPTED only if O was not ACCEPTED yet (5.3).
- **Ended N:** its links and their last ov stay in its ledger record. If O leaves the ledger, the link keeps its key and ov, but nothing is drawn for it.

**Why:**

- The smaller height is the reference, so a narrow range inside a wide old one counts as a full overlap.
- At 0.3 the new value sits in the old one, but ranges that merely touch are not linked.
- Links stay within one slot, because cross-timeframe ranges are nested by nature.

### 6.3 Display

- One band per link, over the current I, runs from N's start to N's right edge, in N's colour. It follows N while N is FORMING, is hidden while I is empty, and freezes when N ends. A frozen band ends at N's last joined bar and is drawn while O is still in the ledger.
- In the detailed view (10.7) the band has fill 55 and a dotted 2 px border, and its text is `overlaps {TF} range from {yyyy-MM-dd HH:mm} ({ov}%)`. In the compact view it has fill 78, no border and no text; the tooltip of N's label names the overlap (10.6).
- O's border is 2 px wide while N forms. In the compact view O is then drawn as a range that price is in again (10.7).
- In the detailed view N's label gains `in old value`. N's range forming alert names the link with the larger ov, for requested slots too (per-bar fields 21 and 22).
- Ranges are never merged, so each keeps its own edges and history. A new range in old value usually sits close to the old one, with edges a little shifted, because the market's fair value has moved since then. The link shows that this zone has held price before.

## 7. Multi-timeframe architecture

### 7.1 Slots

Each slot has on/off, a timeframe ("Chart" means the chart's) and a colour. Slots are resolved once per run, in order, and the first match wins:

1. The chart is not standard (`chart.is_standard` is false): all slots are disabled.
2. The slot is off: it is ignored.
3. The slot is lower than the chart: "lower than chart".
4. The slot repeats an earlier enabled slot: "duplicate".
5. Both are intraday and the slot's seconds are not a multiple of the chart's: "not aligned".
6. The slot is a multiple D, W or M timeframe that differs from the chart: "not aligned".
7. The slot is 1M on a weekly chart, or any higher slot on a chart of 2D or more: "not aligned".
8. Otherwise the slot is enabled: native if it equals the chart, requested if it is higher.

1D, 1W and 1M slots on intraday charts, and 1W and 1M slots on daily charts, are subject to probe P4. A disabled slot shows its notice in the status table and never stops the script. **Why:** a slot whose bars do not end on chart-bar boundaries would report events mid-bar.

### 7.2 Engines

- Every slot runs the same engine on its own bars, so a 1H range on a 15m chart equals the same range on a 1H chart.
- **Native:** called at global scope on every execution. Rollback makes the closing tick's state equal the historical one. It exports its state after processing, in confirmed executions where `barstate.islast` or `barstate.islastconfirmedhistory` is true.
- **Requested:** `request.security(syminfo.tickerid, tf, fvrSnapshot(...), lookahead = barmerge.lookahead_on, calc_bars_count = 5000)`, with three fixed call sites in if/else.
  - Per-bar fields are returned with `[1]`, which is the documented non-repainting pattern.
  - The state array is packed at the top of the engine, before the current slot bar, so it describes the same completed bar. It is returned only when `barstate.islast` is true in the requested context, and is na otherwise.
- These barstate flags decide only when the state is exported, never engine logic.

**Why the engine owns the ledger:** a chart-side ledger built from events missed every range that formed before the chart's first bar. **Why export on the last bar only:** a requested collection is stored again on every bar that returns it, which is the main cause of memory errors. Returning it on the last bar is the documented remedy.

### 7.3 Per-bar fields and state array

The engine returns 30 values, plus a debug vector (field 31: counted, cnt, TR, V, the scan with U = V, V_r, zLo, zHi, ER_cand, cross, retracement, candidate n, start, Core and rec). The debug output reads it; request sites drop it. Requested slots receive fields 1 to 29 shifted by one slot bar.

| # | Field | # | Field | # | Field |
|---|---|---|---|---|---|
| 1 | tOpen (int) | 9 | shift (int) | 17 | fBot |
| 2 | tClose (int) | 10 | key (int) | 18 | fTop |
| 3 | c | 11 | status (int) | 19 | vR |
| 4 | phase (int) | 12 | rDir (int) | 20 | n (int) |
| 5 | d (int) | 13 | boDir (int) | 21 | linkKey (int, larger ov) |
| 6 | X | 14 | boKind (int) | 22 | linkOv |
| 7 | O | 15 | cBot | 23 | warm (remaining warm-up bars) |
| 8 | ev (int) | 16 | cTop | 24 | eBot (tap envelope) |

| # | Field | # | Field | # | Field |
|---|---|---|---|---|---|
| 25 | eTop (tap envelope) | 26 | taps top (int) | 27 | taps bottom (int) |
| 28 | zone bottom level (3.9) | 29 | zone top level (3.9) | 30 | state (array<float>, export bar only) |

Edges, tap counts, vR and n are the values after the bar, frozen after a breakout. The zone levels are na if the zone has no level of its own on that side, or if no range is FORMING or PENDING. The state array holds:

| Part | Content |
|---|---|
| Header (12 floats) | version (tOpen of the last processed bar), phase, d, X, O, candidate start, end, low, high, n, warm, record count |
| Records (28 floats each) | key, end, cut, status, relevance, rDir, boDir, boKind, cBot, cTop, fBot, fTop, vR, n, shift, final index, last acceptance index, insideRun, seen (1 up + 2 down), link1 key, ov, link2 key, ov, eBot, eTop, taps top, taps bottom, re-entry time. Link 1 has the larger ov. The current range comes first while FORMING or PENDING, then the ledger, oldest end first |
| Reserved | one float, always 0 |
| Tap points | their number, then 5 floats each: key of the range, side (1 top, -1 bottom), open time, close, and high or low of the bar. The current range's points come first, then those of the ledger, each in the order in which the visits started. The last point of a side can be a visit that does not count (3.7) |

Timestamps in milliseconds are exact in 64-bit floats.

### 7.4 Arrival and timing

Requested per-bar fields change on the first chart bar of a new slot bar, when their tOpen differs from the slot's lastEvent. On that bar:

- Alerts go out on the first execution, read-only.
- Markers and lastEvent are set in the confirmed execution.
- Drawings are rendered in confirmed executions whenever a state array with a new version is present. A requested slot's state arrives only on the chart bars of its last slot bar. If that is the live chart bar alone, for example in the first chart bar of a new hour with a 1H slot, the slot is also rendered in that bar's unconfirmed executions. Rollback undoes these drawings, so they are redrawn on every tick until the bar closes. **Why:** otherwise a higher-timeframe slot would show nothing for up to one chart bar after loading.

| Mode | Native | Requested |
|---|---|---|
| History | events on their own bar; one render on the last confirmed bar | events of slot bar k appear on the first chart bar of k+1; one render from the last completed slot bar |
| Bar Replay | like realtime if replay delivers intrabar updates, else like history (P1, T1) | same |
| Realtime | events, markers and render at the bar close | fields arrive on the first tick after the slot bar closes, and the alert goes out then; markers and render at that chart bar's close |

If a slot bar contains no chart bar, the fields that would have arrived on it are skipped. Their markers and alerts are lost, but the next render shows the state. **Why tOpen:** it is exact in every mode, while chart-bar counts break on gaps.

### 7.5 Early warning

**Parked** (D15): not part of M6. The rest of this section describes it for a later version.

The early warning is opt-in and off by default, because it fires before the higher-timeframe bar is final. At each confirmed chart bar, for each requested slot with a FORMING range: if the chart close is at least tau * vR beyond the slot's active edge, it sends one warning per slot bar and side. It is informational only.

### 7.6 Budget

- 3 request calls.
- 90 of 127 tuple elements.
- 5,000 slot bars per requested slot.
- The state array holds at most 12 + 31 * 28 + 2 = 882 floats per slot plus 5 per tap point, and is returned on one slot bar.

## 8. Alerts

### 8.1 Mechanism

Only `alert()` is used, because only it can carry the timeframe, edges and close. One TradingView alert with "Any alert() function call" covers all enabled types. Messages are built in full, without placeholders. All messages of one frequency class on a bar are joined into one call, so a bar sends at most two alerts.

### 8.2 What alerts

| Event | Input | Alert | Marker |
|---|---|---|---|
| FORMING | Alert: range forming | yes | diamond |
| BREAKOUT_UP, BREAKOUT_DOWN | Alert: breakout | yes | triangle |
| FAILED | Alert: failed breakout | yes, off by default; needs "Alert: breakout" | x-cross |
| Range becomes mature (chart side, 1.1) | Alert: range mature | yes, off by default, once per range | none |
| TAP_TOP, TAP_BOTTOM | Show taps | no | small dot above or below, detailed view only |
| Early warning (parked, 7.5) | Alert: early warning | requested slots | square |
| LEFT, DISSOLVED, STALE | none | no | circle |
| REENTRY | Alert: price in former range | yes, off by default | flag |
| REOPEN, MOVED | none | no | none; the box shows them |
| all other events | none | no | Data Window and log in debug mode |

**Minimum range bars for alerts (D22).** A range sends alerts only once it has at least N_alert joined bars (n, default 12). This is a chart-side filter: the engine, the boxes and the markers do not change.
- **Range forming:** sent on the first bar on which the range is FORMING with n >= N_alert. That is the FORMING bar itself if the range forms with enough bars, otherwise a later one. A reopened range (4.5) is not announced again.
- **Breakout:** sent if n >= N_alert on the breakout bar. A breakout bar never joins, so this is the length of the range before it.
- **Failed breakout:** sent only if "Alert: breakout" and "Alert: failed breakout" are both on, and if the breakout's range had n >= N_alert. The failed bar can join the range, so the comparison uses the bar before it.
- **Range mature:** sent on the first bar on which the range is mature and n >= N_alert. It is sent once per range, also if a recount lowers the number of taps and it rises again (3.7).
- **Price in former range:** sent for former ranges with n >= N_alert.

With "Breakout alerts: mature ranges only", the BREAKOUT and FAILED alerts of a range that was not mature at its breakout are not sent. The markers stay.

**Why failed breakouts are silent by default (D30):** a third of all breakouts fail under the rules of 1.0. An alert for each of them adds about a sixth to the number of messages (12.7), and the chart shows it anyway.

### 8.3 Timing and frequency

Native events are sent in the confirmed execution, with `alert.freq_once_per_bar_close`.

Requested events are sent with `alert.freq_once_per_bar`, on the first execution of the arrival bar in which the new slot fields are visible.
- Arrival is detected by comparing the slot's bar time with its value on the previous chart bar, never through `barstate.isnew`.
- In Bar Replay, the new fields can appear only on a later execution of the arrival bar (P3), so detection runs on every execution of that bar.

### 8.4 Message format

```
{ticker} {tf}: {body}
NEW RANGE after {an UP|a DOWN} impulse | {n} bars[ | pullback {pull}%] | {Core|Taps|Full} {B} - {T}[ | taps {top}/{bottom}][ | overlaps a former range ({ov}%)]
RANGE MATURE | {n} bars[ | pullback {pull}%] | {Core|Taps|Full} {B} - {T} | taps {top}/{bottom}
BREAKOUT {UP|DOWN}, {with|against} the impulse | range of {n} bars[ | pullback {pull}%] | {Core|Taps|Full} {B} - {T} | close {c}[ | taps {top}/{bottom}] | {strong bar|two bars|impulse}
BREAKOUT {UP|DOWN} FAILED, price is back inside | {Core|Taps|Full} {B} - {T} | close {c}
PRICE IN FORMER RANGE | {Core|Taps|Full} {B} - {T} | range of {n} bars, ended {age} ago | close {c}[ | taps {top}/{bottom}]
EARLY WARNING: {chart tf} close {c} {above|below} {tf} {Core|Taps|Full} edge {edge}; {tf} bar still open      (parked, 7.5)
```

- **Order (D22):** a phone shows only the start of a message, so the market, the event and its direction come first.
- **With or against the impulse:** "with" means boDir = rDir (a continuation), "against" means a reversal.
- **No clock times (D22):** Pine knows the exchange's time zone, not the reader's, and a wrong-looking time is worse than none. Lengths are given in bars. {age} is the time from the close of the range's last joined bar to the close of the alert's bar, in minutes below 2 hours, in hours below 2 days, otherwise in days.
- **Pullback (D23):** how much of the impulse the range has given back (8.5). It comes before the edges, so that it is in the part a phone shows.
- **Taps:** the `taps` parts are sent while "Show taps" is on. The counts are those after the bar; on a breakout they are the frozen counts, and for a former range its final counts.
- **Former ranges:** one line is sent per range entered on the bar.

ticker is `syminfo.ticker`, and tf is the slot label (15m, 1H, 4H, 1D, 1W, 1M). Prices use `format.mintick`. Reference examples (pixels, at #23, #30 and #56):

```
GBPUSD 15m: NEW RANGE after an UP impulse | 12 bars | pullback 22% | Core 873 - 1009 | taps 2/2
GBPUSD 15m: BREAKOUT DOWN, against the impulse | range of 18 bars | pullback 22% | Core 873 - 1000 | close 842 | taps 3/3 | strong bar
GBPUSD 15m: NEW RANGE after a DOWN impulse | 12 bars | pullback 18% | Core 154 - 303 | taps 1/2
```

### 8.5 Pullback

The pullback says how much of its impulse a range has given back (D23). It is computed on the chart side from the per-bar fields (7.3). It changes no edge, no event and no decision whether an alert is sent.

`pull = max(0, rDir * (X - E)) / |X - O|`, shown in whole percent

- **X and O** are the extreme close and the origin of the impulse on the FORMING bar. The engine reuses these fields for the next cycle after a breakout, so the chart side keeps them for the range.
- **E** is the range's edge on the side of the origin: the active bottom after an up impulse, the active top after a down impulse. The outer level replaces it if it lies further out.
- **Outer level:** price can trade outside the range for a while and come back without moving the edges. Closes more than tau * V_r beyond E are counted, whatever event their bar has. Once a close is back at or inside E after at least 3 of them, the outer level moves to the most extreme one. Closes less than tau * V_r beyond E neither count nor end the count. The outer level never moves back.
- **Time:** the message shows the value after the bar. Because of the outer level, it can be higher than the share that the edges alone suggest, and it can exceed 100%.
- **Left out** if the chart side has not seen the FORMING bar. This happens on requested slots, for a range that formed before the chart's first bar.

**Why a number and not a filter:** the owner calls a range bad if it gives back more than about half of the impulse. The evidence for a limit at 50% is thin (12.7), so the message shows the value and the verdicts on live alerts decide later. **Why at least 3 closes:** the rule was fixed for the test of growing edges (12.7), and the figures there belong to it.

### 8.6 The start of the trading day

With "Breakout alerts: not in the first 6 hours" on, no breakout and no failed-breakout alert is sent in the first 6 hours of a trading day. The switch is off by default. Markers, drawings and all other alerts stay.

- **Trading day:** 17:00 to 17:00 New York time. The day starts with the first chart bar at or after 17:00.
- **Judged by the close:** an alert is held back if the bar that carries the event closes less than 6 hours after the start of the day. For a requested slot this is the chart bar before the arrival bar, because the slot bar closed with it.
- **Charts:** it works on intraday charts of up to 1H. On other charts it has no effect.

**What was measured:** the share of failed breakouts by hour of the trading day, on 24 charts (15m, ranges with at least 12 bars):

| Hours after 17:00 New York | Breakouts, 1.0 | Failed, 1.0 | Breakouts, 1.2 | Failed, 1.2 |
|---|---|---|---|---|
| first hour | 407 | 69.5% | 359 | 76.3% |
| hours 2 to 6 | 939 | 25.8% | 967 | 26.2% |
| first 6 hours | 1,346 | 39.0% | 1,326 | 39.7% |
| later | 3,965 | 32.2% | 4,274 | 32.5% |

- **Reading:** the effect comes from the first hour, in which the forex market rolls over. Hours 2 to 6 are not worse than the rest of the day. Version 1.2 has the same picture. The switch covers 6 hours because the owner wants fewer messages at night (D30).
- **Caution:** 21 of the 24 charts are currency pairs, 3 are stock indices. Other markets can behave differently.

### 8.7 JSON format (1.1, D9)

With "Alert format" set to JSON, every alert is one JSON document, built for a webhook. Its top-level fields are `fvr` (the schema version, 1), `build`, `symbol`, `ticker`, `market`, `currency`, `tick`, `point_value`, `chart`, `bounds`, `k`, `m`, `min_bars` and `events`. Each event has `type` (`new_range`, `reopened`, `mature`, `breakout`, `failed`, `confirmed`, `ended`, `former_range`), `tf`, `tf_sec`, `bar` and `bar_close` (ms, UTC), `close`, `alert` and `text`, and the range fields of 8.2 (`range`, `impulse`, `bars`, `bottom`, `top`, `core`, `full`, `envelope`, `unit`, `taps_top`, `taps_bottom`, `mature`, `poc`, `pullback_pct`, `overlap_pct`, `overlap_range`). Breakouts add `dir`, `kind`, `day` and `ahead`, the nearest range per timeframe that lies in the breakout direction, with `state`, `poc` and `room`. `failed` adds `before`, `confirmed` and `ended` add `dir` (and `ended` adds `how`).

- `day` is the form of the trading day so far (17:00 to 17:00 New York): `balanced`, `P`, `b`, `trend up`, `trend down` or `first 6 hours`. It is only in the JSON; the text messages do not change.
- The JSON holds back no event. `alert` says whether the text format would send the event with the current switches and limits, and `text` carries that message.
- Detection, the alert switches and the limits are the same as in 1.0.

## 9. Inputs

| Input | Type | Default | Purpose |
|---|---|---|---|
| Boundaries | enum Core, Taps, Full | Core | active edges |
| Impulse size (K) | float 2.0 to 6.0, step 0.25 | 3.0 | one-bar impulse threshold in V |
| Minimum range bars (M) | int 4 to 30 | 6 | forming length; quiet-exit window (M of 2M) |
| Timeframe 1 / 2 / 3 | on/off, timeframe, colour | on, Chart, #2962FF / off, 60, #FF9800 / off, 240, #9C27B0 | slots |
| Ranges kept per timeframe | int 1 to 30 | 10 | N_keep |
| Relevance horizon (bars) | int 50 to 5000 | 500 | expiry age |
| Alert: range forming / breakout / price in former range | bool | on / on / off | alert classes; the early-warning alert is parked (7.5) |
| Minimum range bars for alerts | int 4 to 300 | 12 | N_alert: shorter ranges send no alert (8.2, D22) |
| Show status table | bool | on | the status table (10.3) |
| Show taps | bool | on | tap counts in the range's label and the alerts, and a number at each tap (10.9); in the detailed view also a small dot on each bar on which a visit starts |
| Taps for a mature range | int 1 to 10 | 3 | taps needed on each side (1.1) |
| Alert: range mature | bool | off | alert when a range becomes mature |
| Breakout alerts: mature ranges only | bool | off | filter for the breakout and failed-breakout alerts (8.2) |
| Show candidates | bool | on | faint outline of the current candidate (D4) |
| Second boundary | enum None, Core, Taps, Full | None | outline another pair of edges |
| Debug mode | bool | off | Data Window, log, debug table, invariant checks |
| Calculation start | on/off, time | off, 2025-01-01 00:00 UTC | reproducible start |
| Label size | enum Tiny, Small, Normal | Small | text size of the range labels (10.6) |
| Past ranges | enum Edge lines, Bands | Edge lines | how an ended range runs on to the right (10.1) |
| View | enum Compact, Detailed | Compact | amount of text and markers, and the strength of past ranges (10.7) |
| Table position | enum Top right, Bottom right, Bottom left | Top right | corner of the status table (10.3) |
| Colours | enum Breakout direction, Timeframe | Breakout direction | colour of ended ranges and breakout markers (10.7) |
| Up, down, quiet end | three colours | #4CAF50, #EF5350, #9E9E9E | the colours of "Breakout direction" (10.7) |
| Show POC | bool | on | the point of control line of each range (10.8) |
| Enlarged zone | bool | on | a range's box shows its drawn zone (3.9, 10.1); off: its active edges. The tap counts don't change |
| Alert: failed breakout | bool | off | also sends the FAILED alerts; needs "Alert: breakout" (8.2, D30) |
| Breakout alerts: not in the first 6 hours | bool | off | holds back breakout and failed-breakout alerts at the start of the trading day (8.6, D30) |

A study keeps its saved inputs by position, so inputs added after 0.9.0 are declared last, in the order 0.9.1 ("Minimum range bars for alerts"), 0.9.3 (from "Label size" to "Show POC") and 1.0 (the last three rows above).

K and M are the only rules a user should tune. Core is the default because it matches the marked zone, and its breakout bar holds for V from 30 to 105 px, against 30 to 74 px for Full (12.6.13). Taps signals a breakout only beyond every edge the range has tested, so it alerts later. In the sideways suites it sends fewer breakout alerts in choppy data and slightly fewer in the other two (12.5).

The fixed constants stand at the top of the script. No input changes them.

| Constant | Value | Constant | Value |
|---|---|---|---|
| V window | expanding, 20 to 100 counted bars | Coverage share / peak factor | 0.25 / 0.5 |
| V floor | 4 ticks | Density floor | 1/8, from n >= 2M |
| V_r floor factor | 0.6 | Zone Core distance | 1.25 V_r |
| tau | 0.25 | Strong bar | 1.5 V_r and above rec |
| Two-bar move | 2.0 V_r over both bars | Two-bar distance | close 1.5 V_r beyond the edge |
| Impulse window / efficiency | 8 bars / 0.6 | Gap guard | gap > 0.5 V_r needs body >= 1.0 V_r |
| Retracement cancel | 0.55 | Pending bars | 5 |
| Forming efficiency | 0.5 | Deferral | L < 8, pace K_8 V_r / 8, ER 0.6 |
| Midline crossings | 2 | Requested history | 5,000 slot bars |
| Minimum Core height | 2 ticks | Overlap threshold / links | 0.3 / 2 |
| Candidate timeout | 4M | Candidate restart | 0.75 V |
| Longest range | 300 joined or 600 slot bars | Tap pairing | two levels within tau * V_r |
| Tap band | 0.25 of the zone's height | Drawn zone | second returned move; moves of at most 3 closes |
| Reopening | within 24 bars of the breakout bar | Reopening distance | at most 2.0 V_r beyond the edge |
| Earlier start | at most 150 bars before the forming bar | Earlier start, bars skipped in a row | 3 |
| Strength after a quiet exit | at least 1.0 | Longest move measured for it | 24 bars |

## 10. Visualisation

### 10.1 Boxes

All boxes, lines and labels use `xloc.bar_time`, with transparency on Pine's 0 to 100 scale. Their colour is the range's colour (10.7): the slot colour, or the colour of the way the range ended. The renderer draws only from the exported state. It reuses per-slot pools of boxes, lines and labels through setters and hides the unused ones.

A box whose start lies before the first chart bar has its left edge clamped to the first chart bar's time. TradingView draws and clips such a box, but it places a box text outside the box, at its right edge (P5). Labels and lines are clamped in the same way.

A range's text is not in its box but in a label (10.6). Only the candidate and, in the detailed view, the overlap band have a box text: tiny, at the top left.

| State | Fill | Border | Right edge | Box text |
|---|---|---|---|---|
| candidate | none | dotted 1 px | candidate's last bar | detailed view: `{TF} candidate, {n} bars` |
| FORMING | 80 | solid 2 px | last joined bar | none |
| PENDING | 80 | dashed 2 px | frozen | none |
| drawn zone larger than the active edges | none | dotted 1 px outline of the active edges; current range only, in the compact view with transparency 40 | as main box | none |
| ended | by relevance and view, see below | by relevance and view | by "Past ranges" | none |
| second boundary | none | dotted 1 px | as main box | none |
| overlap band | 55, compact view 78 | dotted 2 px, compact view none | as forming range; N's last joined bar once N has ended | detailed view: band text (6.3) |

**Enlarged zone.** With "Enlarged zone" on (default), the box of a range covers its drawn zone (3.9). Its edge lines and its label stand at the same edges. The label's tooltip names both pairs of edges (10.6). With the input off, the box covers the active edges. The chart side keeps the zone levels of the last 64 ranges per slot; an older range is drawn with its active edges.

**Past ranges.** The input "Past ranges" sets how an ended range runs on to the right:

- **Edge lines** (default): the box covers the range's own bars only, from its first bar to its last joined bar. Two lines carry its top and bottom edge on to the right, with the border's style, width and colour. Once the range is CONSUMED, the lines end at the cut time.
- **Bands:** the box itself extends to the right, or ends at the cut time once the range is CONSUMED.

**Ended ranges in the detailed view** show their relevance by the line style:

| Relevance | Fill | Border and edge lines |
|---|---|---|
| UNTESTED | 88 | solid 1 px |
| TESTED or ACCEPTED | 92 | dashed 1 px |
| CONSUMED | 92 | dotted 1 px |

**Ended ranges in the compact view** (default) have solid lines only and show their relevance by their strength (10.7):

| Ended range | Line transparency and width | Fill of the box | Fill between the edge lines |
|---|---|---|---|
| price is in it again (10.7) | 0, 2 px | 88; with "Bands" 78 | 78 |
| UNTESTED | 20, 1 px | 88 | 92 |
| TESTED or ACCEPTED | 72, 1 px | 95 | 95 |
| CONSUMED | 72, 1 px | 95 | no edge lines |

The fill between the edge lines is a `linefill`; with "Bands" there is none. In both views a range linked by the FORMING current range has 2 px lines (6.3).

A candidate discarded by RESTART or CANCEL disappears on the next render.

### 10.2 Markers

Each slot has one `plotshape` per marker type. Each is coloured with `input.color` variables only, plotted on confirmed bars only, and placed on the arrival bar for requested slots. The breakout triangles have the up and the down colour while "Colours" is "Breakout direction" (10.7); every other marker has the slot colour. No marker plot shows a value in the chart's status line.

| Marker | Shape and location | Compact view |
|---|---|---|
| FORMING | diamond below | hidden |
| BREAKOUT_UP | triangle up below | shown |
| BREAKOUT_DOWN | triangle down above | shown |
| FAILED | x-cross above | shown |
| LEFT, DISSOLVED, STALE | circle above | hidden |
| REENTRY | flag below | shown while "Alert: price in former range" is on |
| early warning (parked, 7.5) | square above | |
| TAP_TOP | small dot above | hidden |
| TAP_BOTTOM | small dot below | hidden |

The compact view hides the markers whose event the drawing already shows: a new box for FORMING, a box that ends for a quiet end, the tap numbers (10.9) for the taps. The dots mark the start of a visit of the tap envelope (3.7), not a counted tap.

### 10.3 Status table

The status table sits in the corner chosen with "Table position" (default top right) and is drawn on the last bar while "Show status table" is on. It has one row per slot that is on. The phase, edges and n are those of the last completed slot bar.

- **Detailed view:** a header row, and per slot: timeframe; phase, "warm-up: {k} bars left" or "disabled: {notice}"; active edges; n; last event and its time. The last event leaves out EXCURSION, NOJOIN, DEFER, TAP_TOP and TAP_BOTTOM.
- **Compact view:** no header row and three cells per slot: timeframe; phase; `{Boundaries} {bottom} - {top} | {n} bars` while the slot has a range.

### 10.4 Debug mode

- Ten Data Window values of the native engine: phase, d, X, key, status, n, vR, ev, shift and V.
- One `log.info` line per event, in confirmed executions only.
- A debug table at the bottom right with the last 40 events (bar open time in UTC and the event's values), the check counters and the first 10 invariant warnings (3.6). Pine Logs are hard to read from outside TradingView, but tables can be read reliably, so tests read this table.
- The invariant and rule checks of 3.6.

### 10.5 Object budget

| Object | Use | Limit |
|---|---|---|
| Boxes | 3 × ((30 + 1) × 4 + 2) = 378 | 500 |
| Labels | 3 × (30 + 1 + 100) = 393: one per range (10.6) and up to 100 tap numbers per slot (10.9) | 500 (`max_labels_count`) |
| Lines | 3 × (30 × 3 + 1) = 273: two edge lines and one POC line per ended range, one POC line for the current range | 300 (`max_lines_count`) |
| Linefills | 3 × 30 = 90: one per ended range | no setting; all 90 are kept (measured) |
| Plots | 24 markers (27 with the parked early warning) + 10 Data Window values = 34 calls, only with input colours (a series colour costs two counts). TradingView reports 58 (T6) | 64 |
| Requests / tables | 3 / 2 (status, debug) | |

### 10.6 Labels

Every range has one label: the current range and each kept ended range. Labels are pooled like the boxes. Hovering over a label shows its tooltip with the range's details, so the chart itself needs little text. "Label size" sets the text size (default Small).

| | Detailed view | Compact view |
|---|---|---|
| Position | above the top left corner of the range's box | one corner per slot, so that labels of two timeframes with the same start don't cover each other: slot 1 above the top left corner, slot 2 below the bottom left corner, slot 3 above the top right corner |
| Colour | the chart's text colour | the range's colour (10.7); transparency 40 for an ended range that price has come back to and is not in now |
| FORMING | `{TF} forming, {n} bars` plus `, taps {top}/{bottom}`, `, mature`, `, migrating up/down`, `, in old value` | `{n} bars · taps {top}/{bottom}` plus ` · mature` |
| PENDING | `{TF} breakout {up/down}, unconfirmed` | `breakout {up/down}?` |
| ended | `{TF}, {n} bars` | `{n} bars · taps {top}/{bottom}` |

**Room for tap numbers.** If a tap number (10.9) of the same range stands at the label's corner, the label moves out to the wick of the furthest such number and its text moves one line further. "At the corner" means within 32 chart bars of the label's start in the compact view, 52 in the detailed view, and within 0.75 V_r of the label's price. Both are estimates, because Pine does not know the zoom.

The tap parts are shown while "Show taps" is on. A compact label starts with `{TF} · ` when more than one slot is on or a slot is requested.

The tooltip has one fact per line:

1. `{TF} range, {state}`: forming; breakout up or down, unconfirmed; ended by a breakout up or down; ended quietly, with "price left", "dissolved" or "too old".
2. `{n} bars after an up impulse` or `after a down impulse`.
3. `{Boundaries} {bottom} - {top}`, and if the box is larger, a line `Drawn zone {bottom} - {top}`.
4. `Taps {top}/{bottom} (top/bottom)`.
5. `POC {price} (volume rows of {height})`, if the range has a POC (10.8).
6. For an ended range, by relevance: "Price has not come back" (UNTESTED), "Price has come back" (TESTED), "Price has traded in it again" (ACCEPTED) or "Price has traded through it" (CONSUMED).
7. Compact view: "Price is in it now" for a range that price is in again (10.7); "Migrating up" or "Migrating down" for a FORMING range; and per link `Overlaps the {TF} range from {yyyy-MM-dd HH:mm} ({ov}%)`, as long as the linked range is in the ledger and the two still intersect.

### 10.7 Views and colours

**View.** The compact view is the default. It keeps the chart readable when several ranges and timeframes are shown: short labels, no text in boxes, solid lines only, fewer markers (10.2), a short status table (10.3). The detailed view shows the full texts, the relevance as line styles (10.1) and all markers.

**Strength in the compact view.** What matters now is drawn strongest (10.1):

- **Price is in it again:** an ended range that is not CONSUMED and that either contains the close of the slot's last bar within its box or is linked by the FORMING current range. It has full-strength 2 px lines and the strongest fill.
- **UNTESTED:** strong lines and a light fill. Price has not come back to it yet.
- **TESTED or ACCEPTED:** faint lines and a very light fill.
- **CONSUMED:** faint, over its own bars only.

**Colours.** With "Colours" set to "Breakout direction" (default), a range's colour shows how price left it:

| Range | Colour |
|---|---|
| candidate, FORMING | slot colour |
| PENDING, BROKEN | up colour for a breakout up, down colour for a breakout down |
| LEFT, DISSOLVED, STALE | quiet colour |

The colour applies to the range's box, edge lines, fills, compact label, POC line, second boundary and the bands of its links. The breakout triangles have the up and the down colour. The tap numbers have the colour of their range. The FAILED cross, the tap dots and the other markers keep the slot colour. With "Colours" set to "Timeframe", everything has the slot colour, as before 0.9.3.

**Status line.** Only Boundaries, K and M appear behind the indicator's name on the chart. The other inputs and the marker plots are hidden there (`display`).

Rationale:

- **Compact by default:** with three slots and ten kept ranges each, full texts and three line styles cover the bars. The details are still one hover away.
- **Strength, not line style:** a dashed or dotted border needs a legend. Strong against faint reads without one: strong ranges are those price has not dealt with yet, or is dealing with now.
- **Colour by breakout direction:** the direction in which price left a range is what a trader asks of a past range first. The timeframe is in the label.

### 10.8 Point of control

Every range shows its point of control (POC): the price at which most volume traded among the range's own bars. It is drawn as a dashed 1 px line across the range's own bars, in the range's colour, and named in the tooltip (10.6). It does not run on to the right. In the compact view its transparency is 0 for a range that is UNTESTED or that price is in again, 40 for TESTED and ACCEPTED, and 60 for CONSUMED. "Show POC" switches it off.

The POC is computed on the chart side, from the chart's bars. It changes no edge, event or alert.

```
bars     the chart bars with open time t, key <= t < end
         key = open time of the range's first bar, end = close time of its last joined bar
w        row height = max(tick, V_r / 8 rounded to the tick)
         V_r of the slot bar on which the chart side first sees the range (its FORMING bar)
row k    the prices from k * w to (k + 1) * w
volume   each bar's volume is spread evenly over its high-low span; a bar with high = low
         counts in its one row; a bar without volume counts 1
POC      the middle of the row with the most volume, rounded to the tick
         tie: the row nearest to the middle of the Core, then the lower one
```

- **Update:** bars are added when a slot bar joins the range (n grows while FORMING), oldest first. So the bars of an excursion count once a later bar has joined, and the bars of a breakout do not. The POC is frozen while the range is PENDING and after it has ended.
- **Timing:** the step runs in the confirmed execution of a new slot bar, before the renderer. On the live arrival bar of a requested slot, the unconfirmed executions draw the POC of the slot bar before.
- **Limits:** the chart side keeps the last 5,000 chart bars. A range whose first bar lies before them, or before the first chart bar, has no POC, and neither has a range that would need more than 2,000 rows. POC and row height are kept for the last 256 ranges per slot.
- **Chart dependence:** a requested slot's POC comes from the chart's finer bars. The same range can therefore have a slightly different POC on a chart of another timeframe. T2 does not cover the POC.

Rationale:

- **The range's own bars:** a session or visible-range profile mixes the range with the impulse before it and the breakout after it. The POC here answers one question: where inside this range did the market trade most.
- **Rows in V_r:** a row of V_r / 8 needs no setting and works on any instrument. The 11 ranges measured had 23 to 43 rows over the span of their bars.
- **Approximate on short ranges:** with few bars the profile is flat. On 11 ranges of 9 to 51 bars, the strongest row held 5 to 8% of the volume. Halving or doubling the row height moved the POC by at most a tenth of the Core's height on 7 of them and by up to a quarter on the others.

### 10.9 Tap numbers

With "Show taps" on, every counted tap (3.7) has its number on the chart, per side from 1 up.

- **Place:** at the bar with the most extreme close of the visit, where the market turned. Top numbers stand above that bar's high, bottom numbers below its low. The text is tiny, in the range's colour; for an ended range that price has come back to and is not in now, the compact view uses transparency 40.
- **Tooltip:** `{TF} {top|bottom} tap {k} of {n}`, and in a second line `Turned at close {price}, {yyyy-MM-dd HH:mm} UTC`.
- **Which taps:** the first n points of a side are its n counted taps. A running visit that has not turned yet has no number. When the drawn zone changes, the taps are counted again (3.7), so numbers can move or disappear while the range is FORMING or PENDING. They are fixed once it has ended.
- **Pool:** 100 labels per slot. The current range comes first, then the ended ranges from the newest to the oldest. Taps before the first chart bar are left out.

**Why numbers (D27):** the owner asked to see where the taps were. The label alone says "taps 3/1", and nobody can check that without the bars.

## 11. Code architecture

### 11.1 Repository layout

```
src/fair_value_range.pine         the indicator
tests/probes/P1 .. P8             platform probes (12.3)
tests/harness/fvr_harness.pine    engine copy and the cases of 12.5 and 12.6 (12.2)
tests/harness/fvr_suites.pine     engine copy and the sideways suites of 12.5 (12.2)
tests/cases/gbpusd-*.md           reference cases: description, digitised bars, expected outputs
tests/cases/calibration.md        labelled cases of 12.7: bar times, labels, results; no market data
tests/cases/live-2026-12-16.md    the owner's verdicts on the first day of live alerts (12.7, D22); no market data
docs/concept.md                   this document
docs/tradingview-description.txt  text for publishing the script on TradingView
```

### 11.2 Script layout

The file is laid out in this order:

1. header with `indicator("Impulse Fair Value Range", shorttitle = "FVR", overlay = true, max_boxes_count = 500, max_labels_count = 500, max_lines_count = 300)`
2. constants and codes
3. inputs
4. UDTs (chart side only)
5. helpers
6. engine, including ledger and export, and snapshot
7. slot resolution
8. engine call and request sites
9. renderer and markers
10. alerts
11. plots, debug output and status table

The engine sits between `// ==== ENGINE BEGIN ====` and `// ==== ENGINE END ====`, so both harness scripts can copy it verbatim.

### 11.3 Codes

- Phase: WARMUP 0, IDLE 1, IMPULSE 2, CANDIDATE 3, FORMING 4.
- Status: none 0, FORMING 1, PENDING 2, BROKEN 3, LEFT 4, DISSOLVED 5, STALE 6.
- Relevance: UNTESTED 0, TESTED 1, ACCEPTED 2, CONSUMED 3.
- boKind: 0 none, 1 strong bar, 2 impulse, 3 two bars.
- Boundaries: Core 0, Full 1, Taps 2.

Event flags are summed and tested with `hasFlag(x, f) => math.floor(x / f) % 2 == 1`:

| Value | Event | Value | Event |
|---|---|---|---|
| 1 | IMPULSE | 2048 | LEFT |
| 2 | CANDIDATE | 4096 | DISSOLVED |
| 4 | RESTART | 8192 | STALE |
| 8 | CANCEL | 16384 | NOJOIN |
| 16 | FORMING | 32768 | DEFER |
| 32 | BREAKOUT_UP | 65536 | REENTRY |
| 64 | BREAKOUT_DOWN | 131072 | ACCEPTED |
| 128 | BO_IMPULSE | 262144 | CONSUMED |
| 256 | FAILED | 524288 | LINK |
| 512 | CONFIRMED | 1048576 | EXPIRED |
| 1024 | EXCURSION | 2097152 | TAP_TOP |
| 8388608 | REOPEN | 4194304 | TAP_BOTTOM |
| 16777216 | MOVED | | |

### 11.4 Helpers

```
lowerBound / upperBound(array<float> a, float x)  first index with a[i] >= x / > x, binary search
sortedInsert(a, x) => array.insert(a, upperBound(a, x), x)
medianSorted(a)    => array.get(a, math.ceil(array.size(a) / 2.0) - 1)

coverageCore(array<float> lo, array<float> hi, float share, float peakF) =>     // sorted body lows, highs
    int n = array.size(lo), int peak = 0, float bot = na, float top = na
    if n > 0
        for i = 0 to n - 1
            peak := math.max(peak, upperBound(lo, lo[i]) - lowerBound(hi, lo[i]))
        int need = math.max(2, math.min(math.ceil(share * n), math.ceil(peakF * peak)))
        bot := first lo[i], scanning up, with upperBound(lo, lo[i]) - lowerBound(hi, lo[i]) >= need
        top := first hi[i], scanning down, with upperBound(lo, hi[i]) - lowerBound(hi, hi[i]) >= need
    [bot, top, peak]

impulseScan(array<float> cw, float u, float k, float eff) =>     // cw = c_t .. c_{t-8}; na ends the scan
    c = cw[0], dir = 0, nStar = 0, origin = na, best = 0.0, path = 0.0, mx = na, mn = na
    for nn = 1 to 8
        cn = cw[nn]
        if na(cn)
            break
        path += abs(cw[nn - 1] - cn); mx := nn == 1 ? cn : max(mx, cn); mn := nn == 1 ? cn : min(mn, cn)
        delta = c - cn; kn = max(k, 2 * k / 3 * sqrt(nn)); er = path > 0 ? abs(delta) / path : 0
        lead = delta > 0 ? c >= mx : delta < 0 ? c <= mn : false
        if abs(delta) >= kn * u and er >= eff and lead and abs(delta) > best
            best := abs(delta); dir := sign(delta); nStar := nn; origin := cn
    [dir, nStar, origin]
```

Other helpers:

- `midlineCrossings(closes)` (3.2)
- `deferLeft` (4.4, path from cw)
- `tapSide`, `tapStep`, `tapWiden`, `tapFailed`, `tapReset` (3.7; the tap state is one float array: edge, number of visits, armed, level and pending level per side)
- `legStrength` (4.4, the strength of the move up to X)
- `zoneClose` (3.9, one close, with the zone's returned moves), `zoneTaps`, `tapTurns` (3.7, the tap points and the counted taps)
- `returnAdd` (3.8, the two furthest returned moves per side)
- `tapPrune` (drops the tap points of ranges that have left the ledger)
- `pushWindow` (a bounded array)
- `packState` (7.3)
- `relevanceStep`, `overlapStep`, `prune` (5.3, 6.2, 5.4)
- `shiftCode`, `tfLabel`, `fmtPrice`, `fmtTime`

### 11.5 Engine

```
fvrEngine(o, h, l, c, tOpen, tClose, m, k, bounds, startTime, tick, vFixed, nKeep, horizon,
          exportAfter, exportAll, reset) =>
    // every bar, unconditionally
    var cnt = 0
    if reset: reinitialise all state                                   // harness only
    counted = not na(c) and tOpen >= startTime; idx = cnt; c1 = c[1]; o1 = o[1]
    tr   = not counted ? na : (cnt == 0 or na(c1)) ? h - l : max(h, c1) - min(l, c1)
    v    = not na(vFixed) ? vFixed : size(trWin) >= vMin ? max(medianSorted(sorted copy of trWin), vFloor * tick) : na
    if counted: push tr onto trWin, keep the last 100 values      // var array; bar t is added after V_t
    dc   = (cnt == 0 or na(c1)) ? 0 : abs(c - c1)
    cw   = array.from(c, c[1], ..., c[8]); if cnt < 8: cw[cnt + 1 .. 8] := na
    state = not exportAfter and barstate.islast ? packState() : na      // requested: state after t-1

    // state: var scalars and var arrays only (no UDT): phase, d, x, org; candidate kStart, kEnd, kN,
    // kC0, kPath, kLo, kHi, kRec, sorted kBLo, kBHi, kTr, bar-order kSqL, kSqH, kC; range key, status,
    // rDir, boDir, boKind, sIdx, n, nForm, pend, rec, edges, vR, lastJoin, sorted rBLo, rBHi, rTr, bar-order
    // rSqL, rSqH, rHistB, rHistT, exWin; learned edges rGB, rGT; running and returned moves; tap state tp and the
    // extreme close of a pending breakout; drawn zone, its returned moves and tap state, the range's closes and tap points; links;
    // strength of the move up to X, what started the cycle, strength behind the range (4.4); the last 25 closes;
    // the last 150 bars and the first candidates of the impulse (3.10);
    // the same fields once more for a range that can reopen; ledger (28 floats per record) and its tap points

    if phase == WARMUP and counted and not na(v): phase := IDLE
    if phase != WARMUP and counted
        relevanceStep; reopening (4.5); running move outside (3.8); pending check (4.3)
        phase rules (3.2, 4.1, 4.2, 4.4) using impulseScan(cw, ...)
        FORMING join: insert the body into rBLo, rBHi; coverageCore; on DISSOLVED discard the arrays
        with the range, otherwise apply the learned edges, tapStep, widen the tap envelope to the new Core,
        insert TR and commit edges, n, shift, lastJoin. Excursion and no-join bars: tapStep only
        strength of the move up to X, if this bar set X (4.4)
        candidate join, then the forming test (rule 5 of 3.2), after a quiet exit with the strength
        FORMING event: move the candidate arrays into the range arrays; rec := kRec; nForm := kN;
        tap envelope := Core; replay the candidate's closes with tapStep
        earlier start (3.10): take back bars from the store of the last 150 bars into the range arrays
        returned move that ended on this bar and status FORMING: move the edge (3.8)
        if status == FORMING: overlapStep
        if status is FORMING or PENDING: drawn zone (3.9), then the taps at it (3.7)
        a range that ended: append it to the ledger; if BROKEN, keep its data for a reopening (4.5)
        prune; if status is FORMING or PENDING: rec := max(rec, dc)
        note the first candidate that a RESTART discarded, or forget it (3.10)
    if counted: write bar t into the bar store; cnt += 1
    if exportAfter and barstate.isconfirmed and (barstate.islast or barstate.islastconfirmedhistory) or exportAll
        state := packState()                                             // native: state after t; harness: every bar
    [30 per-bar fields of 7.3, with state as field 30, and the debug vector]
```

"Move" means reassigning `var` array references and giving the candidate, or the next range, fresh arrays. A range enters the ledger with final index = idx and last acceptance = the breakout bar for BROKEN, otherwise idx. `exportAll` is for the harness only: it packs the state after every bar, so the ledger can be checked on any bar. Prices, vFixed and reset are parameters, so one engine serves the chart, the requests and the harness.

### 11.6 Snapshot and request sites

```
fvrSnapshot(m, k, bounds, startTime, nKeep, horizon) =>
    [a1, ..., a29, st, dbg] = fvrEngine(open, high, low, close, time, time_close, m, k, bounds, startTime,
                                   syminfo.mintick, na, nKeep, horizon, false, false, false)
    [a1[1], ..., a29[1], st]

[s2_tOpen, ..., s2_state] = if slot2.requested
    request.security(syminfo.tickerid, slot2.tf, fvrSnapshot(...), lookahead = barmerge.lookahead_on, calc_bars_count = 5000)
else
    [int(na), ..., NA_STATE]                 // typed na values; NA_STATE is an array<float> variable set to na
```

The native call passes `exportAfter = true`.

### 11.7 Chart side

UDTs exist only on the chart side:

- `Snap`: the per-bar fields that the chart side uses, and the state array.
- `Slot`:
  - on, tf, label, colour, native or requested, notice, lastEvent = 0, rendered = 0, last event for the table
  - the pools of boxes, labels, lines and linefills, with the tap numbers
  - the values of the slot bar before, for the messages, and the key of the last range announced as mature (8.2)
  - for the pullback X, O, the outer level and the count of closes beyond it (8.5)
  - the zone levels of the last 64 ranges (3.9)
  - the volume rows of the current range and the POCs of the last ranges (10.8)

| Function | Responsibility |
|---|---|
| resolveSlot | 7.1 |
| render | state array to boxes, labels, lines, styles and bands (10.1, 10.6 to 10.8, 6.3), setters only, called on a new version |
| tapMarks, tagRoom | the tap numbers (10.9) and the room a label leaves them (10.6) |
| zoneStep, zoneNow, zoneOf | the zone levels of the current and of an ended range (3.9) |
| rangeColor, tag, tip, edgeLine | the range's colour (10.7), its label and tooltip (10.6), one edge or POC line (10.1, 10.8) |
| pocStep, pocAdd, pocBest, pocOf | 10.8; the step changes the slot and runs before render in the confirmed execution of a new slot bar |
| messages | 8.2, 8.4, 8.6 |
| checkBar, checkState | the invariants of 3.6, in debug mode |
| pullStep, pullback | 8.5; the step only reads the slot, so messages and commit share it |

### 11.8 Per-bar data flow

1. Resolve the inputs and slots.
2. Call the native engine (always, even if no slot is native).
3. Run the three request sites.
4. Alert pass, read-only: for each requested slot whose tOpen is not na and differs from lastEvent, build its messages and send them in one `alert(..., alert.freq_once_per_bar)`.
5. If `barstate.isconfirmed`:
   - Set markers, native messages and the log for each slot with a new slot bar, then set lastEvent = tOpen.
   - Render each slot whose state version differs from rendered.
   - Send native messages in one `alert(..., alert.freq_once_per_bar_close)`.
6. Plot markers, debug lines and Data Window values.
7. On `barstate.islast`, draw the status table.

### 11.9 Pine pitfalls

- Take every `[]` reference at the top of the engine, unconditionally. Helpers take no history.
- Call `ta.*` unconditionally and never inside `and`/`or` conditions, because v6 evaluates them lazily.
- Use no `varip` and no UDT in the engine. Use barstate flags only for export.
- A ternary cannot return a tuple, so use if/else with typed na values, including a na array.
- `for i = a to b` counts down when b < a, so guard loops with size checks. Wrap index arithmetic in `math.floor()`. Initialise every bool and give every `switch` a default.
- Initialise lastEvent and rendered to 0, because comparisons with na are always false. Ignore snapshots whose tOpen is na.
- Pass `input.color` variables directly to `plotshape`.
- Use `xloc.bar_time` with millisecond timestamps only.
- Log only in confirmed executions and in debug mode. Build strings with `str.tostring(x, format.mintick)` and `str.format_time(t, pattern, syminfo.timezone)`.
- Never count drawings with `box.all`. At the `max_boxes_count` limit it can briefly hold more boxes than the limit during unconfirmed executions (P1).
- A script with `request.security()` can run the confirmed execution of a bar twice: in Bar Replay (P3) and live (T7). Every chart-side change and every alert must therefore be idempotent, which rendering on a new state version only already ensures. A native alert is then called twice with the same message; `alert.freq_once_per_bar_close` sends it once.
- A requested D bar can have a nominal close inside a trading pause, for example on Friday for forex. Do not compare `time_close("D")` with the chart bar's close; use the change of the slot's bar time (P3, P4).

## 12. Testing and calibration plan

### 12.1 Principles

- History, Bar Replay and live must give the same confirmed output (CLAUDE.md). Tests compare event logs and edges, not screenshots.
- Expected values come from this document. The walk-through (12.6), the synthetic cases and the suites (12.5) are the golden master. They were computed during the concept phase with a throwaway offline model of sections 2 to 6. From M1 on, the Pine harness (12.2) is the oracle. For 1.0 the expected values were computed again with a throwaway model of the new rules, and the Pine engine reproduced all of them.
- No market data is committed.

### 12.2 Tools

- **TradingView:** the Pine Editor and Bar Replay, by hand or through the MCP bridge listed in the README. Tests compile, load, set inputs, step through replay, and read the Data Window, Pine Logs and screenshots.
- **Harness:** two scripts, because one script with all tests exceeds Pine's size limit. Both hold a verbatim copy of the engine section, use the chart only as a clock (case bar j is fed on chart bar start + j), hold V at 67 px and use a tick of 0.1 px. The result stands in a table at the top right: PASS or FAIL and one row per case.
  - **Cases** (`tests/harness/fvr_harness.pine`): the reference case in Core, Full and Taps mode and the synthetic cases of 12.5, 43 runs, one after another on one engine with a reset at each start. It needs the first chart bar (input, default 50) plus 2,758 bars.
    - Each run checks four things: the key events with their bars, the state after the last bar (current range and ledger), a checksum over all outputs of every bar, and a second checksum from an engine with the free, expanding V.
    - One more row checks the scan of M1 on every bar (12.6).
  - **Suites** (`tests/harness/fvr_suites.pine`): N1 to N3 of 12.5 in Core and Taps mode, 30 seeds 320 bars apart, with a reset at each seed. It compares the rates and a checksum, and needs the first chart bar plus 9,600 bars.
  - **After an engine change:** copy the engine section into both files. If a rule has changed, work out the new expected values first and write them down here.
  - **Counter-test:** a copy with a wrong constant must fail. Without the earlier start (3.10), 39 of 44 rows fail; with a drawn zone that grows from the first returned move on (3.9), 32; without the strength test after a quiet exit (4.4), 3 (S2, S21, S38).

### 12.3 Platform probes

| Probe | Question | Pass | If it fails |
|---|---|---|---|
| P1 Rollback and replay | Are `var` scalars, arrays and boxes rolled back on unconfirmed ticks? Which isrealtime and isconfirmed values do replay updates have? | rolled back; values recorded | keep a confirmed state copy |
| P2 Requested state | Does a `var` counter requested on 60 and D match native 60 and D charts? | identical | drop requested slots from v1 |
| P3 Snapshot timing | When do the 60, 240 and D fields change in history, replay and realtime, against `timeframe.change()`? | first chart bar of the next slot bar | adjust arrival |
| P4 Session alignment | Do D and W bars end on chart-bar boundaries for forex, an exchange-session market and crypto? | yes | extend the "not aligned" list |
| P5 Far-past boxes | Is a box drawn when it starts before the first chart bar? | drawn, clipped, text inside the box | clamp the left edge |
| P6 Live alerts | Are joined multi-line messages delivered once, at both frequencies? | yes; latency recorded | adjust joining |
| P7 Structure and cost | Does a 24-element site with an array compile? Pine Profiler time for 3 requests plus native on 40,000 bars? | compiles; at most half of the limit measured by an overload test on the same account | cut requested history, then N_keep |
| P8 State export | Does `barstate.islast ? state : na` with `lookahead_on` arrive exactly on the chart bars of the last slot bar in history, replay and realtime, with the content packed before that bar, without RE10139? | yes | return the current and last 2 ended ranges as scalar fields (about 35 per slot); otherwise document that HTF history starts at the first chart bar |

### 12.4 Tests on real charts

| Test | Procedure | Pass |
|---|---|---|
| T1 Replay equals history | reference day plus two days, replayed with a bar-sized interval and with 1 minute | identical logs and edges in both runs |
| T2 Requested equals native | slot 60 on 15m against native 60, same Calculation start | same keys, events and edges; events on the first 15m bar after each 60 close |
| T3 Live equals reload | log a live session, reload, compare | identical except differences caused by documented feed revisions |
| T4 Start independence | two starts 2,000 bars apart | identical from the first bar at least 100 counted bars after the later start on which both runs are IDLE |
| T5 Scale invariance | GBPUSD*1000 | same events; edges × 1000 |
| T6 Load and budget | 3 slots, 30 kept, debug on, longest history | no error; at most 500 boxes, 500 labels, 300 lines and 64 plots reported; time within P7 |
| T7 Live alerts | 1m chart with 1m, 5m and 15m slots, one session | each alert once, with the text and suffix of 8.4 |
| T8 Harness equals document | both harness scripts (12.2) | every row passes. The rows of 12.6.13 come from the throwaway model that the harness has confirmed |
| T9 Illiquid symbol | thin stock or future on 1m | V >= 4 ticks; no Core under 2 ticks forms; event rate recorded |

### 12.5 Synthetic cases and suites

Defaults (Core), V = 67 px. Each case starts from a prefix of the 12.6 table. `gen(c_1..c_k)`: o = previous close, h = max(o, c) + 0.25 V, l = min(o, c) - 0.25 V. `zz(base, j, a) = base + a * V * (-1)^j`. The key events listed leave out IMPULSE, CANDIDATE, RESTART, CONFIRMED, EXCURSION, NOJOIN, DEFER, TAP_TOP and TAP_BOTTOM unless named. N_keep and the horizon have their defaults unless the case sets them. The prefix's own events also occur.

| Case | Bars | Expected key events |
|---|---|---|
| S1 Pullback | #1-#13, 20 bars c_j = 1042 - 0.45 V j | CANCEL #28 (below the 55% level 614.1); no FORMING |
| S2 Choppy grind out | #1-#29, 60 bars c_j = 1000 - 0.3 V j + 0.4 V (-1)^j | LEFT #45, n = 28, Core 873 to 993; no breakout. The slot is in IMPULSE down; the candidate from #47 ends with CANCEL (timeout) #70 |
| S3 Smooth grind out | #1-#29, 60 bars c_j = 1000 - 0.3 V j | LEFT #45, n = 28, Core 873 to 993; no IMPULSE event after LEFT (closes-window check) |
| S4 Slow wide grind | #1-#29, 80 bars c_j = 1000 - 0.15 V j + 0.5 V (-1)^j | MOVED on every second bar from #41 to #109; still FORMING at #109 with n = 98, Core 192.7 to 993.3, Full 155.8 to 1107. Each swing below the edge comes back and pulls the edge along. Up to 0.9.3 the range ended LEFT at #61. A known weakness (14.1) |
| S5 Steady exit | #1-#29, 30 bars c_j = 1000 - 0.5 V j | LEFT #41, n = 24, Core 873 to 1000; no breakout (8 bars × 0.5 V < 5.66 V) |
| S6 Failed, then real | #1-#30, gen(905, 925, 900, 935, 915, 930, 910, 925), 3 bars c_j = 925 - 2.2 V j | BREAKOUT_DOWN #30; FAILED and MOVED #31: the second returned move below (after #22) moves the bottom to 842; BREAKOUT_DOWN by impulse #40 from Core 842 to 991, n = 27, taps 3/4 |
| S7 V-shape | #1-#15, 4 bars c_j = 1009 - 1.6 V j, 12 bars zz(580.2, j, 0.3) | CANCEL, IMPULSE #18; FORMING #26, s = #21, Core 560.1 to 600.3 |
| S8 Stacked range | #1-#29, gen(1134, 1174.2), 10 bars zz(1174.2, j, 0.3) | BREAKOUT_UP by impulse #30 (134 px is below rec 136 px), continuation; CONFIRMED #35; FORMING #37, s = #32, Core 1154.1 to 1194.3 |
| S9 Drift | #1-#65, 45 bars c_j = 361 + 0.1 V j + 0.3 V (-1)^j | r2 migrates up; DISSOLVED #109 by the density floor, n = 64, Core 155 to 649.1, Full 134 to 679.3; REENTRY #110 |
| S10 Immediate return | #1-#28, gen(1015, 950), 8 bars zz(930, j, 0.3) | BREAKOUT_UP #29 (2.04 V_r, rec 136) from Core 873 to 993; FAILED #30; nothing else; n = 26, Core 884 to 991 at #38 |
| S11 Endless range | #1-#19, 300 bars zz(930, j, 0.3) | STALE #312, n = 300; REENTRY #313; ACCEPTED #314 |
| S12 Drifting candidate | #1-#13, 30 bars c_j = 1042 - 0.1 V j | CANCEL (timeout) #37, n = 24 |
| S13 Old range | #1-#37, 4 bars c_j = 394 + 2.2 V j, 10 bars zz(930, j, 0.3) | CANCEL, IMPULSE #40; REENTRY r1 #41; ACCEPTED #42; FORMING #47, s = #42, Core 909.9 to 950.1; LINK to r1, ov 100%, band 909.9 to 950.1 |
| S14 Impulsive exit | #1-#19, 26 bars zz(930, j, 0.3), 14 bars c_j = 950.1 + 0.72 V j | EXCURSION #47 to #52; DEFER #52; BREAKOUT_UP by impulse #53 (n = 35, Core 909.9 to 950.1); CONFIRMED #58. Without deferral: LEFT #52 and a silent IMPULSE #53 |
| S15 Strong bar, next range | #1-#19, 30 bars zz(930, j, 0.3), 1 bar c = 1097.5, 12 bars zz(1097.5, j, 0.3) | BREAKOUT_UP (strong bar) #50, n = 38; CONFIRMED #55; FORMING #56, s = #51, Core 1077.4 to 1117.6. Up to 0.9.3 no range followed, because the bar is no impulse |
| S16 Persistent swing | #1-#13, 150 bars c_j = 950 - 2 V sin(2 pi j / 16) | FORMING #20, s = #12, on the first half swing (Core 816 to 899); EXCURSION #22 to #26; LEFT #27 upward (n = 9, Core 826.2 to 899); CANCEL and REENTRY #30; ACCEPTED #31; no further range, because no swing is an impulse. Up to 1.1 one range held the whole swing (s = #14, n = 150). A known cost of the earlier start (14.1): with #12 and #13 the Core is narrower on this path, and six closes in a row lie outside its zone |
| S17 Gap bar | #1-#29, bar (1150, 1170, 1140, 1160), gen(990, 960, 930) | EXCURSION #30 only (gap 150 px, body 10 px); the range continues, n = 21, Core 873 to 1000, Full top 1176.8. The drawn zone stays at the Core: one returned move above |
| S18 Full inside box | Full mode, #1-#29, gen(1095, 1092, 1098, 1094, 1096, 1093) | six NOJOIN bars; no LEFT; n stays 18 |
| S19 Six-bar bounce | #1-#42, bar (398, 445, 392, 430), then #43-#65 (renumbered +1) | no range from the bounce (1 crossing); FORMING #19 and #54, BREAKOUT_DOWN #30. Without rotation: a false range from the bounce |
| S20 Quiet continuation | #1-#29, 14 bars c_j = 1000 + 0.5 V j, 12 bars zz(1448.9, j, 0.3) | LEFT #37 upward, on the side of rDir (n = 20, Core 873 to 1009); the slot is in IMPULSE up with X = 1268 and O = 873, with no IMPULSE event; FORMING #49, s = #44, Core 1428.8 to 1469. The strength is that of r1, because the exit continues its impulse (4.4) |
| S21 Quiet reversal exit | #1-#29, 14 bars c_j = 1000 - 0.5 V j, 12 bars zz(551.1, j, 0.3) | LEFT #41 downward, against rDir (n = 24, Core 873 to 1000); the slot is in IMPULSE down, CANDIDATE #44, but no range forms in the pause: S = 0.94 (4.4) |
| S22 Tap edge | Core and Taps mode, #1-#28, gen(1030, 1045, 900, 880, 1040, 900, 880, 1045, 900, 880, 1085, 1090, 1095, 1100) | Core mode: BREAKOUT_UP #29, FAILED #31, BREAKOUT_UP #33, FAILED and MOVED #34 (Core top 1040), BREAKOUT_UP #39, n = 24, taps 5/6. Taps mode: BREAKOUT_UP #39 only, n = 27, taps 5/6, because the envelope reaches 1040 from the bars taken back at forming. Up to 1.1 both modes had the three breakouts |
| S23 Consumed | #1-#65, gen(480, 600, 720, 840, 900, 950, 990, 1060) | BREAKOUT_UP #66 (r2, strong bar); r1: REENTRY #70, ACCEPTED #71 (acceptance events #71 and #72), CONSUMED #73 with cut = close time of #73; r2 CONFIRMED #71 and UNTESTED |
| S24 Retention order | N_keep = 2, #1-#65, gen(480, 520, 560, 580, 560, 540, 420, 300, 200, 100), 12 bars zz(80, j, 0.3), gen(230, 240, 250, 260, 255, 250) | BREAKOUT_UP #66 (r2), CONFIRMED #71; r2: REENTRY #73, ACCEPTED #74, CONSUMED #75; FORMING #82 (r3, s = #77); BREAKOUT_UP #88, CONFIRMED #93. On #93 the ledger would hold r1 (UNTESTED), r2 (CONSUMED) and r3: r2 is removed although r1 is older, so the ledger is r1, r3. r2 cannot reopen: #69 closes 3.27 V_r above its edge |
| S25 Expiry | horizon = 50, #1-#65, 16 bars zz(300, j, 0.3) | EXPIRED #81: r1's last acceptance event is its breakout bar #30, so its age reaches 51; the ledger is empty and r2 is still FORMING |
| S26 Link accepts | #1-#37, 3 bars c_j = 394 + 2.2 V j, 12 bars zz(875, j, 0.3) | CANCEL, IMPULSE #40; REENTRY r1 #42 (re-entry time = open of #42); FORMING #48, s = #43, Core 854.9 to 895.1; LINK to r1 with ov 55% (I = 873 to 895.1), and ACCEPTED on the same bar: r1 was only TESTED, because closes alternate inside and outside it. r1's last acceptance event becomes #48 |
| S27 Early swing | #1-#13, 30 bars c_j = 950 + 2 V sin(2 pi j / 16) | FORMING #20, s = #13, on the first half swing (Core 1001.3 to 1084); EXCURSION #22 to #26; LEFT #27 downward, against rDir (n = 9, Core 1001.3 to 1073.8); CANCEL and REENTRY #30; ACCEPTED #31; no second range. This is a known cost of the 0.75 V restart: with 0.25 V the candidate restarted until #17, and one range from #18 held the whole swing |
| S28 Two-bar breakout | #1-#29, gen(950, 985), one explicit bar (1045, 1080, 1040, 1072), gen(1142, 985, 930, 960, 925, 955, 920, 890, 820, 750, 745, 740, 735, 738, 736) | EXCURSION #33: #32 and #33 rise by 157 px (2.3 V_r) to 142 px above the Core, but #32 opened with a gap of 60 px and has a body of only 27 px. BREAKOUT_DOWN by two bars #42: 890 to 750 is 2.09 V_r, and the close is 1.84 V_r below 873 (n = 29, Core 873 to 1000, rec 157); CONFIRMED #47. Without the gap guard on the first bar: BREAKOUT_UP #33, FAILED #34 |
| S29 Reopened range | #1-#29, gen(1134, 1120, 1130, 1115, 1125, 1110, 1080, 985, 960, 940, 1100, 950, 930, 960) | BREAKOUT_UP by impulse #30, CONFIRMED #35; REENTRY #37; ACCEPTED and REOPEN #38, 8 bars after the breakout and at most 1.93 V_r away. The range continues with Core 873 to 1134; at #43 n = 24, Full 771 to 1150.8, taps 2/2, and the ledger is empty |
| S30 Return from too far | #1-#29, gen(1150, 1120, 1130, 1115, 1125, 1110, 1080, 985, 960, 940, 930, 950) | As S29, but #30 closes 2.16 V_r above the edge: ACCEPTED #38 and no REOPEN; r1 stays in the ledger |
| S31 Return too late | #1-#29, gen(1134), 5 times gen(1120, 1130, 1115, 1125, 1110), gen(985, 960, 940) | A new range forms at #36 and breaks out downward at #56; REENTRY r1 #56, ACCEPTED #57, 27 bars after the breakout: no REOPEN |
| S32 Newer range removed | #1-#29, gen(1134), 14 bars zz(1105, j, 0.3), gen(975, 930, 950, 960, 940) | FORMING #36 above r1; BREAKOUT_DOWN and REENTRY #45; ACCEPTED and REOPEN #46: the newer range, whose breakout is PENDING, disappears without a record; r1 continues with Core 873 to 1134, n = 22 at #49 |
| S33 Returned moves | Core mode: #1-#29, gen(845, 900, 950, 815, 910, 960, 905, 955, 1035, 960, 1030, 950, 900) | BREAKOUT_DOWN #30; FAILED and MOVED #31: the moves below reached 819 (#22) and 845 (#30), so the bottom moves to 845. MOVED #34: 815 (#33) is the furthest now, 819 the second-furthest. MOVED #41: above, 1035 and 1030, so the top moves to 1030. The drawn zone moves with the edges, on the same bars. Core 819 to 1030, n = 30, taps 4/3 at #42 |
| | Full mode: #1-#29, gen(930, 860, 800, 752, 850, 900, 950, 890, 830, 770, 712, 850, 900, 950) | EXCURSION #33 and #40, NOJOIN #39; MOVED #41: the Core bottom falls to 752 and the Full bottom to the wick 695.3; n = 29 at #43 |
| S34 Drawn zone | #1-#13, gen(940, 900, 945, 905, 935, 900, 940, 910, 930, 1030, 930, 900, 940, 790, 785, 795, 790, 905, 930, 800, 910, 940) | FORMING #19, s = #12, Core 900 to 945. Above: #13 (1042, taken back at forming) and #23 (1030) are two moves outside the Core, so the zone's top is 1030 from #24 on. The active edge stays at 945, because the first move ended before the range formed. Below: BREAKOUT_DOWN #27 and FAILED #31 are one move and change nothing; the second one, #33 (800), moves the edge and the zone to 800 (MOVED #34). At #35 n = 17, Core 800 to 940, drawn zone 800 to 1030, taps 2/2 |
| S35 Earlier start | #1-#13, gen(1000, 960, 990, 950, 1110, 1120, 1130, 985, 940, 980, 935, 990, 950, 985) | CANDIDATE #14, RESTART #18, CANDIDATE #21; FORMING #26 with s = #12: six bars taken back, the three closes #18 to #20 above the zone are passed over. n = 12, Core 935 to 1042; at #27 n = 13, Core 940 to 1000 |
| S36 Start stays | as S35, but gen(..., 1110, 1120, 1130, 1140, ...) | Four closes outside the zone end the way back at once: FORMING #27 with s = #22, n = 6, Core 935 to 990 |
| S37 Strong quiet exit | #1-#29, 14 bars c_j = 1000 - 0.6 V j, 12 bars zz(437.2, j, 0.3) | LEFT #40 downward, against rDir (n = 23); FORMING #50, s = #45, Core 417.1 to 457.3: S = 1.12. Up to 1.1 the slot went IDLE and no range followed. S21 is the same path at 0.5 V per bar |
| S38 Weak trend, no range | #1-#19, 30 bars zz(930, j, 0.3), 1 bar c = 1097.5, 12 bars zz(1097.5, j, 0.3), 14 bars c_j = 1097.5 + 0.4 V j, 12 bars zz(1472.7, j, 0.3) | As S15 up to #62; then LEFT #71 upward, on the side of rDir (n = 15, Core 1077.4 to 1117.6); CANDIDATE #77, but no further range: S = 0.78, and the range of #56 formed after a breakout, not after an impulse of full strength. Up to 1.1: FORMING #82 |

**Sideways suites.** The prefix is #1-#13, followed by 300 gen bars. There are 30 seeds per suite, and run r uses seed x_0 = 104729 r.

```
PRNG    x = 16807 x mod (2^31 - 1), u = x / (2^31 - 1)    (exact in float: 16807 x < 2^53)
normal  z = sqrt(-2 ln u1) cos(2 pi u2);   t4 = z / sqrt((-2 ln u3 - 2 ln u4) / 4) / sqrt(2)
N1 choppy      c_j = 950 + 0.5 V z_j
N2 persistent  y_j = 0.875 y_{j-1} + 0.75 V sqrt(0.9375) z_j, y_0 = 0, c_j = 950 + y_j
N3 fat tails   N2 with t4 in place of z
```

Rates per 100 sideways bars with the default rules. "Alerts" counts FORMING, BREAKOUT and FAILED:

| Suite | median TR | FORMING | BREAKOUT | FAILED | LEFT | alerts | bars in a range | MOVED | REOPEN |
|---|---|---|---|---|---|---|---|---|---|
| N1 | 65.3 | 0.33 | 0.31 | 0.31 | 0.00 | 0.96 | 98% | 1.70 | 0.00 |
| N2 | 67.2 | 0.61 | 0.76 | 0.48 | 0.16 | 1.84 | 69% | 2.19 | 0.07 |
| N3 | 60.7 | 0.99 | 1.13 | 0.43 | 0.22 | 2.56 | 48% | 1.19 | 0.09 |

The same suites in Taps mode:

| Suite | median TR | FORMING | BREAKOUT | FAILED | LEFT | alerts | bars in a range | MOVED | REOPEN |
|---|---|---|---|---|---|---|---|---|---|
| N1 | 65.3 | 0.33 | 0.18 | 0.18 | 0.00 | 0.69 | 98% | 0.23 | 0.00 |
| N2 | 67.2 | 0.58 | 0.68 | 0.40 | 0.14 | 1.66 | 76% | 1.80 | 0.08 |
| N3 | 60.7 | 0.92 | 1.01 | 0.38 | 0.21 | 2.31 | 54% | 1.12 | 0.10 |

How the Core rates have changed:

| Stage (FORMING / BREAKOUT / FAILED / LEFT / alerts) | N1 | N2 | N3 |
|---|---|---|---|
| before the quiet continuation (4.4) | 0.33 / 0.57 / 0.57 / 0.00 / 1.47 | 0.52 / 0.47 / 0.18 / 0.19 / 1.17 | 0.69 / 0.58 / 0.14 / 0.23 / 1.41 |
| with it (D12), restart at 0.25 V | as before | 0.54 / 0.48 / 0.19 / 0.21 / 1.21 | 0.72 / 0.61 / 0.14 / 0.23 / 1.48 |
| restart at 0.75 V (D18) | as before | 0.62 / 0.46 / 0.16 / 0.24 / 1.23 | 0.83 / 0.64 / 0.12 / 0.28 / 1.60 |
| two-bar breakout (D20), 0.9.0 to 0.9.3 | as before | 0.63 / 0.57 / 0.16 / 0.17 / 1.36 | 0.82 / 0.72 / 0.12 / 0.19 / 1.67 |
| 1.0 and 1.1 (D25) | 0.33 / 0.33 / 0.33 / 0.00 / 1.00 | 0.66 / 0.72 / 0.43 / 0.20 / 1.81 | 1.00 / 1.20 / 0.44 / 0.20 / 2.64 |
| 1.2 (D33 to D35), in force | 0.33 / 0.31 / 0.31 / 0.00 / 0.96 | 0.61 / 0.76 / 0.48 / 0.16 / 1.84 | 0.99 / 1.13 / 0.43 / 0.22 / 2.56 |

- **N1 (choppy)** got calmer with 1.0: the returned moves widen the range, so the same edge is not broken again and again.
- **N2 and N3** got busier with 1.0: a range forms right after a breakout, and a breakout has 5 instead of 3 bars to fail.
- **1.2** lowers most rates a little. N2 is the exception: price is in a range for 69% instead of 58% of the bars, and with that its breakouts rise by 0.04 and their failures by 0.05 per 100 bars.
- **Minimum length:** the suites count engine events. The minimum length for alerts (8.2, D22) and the switch for failed breakouts (D30) lower the number of messages, not these rates.

Breakout alerts per 100 bars by variant (N1 / N2 / N3), measured before the quiet continuation:

| Variant | Breakouts | Bars in a range |
|---|---|---|
| 1.5 without rec | 1.67 / 0.59 / 0.63 | |
| 2.0 without rec | 0.44 / 0.39 / 0.43 | |
| 2.0 with rec | 0.29 / 0.38 / 0.40 | |
| plain 25% Core | 0.57 / 0.36 / 0.44 | 98% / 18% / 16% |

Up to 0.9.3, no rule change was allowed to raise a suite's BREAKOUT or FAILED rate, with exceptions for D12, D18 and D20. Version 1.0 exceeds these ceilings on N2 and N3, and the N3 breakouts exceed the release target of D2 (1 per 100 bars). The owner accepts this (D25). Version 1.2 exceeds the rates of 1.0 on N2 (breakouts and alerts in both modes, failures in Core mode) and for the quiet exits of N3; the breakouts, failures and alerts of N1 and N3 fall. The owner accepts this too (D36). The rates in the first two tables are the ceilings for later rule changes.

### 12.6 Reference case walk-through: GBPUSD 15m, 2026-12-11

**Setup**

- The source is a screenshot of the GBPUSD 15m chart of 2026-12-11. The screenshot is not part of the repository. 65 bars were digitised; #1 is the leftmost. y is in pixels upward, so larger means a higher price.
- V is fixed at 67 px, because no bars before #1 are visible and the expanding median needs 20. For comparison, the median TR of the 64 bars is 99 px, or 88 px without the impulse legs.
- Inputs are the defaults (Core, K = 3, M = 6) with one native 15m slot.
- Bar times are recorded in `tests/cases/gbpusd-15m-2026-12-11.md` (D10). #1 opens at 05:45 UTC, #30 at 13:00 UTC and #65 at 21:45 UTC.
- The real V on the chart is about 102 px. Core alerts are therefore unchanged, but Full mode breaks out at #37 (12.6.13).
- The chart marks an upper zone at 872 to 1002 px and a lower zone at 100 to 352 px. The red/green position box is a manual drawing.

```
  #     o     h     l     c   |  #     o     h     l     c   |  #     o     h     l     c
  1   210   278   209   245   | 23   819   932   817   899   | 45   369   376   299   354
  2   242   259   186   218   | 24   899   929   877   927   | 46   349   363   293   300
  3   229   294   182   268   | 25   927   959   875   884   | 47   303   305   134   155
  4   270   286   242   264   | 26   884   956   850   923   | 48   154   233   134   232
  5   266   313   264   286   | 27   925   974   879   879   | 49   232   244   147   152
  6   240   435   226   413   | 28   879   914   828   873   | 50   150   219   149   206
  7   412   503   381   499   | 29   873  1010   873  1000   | 51   206   221   152   178
  8   502   749   502   711   | 30  1000  1000   842   842   | 52   177   226   177   222
  9   713   809   669   715   | 31   841   859   794   841   | 53   222   282   186   279
 10   714   766   628   729   | 32   845   857   729   743   | 54   276   330   269   275
 11   729   978   684   899   | 33   744   801   719   728   | 55   274   308   231   297
 12   899   995   874   898   | 34   734   737   663   676   | 56   296   335   275   326
 13   896  1059   873  1042   | 35   674   763   637   670   | 57   324   335   280   319
 14  1040  1069   943   953   | 36   670   715   584   586   | 58   319   319   286   309
 15   952  1040   952  1009   | 37   586   587   394   394   | 59   308   354   304   339
 16  1009  1036   771   873   | 38   394   504   359   480   | 60   339   357   328   334
 17   873   994   854   976   | 39   481   533   380   527   | 61   333   346   278   286
 18   972  1107   956   993   | 40   530   600   519   536   | 62   283   339   279   335
 19   991  1023   882   956   | 41   536   563   434   463   | 63   331   397   331   369
 20   956  1057   956   979   | 42   463   487   388   398   | 64   371   386   328   348
 21   978   991   860   896   | 43   398   459   328   333   | 65   339   395   228   361
 22   903   925   809   819   | 44   331   440   327   371   |
```

#### 12.6.1 Rally (#1 to #13)

| Bar | Close | Phase after | Output |
|---|---|---|---|
| #1-#6 | 245-413 | IDLE | none; #6 rises 1.90 V and no window qualifies |
| #7 | 499 | IMPULSE up | N* = 3 from #4: 3.51 V (3.46), ER 1.00, O = 264 |
| #8-#11 | 711, 715, 729, 899 | IMPULSE | X follows |
| #12 | 898 | CANDIDATE | 1 px below X |
| #13 | 1042 | IMPULSE | RESTART, 2.13 V above X; X = 1042 |

#### 12.6.2 Candidate and forming of r1 (#14 to #19)

X = 1042, O = 264.

| Bar | Close | n | ER_cand | V_r | Retracement | Crossings | Output |
|---|---|---|---|---|---|---|---|
| #14 | 953 | 1 | | | 11% | | CANDIDATE, s = #14 |
| #15 | 1009 | 2 | 1.00 | 75.6 | 4% | 1 | |
| #16 | 873 | 3 | 0.42 | 67.0 | 22% | 1 | 3-bar drop 169 px = 2.52 V_r < 3.46: no opposite impulse |
| #17 | 976 | 4 | 0.08 | 75.6 | 8% | 2 | |
| #18 | 993 | 5 | 0.13 | 75.6 | 6% | 2 | |
| #19 | 956 | 6 | 0.01 | 84.0 | 11% | 2 | FORMING r1 with s = #12, n = 8: Core 873 to 1040, Full 771 to 1107 |

**Earlier start (3.10):** the first candidate of this impulse was that of #12, which the RESTART at #13 ended. At #19 the engine goes back from #14. The closes of #13 (1042) and #12 (898) lie in the acceptance zone, so r1 starts at #12.

Output at #19: the faint candidate outline of #14 to #18 becomes a solid box over 873 to 1040 that starts at #12, with a diamond. The first alert of 8.4 follows at #23, when the range has 12 bars (8.2).

#### 12.6.3 Live update of r1 (#20 to #29)

| Bar | Close | V_r | Zone | Core after | Shift | Note |
|---|---|---|---|---|---|---|
| #20 | 979 | 84.0 | 768.00 to 1128.00 | 896 to 1009 | 6 | threshold 3 bodies from n = 9 on; only 2 contain 1040, and only 2 contain 873 |
| #21 | 896 | 84.0 | 791.00 to 1114.00 | 896 to 1009 | 0 | |
| #22 | 819 | 78.6 | 797.75 to 1107.25 | 873 to 1009 | 8 | 0.98 V_r below B; move 0.98 V_r, not strong; inside zone; joins |
| #23 | 899 | 78.6 | 774.75 to 1107.25 | 873 to 1009 | 0 | n = 12: the first alert |
| #24 | 927 | 75.6 | 778.50 to 1103.50 | 873 to 1009 | 0 | |
| #25 | 884 | 75.6 | 778.50 to 1103.50 | 873 to 1009 | 0 | |
| #26 | 923 | 72.6 | 782.25 to 1099.75 | 873 to 1009 | 32 | R 819 to 927, E 896 to 1009 (3.5) |
| #27 | 879 | 72.6 | 782.25 to 1099.75 | 873 to 1009 | 32 | |
| #28 | 873 | 69.6 | 786.00 to 1096.00 | 873 to 993 | 2 | threshold 5 bodies; only 4 contain 1009 |
| #29 | 1000 | 69.6 | 786.00 to 1080.00 | 873 to 1000 | 1 | 0.10 V_r above T, inside the buffer; joins |

Full stays 771 to 1107. n = 18 after #29. The peak rule gives the 25% threshold on every r1 bar.

#### 12.6.4 Breakout (#30 to #35)

At #30 (close 842) the bar is a **BREAKOUT_DOWN by strong bar**:

- The close is 0.45 V_r below B = 873.
- The move is -158 px = 2.27 V_r, above rec = 136 px (#16).
- The close is below the midpoint 921, and there is no gap.
- r1 freezes with Core 873 to 1000, Full 771 to 1107, n = 18 and vR = 69.6. It is a reversal.
- The slot enters IMPULSE down with X = 842 and O = 1000. The U = V scan does not fire (2.36 V < 3.0), so there is no IMPULSE event.
- Output: a dashed box, a triangle down and the second alert.

| Bar | Close | Output |
|---|---|---|
| #31 | 841 | k = 1 (a close >= 873 would fail it); X = 841 |
| #32, #33 | 743, 728 | k = 2, 3; X follows |

#### 12.6.5 Down leg and bounce (#34 to #47)

| Bar | Close | Phase after | Output |
|---|---|---|---|
| #34 | 676 | IMPULSE | k = 4; X follows. The close lies 2.83 V_r below 873, so r1 will not be able to reopen (4.5) |
| #35 | 670 | IMPULSE | CONFIRMED (k = 5); r1 is BROKEN, ended style, extends right; relevance from #36 |
| #36, #37 | 586, 394 | IMPULSE | X follows; cancel level at X = 394 is 727.3 |
| #38 | 480 | CANDIDATE | s = #38 |
| #39-#42 | 527, 536, 463, 398 | CANDIDATE | n = 2 to 5; ER_cand 1.00, 1.00, 0.13, 0.42; V_r 87.0, 87.0, 87.0, 77.4; crossings 1, 1, 2, 1; retracement at most 23%; n < 6 |
| #43 | 333 | IMPULSE | RESTART, 0.91 V below X |
| #44, #45 | 371, 354 | CANDIDATE | n = 1, 2 |
| #46 | 300 | CANDIDATE | n = 3; 0.49 V below X: no restart; X tracks to 300 |
| #47 | 155 | IMPULSE | RESTART, 2.16 V below X; X = 155. The bar also completes a 7-bar impulse of 5.69 V (ER 0.83), but it runs in the direction of the current impulse, so there is no IMPULSE event |

#### 12.6.6 Candidate and forming of r2 (#48 to #53)

O = 1000; X = 155, and from #49 X = 152.

| Bar | Close | n | ER_cand | V_r | Retracement | Crossings | Output |
|---|---|---|---|---|---|---|---|
| #48 | 232 | 1 | | | 9% | | CANDIDATE, s = #48 |
| #49 | 152 | 2 | 1.00 | 67.0 | 0% | 1 | 0.04 V beyond X: no restart; X tracks to 152 |
| #50 | 206 | 3 | 0.19 | 67.0 | 6% | 2 | |
| #51 | 178 | 4 | 0.33 | 67.0 | 3% | 3 | |
| #52 | 222 | 5 | 0.05 | 67.0 | 8% | 4 | |
| #53 | 279 | 6 | 0.18 | 67.0 | 15% | 2 | FORMING r2 with s = #45, n = 9: Core 154 to 232, Full 134 to 376 |

**Earlier start (3.10):** the first candidate of this impulse was that of #38. The RESTARTs at #43 and #47 ended the candidates before #48. At #53 the engine goes back from #48. #47 (155), #46 (300) and #45 (354) lie in the zone and join. #44 to #41 (371, 333, 398, 463) lie above the zone's top of 315.75, and the fourth bar in a row ends the way back.

#### 12.6.7 Live update of r2 (#54 to #65)

V_r is 67.0 and the zone bottom is 117.25 throughout.

| Bar | Close | Zone top | Core after | Full after | Shift | Note |
|---|---|---|---|---|---|---|
| #54 | 275 | 315.75 | 154 to 276 | 134 to 376 | 1 | 0.64 V_r above T, not strong; joins |
| #55 | 297 | 359.75 | 154 to 279 | 134 to 376 | 1 | 0.31 V_r above T; joins |
| #56 | 326 | 362.75 | 154 to 303 | 134 to 376 | 1 | 0.70 V_r above T; joins; n = 12: the alert |
| #57 | 319 | 386.75 | 154 to 324 | 134 to 376 | 1 | 25% would need 4 bodies; the peak of 6 keeps the threshold at 3 |
| #58 | 309 | 392.75 | 154 to 324 | 134 to 376 | 0 | |
| #59 | 339 | 392.75 | 154 to 326 | 134 to 376 | 17 | migration begins: R 275 to 326, E 154 to 232 |
| #60 | 334 | 392.75 | 154 to 339 | 134 to 376 | 17 | |
| #61 | 286 | 392.75 | 154 to 339 | 134 to 376 | 16 | |
| #62 | 335 | 392.75 | 155 to 335 | 134 to 376 | 22 | the peak rises to 7 and the threshold to 4 |
| #63 | 369 | 392.75 | 155 to 339 | 134 to 397 | 65 | closest call: 0.35 V inside the zone |
| #64 | 348 | 413.75 | 155 to 339 | 134 to 397 | 16 | |
| #65 | 361 | 413.75 | 155 to 361 | 134 to 397 | 17 | FORMING, n = 21 |

Bit 16 is set from #59 on, except at #63, where 72% of R lies inside E. The text at #65 reads `15m forming, 21 bars, migrating up`. The plain 25% rule would give 155 to 324 at #60 and 178 to 324 at #65.

#### 12.6.8 State after #65

| Item | Expected |
|---|---|
| r1 | BROKEN, UNTESTED, age 35 (last acceptance event #30, the breakout bar); s = #12; Core 873 to 1000; Taps 873 to 1040; drawn zone 873 to 1000; taps 3/3; only the down side seen; extended right. Full mode: age 33 (breakout #32), taps 1/1 |
| r2 | FORMING, s = #45, n = 21, Core 155 to 361, Full 134 to 397, Taps 152 to 361, drawn zone 155 to 361, taps 1/1, migrating up |
| Candidate outlines | shown while candidates existed (#12, #14-#18, #38-#42, #44-#46, #48-#52); none at #65 |
| Markers and alerts | diamond #19, triangle down #30, diamond #53; alerts #23, #30 and #56, with the 12-bar rule (8.2; #19, #30 and #53 without it) |
| Events | #7 IMPULSE, #12 CANDIDATE, #13 RESTART, #14 CANDIDATE, #19 FORMING, #30 BREAKOUT_DOWN, #35 CONFIRMED, #38 CANDIDATE, #43 RESTART, #44 CANDIDATE, #47 RESTART, #48 CANDIDATE, #53 FORMING |

#### 12.6.9 Full mode

- #19: FORMING, Full 771 to 1107.
- #30 (842) and #31 (841) join, because they lie inside Full and above zLo (786.00, then 782.25 with V_r 72.6). n becomes 20.
- #32: BREAKOUT_DOWN by impulse. N = 3 from #29 is 257 px = 3.69 V_r, ER 1.00. The close is 0.40 V_r below 771. The bar moves 1.41 V_r, below both 1.5 V_r and rec = 158 px. The slot enters IMPULSE directly. r1 freezes with Full 771 to 1107, n = 20 and vR 69.6, and O = 1107.
- #37: CONFIRMED.
- #38 to #65 follow Core mode: FORMING r2 at #53 (Full 134 to 376) and Full 134 to 397 at #65. Full-mode shift codes for #54 to #65: 64, 64, 64, 64, 0, 80, 80, 16, 80, 65, 16, 80.

#### 12.6.10 The old lower zone (illustrative, not in T8)

Whether a range exists in the lower zone depends on history before #1. The visible bars #1 to #5 have bodies within 209 to 286 px, while the marked zone spans 100 to 352. If a FORMING range R0 (Core 100 to 352, V_r 67, rec below 127 px) existed when #6 closes:

- #6 BREAKOUT_UP by strong bar: close 413 >= 368.75, move 1.90 V_r, close above the midpoint 330.5, and the gap is against the breakout. The slot enters IMPULSE, with O = 100.
- CONFIRMED #11. No IMPULSE event at #7, because the slot is already in IMPULSE up. The later events are unchanged.
- #43 REENTRY (333); #47 ACCEPTED.
- #53 LINK with ov 100%: band 154 to 232, R0 border 2 px, "in old value", and the alert names the overlap.
- At #65 the band is 155 to 352. R0's last acceptance event is #62, so its age is 3. It is not consumed, because that needs a close <= 83.25.

#### 12.6.11 Higher timeframes

A 1H slot forms no range here. For all four hour alignments, with or without partial first and last hours, and any fixed 1H unit from 100 to 200 px, the longest 1H candidate has 5 bars. A 4H slot sees four or five bars. No higher-timeframe alert is expected.

#### 12.6.12 Must not happen

- No IMPULSE, EXCURSION, NOJOIN or breakout inside r1 (#20 to #29) or r2 (#54 to #65).
- No opposite impulse at #16.
- No breakout at #22 or #29.
- No IMPULSE event at #30 to #37.
- No FAILED at #31 to #35, no REOPEN, no MOVED.
- No range from the #38 to #42 bounce, and no restart at #46 or #49.
- #63 joins.

#### 12.6.13 Sensitivity

Each row changes one value. "Same alerts" means FORMING, BREAKOUT and FAILED on the same bars. The rows come from the throwaway model of the 1.2 rules, whose other outputs the harness has confirmed (12.2). Core mode:

| Parameter | Default | Same alerts | Outside that span, or notes |
|---|---|---|---|
| V (fixed) | 67 px | 30 to 105 | Edges identical from 30 to 80. From 81, r2 goes back one bar further (#65: n = 22, Core 155 to 369, Full 134 to 459). From 106, #30 joins and the breakout comes at #37 with the same frozen Core. Below 30, no r1 |
| K | 3.0 | 2.20 to 5.95 | Up to 2.15, #16 is an opposite impulse and r1 never forms. At 6.0 nothing |
| M | 6 | 6 only | 7 and 8: forming at #20 and #54, or #21 and #55. 9 and 10: no r2. 5: forming at #18 and #52. 4: false range #41, false breakout #47 |
| tau | 0.25 | 0.05 to 0.40 | Edges identical in the whole span. From 0.45, #30 joins and the breakout comes at #32 by impulse |
| Candidate restart | 0.75 V | 0.05 to 2.10 | Edges identical in the whole span; only the RESTART bars move. At 2.15, #13 no longer restarts and r1 forms at #17. From 2.20, #47 doesn't either, and r2 forms at #48 with Full 134 to 600 |
| Skip on the way back | 3 bars | 0 to 8 (whole tested span) | no effect on the reference |
| Strong bar | 1.5 V_r | 1.0 to 2.2 | From 2.3, breakout at #32 by impulse |
| Two-bar move | 2.0 V_r | 1.0 to 3.0 (whole tested span) | |
| Two-bar distance | 1.5 V_r | 1.0 to 3.0 | At 0.95 or less, #22 is a two-bar breakout that fails at #23 |
| Impulse efficiency / cancel / density floor | 0.6 / 0.55 / 1/8 | whole tested spans (0.4 to 0.8 / 0.3 to 0.8 / 0 to 0.25) | |
| Forming efficiency | 0.5 | 0.20 to 0.95 | at 0.15 or less, no r2 |
| Midline crossings | 2 | 0 to 2 | 3: r1 at #21; 4: r1 at #24; no r2 |
| Core distance | 1.25 V_r | 0.40 to 2.0 | Edges identical from 0.80 to 1.50. Up to 0.95, #22 is an EXCURSION. r2 ends LEFT at #63 (0.40) or #59 (0.45 to 0.60). From 1.55, r2 goes back one bar further |
| V_r floor | 0.6 | 0 to 0.8 (whole tested span) | |
| Coverage share | 0.25 | 0.15 to 0.40 | r1 freezes at 873 to 1009 (0.15 and 0.20) or 873 to 993 (0.30 to 0.40). At 0.10 the breakout comes at #32 |
| Peak factor | 0.5 | 0.30 to 0.80 | Edges identical at 0.45 to 0.55. r2 at #65: 154 to 463 (0.30), 154 to 369 (0.35 and 0.40), 177 to 339 (0.60 to 0.70), 178 to 324 (from 0.75) |
| Pending bars | 5 | 1 to 8 | only CONFIRMED moves |
| Reopening: bars / distance | 24 / 2.0 V_r | 0 to 48 / 1 to 8 | no effect on the reference |

Full mode:

- The #32 breakout holds for V from 30 to 74. It moves to #36 at 75 to 78 and to #37 from 79, with the same frozen edges. At the window's own median of 99 px, Full signals seven bars after Core.
- K: same alerts at 2.20 to 3.15; #36 at 3.20 to 3.35; #37 at 3.40 to 5.95.
- V_r floor: same alerts up to 0.60; #36 at 0.65; #37 from 0.70.
- tau from 0.45: breakout at #34.
- The strong-bar factor and the two-bar distance have no effect; rec decides #32. The coverage share has none on the alerts either.
- Core distance: same alerts from 0.4 to 2.0, and r2 never ends LEFT.
- All other rows match Core mode.

Taps mode: as Core mode, except that the two-bar distance keeps the alerts from 0.70 on, and a coverage share of 0.15 also moves the breakout to #32.

#### 12.6.14 Taps

**r1.** Its drawn zone is the Core on every bar. #22 closes 0.98 V_r below the Core and #23 comes back inside, but that is one returned move only. The zone moves with the second one (3.9). The taps are counted again whenever the Core has changed.

| Bar | Close | Drawn zone after | Taps top/bottom after | Note |
|---|---|---|---|---|
| #19 | 956 | 873 to 1040 | 2/2 | FORMING. Visits since #12: bottom #12, top #13, top #15, bottom #16; all complete |
| #20 | 979 | 896 to 1009 | 1/2 | recount with the smaller zone: #13 to #15 are one top visit, and #18 starts a new one that is still running |
| #21 | 896 | 896 to 1009 | 2/2 | the top visit is complete; a bottom visit starts |
| #22 to #28 | 819 to 873 | 873 to 1009, then 873 to 993 | 2/2 | the bottom visit from #21 is still running, with its furthest close at #22 |
| #29 | 1000 | 873 to 1000 | 2/3 | the bottom visit from #21 is complete; a top visit starts |
| #30 to #35 | 842 to 670 | 873 to 1000 | 3/3 | breakout down: the running top visit counts, because price left on the other side. The bottom visit from #30 does not count |

Tap points of r1: top #13 (1042), #18 (993), #29 (1000); bottom #12 (898), #16 (873), #22 (819). A seventh point, the running bottom visit with its furthest close at #34 (676), has no number; the points freeze when the breakout is confirmed at #35.

**r2.** At #53 the zone is 154 to 232 with taps 2/2: top #45 (354) and #48 (232), bottom #47 (155) and #49 (152); the top visit of #53 is still running. The zone's top is the Core's top or the zone level (3.9), whichever is higher. The level appears with the second returned move: 279 from #54, 326 from #57 and 354 at #65. It lies above the Core's top only at #54 (279), #57 and #58 (326). With the larger zone, the taps are 1/2 from #54 and 1/1 from #57 to #65: top #45 and bottom #49, and a running top visit with its furthest close at #63 (369).

**Full mode.** The zone of r1 is the Full box, 771 to 1107: taps 1/0 from #19 and 1/1 from #29. r2 has 1/1 on every bar.

**Tap envelope.** It is 873 to 1040 for r1 on every bar, and follows the Core's top for r2 (152 to 361 at #65). Events: TAP_BOTTOM #21, TAP_TOP #29. In Full mode also #30.

**Taps mode.** The events, statuses and phases of every bar equal Core mode. Differences:

- #30: the breakout is measured against 873 (the close is 0.45 V_r below it, as in Core mode); r1 freezes with Taps 873 to 1040, and O = 1040.
- Shift codes: #20, #22, #28 and #29 carry 64 (only the Core changed). #26 and #27 carry 32 as in Core mode. #54 to #65: 65, 65, 65, 65, 0, 81, 81, 16, 80, 64, 16, 81.
- No bar of r1 or r2 pairs two levels, so the envelope moves only with the Core.

### 12.7 Calibration

- Collect 20 to 30 labelled cases across forex, indices, commodities, crypto and stocks, from 5m to 1D, with unlabelled sideways stretches (D11). Candidate cases are proposed from TradingView charts with the impulse bars, range start, forming bar and breakout bar marked; the project owner confirms or corrects every label.
- Metrics:
  - labelled ranges detected within 2 bars
  - breakouts on the labelled bar or one later
  - unlabelled alerts per labelled range
  - alerts per 100 unlabelled sideways bars
  - the suite rates of 12.5
- Release targets, set for version 1.0 (D21). Version 1.0 misses them and is released anyway (D25):
  - at least 80% on both detection shares
  - at most one unlabelled alert per labelled range
  - the sideways budget of D2
- Tune K and M first, and change a constant only for errors that repeat across markets. After every change, rerun T8 and update this document. Never tune on the reference alone.

**Slim first pass (D16).** Release calibration starts with 10 cases: 2 per market class (forex, index, commodity, crypto, stock), timeframes 5m, 15m, 1H, 4H and 1D, two cases each. If a target is missed, or met with a margin of less than one case, the set grows to at least 20 cases before anything is tuned.

- **Labels per case:**
  - the impulse (first and last bar)
  - the range (first and last bar, top and bottom)
  - the breakout bar (the first close clearly outside the range)
  - optionally an unlabelled sideways stretch (first and last bar) where no range should form
- **Independence:** labels are proposed from the bars alone, before the indicator runs on the case, and the owner confirms or corrects each one on a review page.
- **Metric definitions:**
  - **Detected:** the indicator forms a range whose first bar (key) lies within 2 bars of the labelled first bar, no later than the labelled last bar.
  - **Breakout:** that range breaks out on the labelled breakout bar or one bar later, in the labelled direction.
  - **Unlabelled alerts:** forming, breakout and failed-breakout alerts in the case window, other than those of the labelled range, per labelled range.
  - **Sideways budget:** breakout alerts per 100 bars inside labelled sideways stretches (D2).
- **Settings:** the indicator runs with its defaults (Core, K = 3, M = 6). Market data stays out of the repository: [the case file](../tests/cases/calibration.md) records symbols, timeframes, bar times and labels.

**Result of the first pass.** The owner confirmed 6 of the 10 cases and rejected 4, three of them with the note that the impulse is too weak. With the defaults, no labelled range was detected within 2 bars. In five cases a range formed, but its key lay 4 to 11 bars past the labelled start, because the candidate restarts on new extremes of 0.25 V; in one case no range formed. The targets are missed, so the set grows before anything is tuned (D16).

**Second pass (D17).** 14 new cases bring the set to 20 cases, if the owner confirms them all. Two changes are tested on them. Their values and the criteria below were fixed before the new cases were labelled:

| # | Change | Before | Tested value |
|---|---|---|---|
| H1 | Restart threshold of a candidate (3.2, CANDIDATE rule 1), as a constant of its own | tau = 0.25 V | 0.75 V |
| H2 | Impulse size K (2.1) | 3.0 | 3.3 |

- **Blind range start:** the review page proposes the impulse and the breakout bar, but not the range start. The owner sets it, because H1 depends on it.
- **Borderline impulses:** the owner also judges a few impulses that fire at K = 3.0 but not at 3.3, without knowing which side they are on. H2 depends on them.
- **H1 is adopted** if, on the new cases alone, it detects more labelled ranges than the defaults, with no fewer labelled breakouts and no more unlabelled alerts.
- **H2 is adopted** if it loses no confirmed range and the owner rejects most of the borderline impulses.
- **Limits for both:** the reference case keeps its alerts (T8), and no suite's BREAKOUT or FAILED rate rises (D12), measured with all adopted changes together. In a trial, H1 alone raised the N3 breakouts from 0.61 to 0.64 per 100 bars, and H1 with H2 lowered them to 0.53. H1 can therefore only be adopted together with H2, unless D12 changes.
- A hypothesis that fails is dropped, not adjusted on the same cases.

**Result of the second pass.** The owner confirmed 8 of the 14 new cases and rejected 6, all with the note that the impulse is too weak. The set therefore has 14 confirmed cases; one of them has no breakout. The counts come from the Pine engine on the full chart history:

| Cases | Setting | Detected | Breakouts | Unlabelled alerts |
|---|---|---|---|---|
| 8 new | defaults up to M7 | 2 of 8 | 1 of 8 | 21 |
| 8 new | H1 | 6 of 8 | 3 of 8 | 18 |
| 8 new | H1 and H2 | 6 of 8 | 3 of 8 | 13 |
| all 14 | defaults up to M7 | 2 of 14 | 1 of 13 | 37 |
| all 14 | H1 | 10 of 14 | 5 of 13 | 27 |
| all 14 | H1 and H2 | 10 of 14 | 5 of 13 | 22 |

- **H1 is adopted (D18).** It meets its criteria, and the reference case keeps its alerts. It raises the N3 breakouts, which the owner allowed as an exception (D12).
- **H2 is dropped.** It loses no confirmed range, and the owner rejected all four borderline impulses, but it breaks the reference limit. On the real chart, where V is about 102 px, the down impulse at #37 measures 5.94 V against K_8 = 6.22 V, so r2 no longer forms. In the harness, the Full-mode breakout moves from #32 to #36. K stays at 3.0.
- **Targets:** still missed, with 71% of the ranges, 38% of the breakouts and 1.9 unlabelled alerts per labelled range. Five detected ranges miss their labelled breakout: in three the breakout bar is too small for the strong-bar rule, and two ended earlier.

**Third pass (D19).** The 8 missed breakouts of the 13 labelled ones have these causes:

| Cases | Cause |
|---|---|
| 2 | The breakout move is spread over two bars, and neither reaches 1.5 V_r alone. |
| 2 | The alert comes on the labelled bar, but the range starts 3 and 4 bars late, so the case counts as not detected. |
| 2 | The labelled range is wider than the Core. One range breaks out too early, the other ends LEFT two bars before the label. Both are hits in Full mode. |
| 1 | One bar of 1.28 V_r after a quiet bar. A rule that catches it would also catch noise. |
| 1 | No range: the candidate is cancelled at a retracement of 51% (limit 50%). |

One change is tested on new cases. Its values and the criteria below are fixed before the new cases are chosen:

| # | Change | Definition |
|---|---|---|
| H3 | A third breakout clause (4.1), the two-bar move | Both bars close outward (in the direction sigma), their moves add up to at least 2.0 V_r, the second close lies at least 1.5 V_r beyond the active edge, and both bars pass the gap guard. rec does not apply. |

- **Cases:** 14 new cases from symbol and timeframe pairs not used before. At the confirmation rate so far (14 of 24), about 8 of them count, which brings the set to at least 20.
- **Selection:** by a script whose rules were fixed before the new charts were looked at, and without running the indicator on them:
  - The impulse has 1 to 6 bars, at least 5 median true ranges and at least 40% of the visible chart height.
  - At least 12 closes follow in a box no higher than 60% of the impulse, with a pullback of at most 50%, and then a close clearly outside.
  - Cases that overlap an earlier case or the reference case are left out.
  - The 14 cases are drawn at random within quotas: 2 or 3 per market class and per timeframe.
- **Blind labels:** the owner sets the range start and the breakout bar without a proposal, because H3 depends on the breakout bar.
- **H3 is adopted** if all of these hold:
  - On the new cases alone, it hits at least one more labelled breakout than the rules in force, loses none, detects no fewer ranges and sends no more unlabelled alerts.
  - On unlabelled charts not used before, two-bar breakouts end FAILED no more often than strong-bar breakouts. The count comes from the Pine engine and covers at least 100 two-bar breakouts.
  - The reference case keeps its alerts at V = 67 px and at the real V, and all cases of 12.5 keep their events.
  - The suite rates stay at or below the trial values in the next table.
- If H3 acts on none of the new cases, it counts as failed. A failed hypothesis is dropped, not adjusted on the same cases.

Breakouts / failed breakouts per 100 bars in a trial:

| Suite | Core, in force | Core, H3 | Taps, in force | Taps, H3 |
|---|---|---|---|---|
| N1 | 0.57 / 0.57 | 0.57 / 0.57 | 0.24 / 0.24 | 0.24 / 0.24 |
| N2 | 0.46 / 0.16 | 0.57 / 0.16 | 0.37 / 0.11 | 0.51 / 0.13 |
| N3 | 0.64 / 0.12 | 0.72 / 0.12 | 0.64 / 0.17 | 0.73 / 0.18 |

H3 therefore needs an exception to D12. The owner granted it in advance, up to the trial values and only if H3 is adopted (D19). All rates stay below the limit of D2. On the 14 known cases, H3 hits 7 instead of 5 of the 13 breakouts. These cases suggested the rule, so this proves nothing.

**Result of the third pass.** The owner confirmed 4 of the 14 new cases and rejected 10, eight of them because the impulse is too weak. The set has 18 confirmed cases, 15 of them with a breakout, and misses the goal of 20. The counts come from the Pine engine on the full chart history:

| Cases | Setting | Detected | Breakouts | Unlabelled alerts |
|---|---|---|---|---|
| 4 new | before | 4 of 4 | 0 of 2 | 5 |
| 4 new | H3 | 4 of 4 | 1 of 2 | 5 |
| all 18 | before | 14 of 18 | 5 of 15 | 32 |
| all 18 | H3 | 14 of 18 | 8 of 15 | 29 |

- **New cases:** met, but only just. H3 gains one labelled breakout. On another case it adds a breakout where the owner sees none, and it removes one alert elsewhere.
- **Failure rate:** met. On 20 unlabelled charts (421,811 bars), 89 of 800 two-bar breakouts end FAILED (11%), against 884 of 4,043 strong-bar breakouts (22%). Part of the gap follows from the rule, because a two-bar breakout closes further from the edge.
- **Harness:** met. All cases of 12.5 and 12.6 keep their events, and the suite rates equal the trial values.
- **Reference case at the real V:** the three alerts of 12.6.8 (#19, #30, #53) are unchanged. The range in the lower zone, which formed before #1, breaks out one bar earlier, at #7 instead of #8. Read strictly, this misses the criterion. The owner accepts the earlier alert (D20).
- **H3 is adopted (D20).**
- **Targets:** still missed, with 78% of the ranges, 53% of the breakouts and 1.6 unlabelled alerts per labelled range.
- **Rejected impulses:** the 16 rejected in the second and third pass are not smaller than the 18 accepted ones (median 6.9 V against 5.8 V). They tend to have fewer bars (median 4 against 6), a larger share of one bar (58% against 44%) and a deeper pullback in the 12 bars after the impulse (32% against 9%). The groups overlap too much for a rule.

**What follows a breakout.** The owner values the impulse because it leaves a fast stretch ("vacuum") that price may run back through, and asked whether its strength matters. A throwaway Pine study measured this on 31 charts (15m and 1H, about 694,000 bars, 10,367 breakouts at K = 3, with H3). Each breakout is followed from its close, with a stop beyond the far Full edge. "Chance" is the hit rate of a driftless random walk with the same distances.

| Breakout | Target | Reached | Chance |
|---|---|---|---|
| against the impulse | halfway to the impulse's origin | 71.3% | 72.9% |
| against the impulse | the impulse's origin | 57.4% | 57.8% |
| with the impulse | the same distance as halfway | 63.1% | 63.7% |
| with the impulse | the same distance as the origin | 47.7% | 48.2% |

- Neither the size of the impulse nor its steadiness improves the result. After 16 and 64 bars the mean move in the breakout direction does not differ from zero against the impulse, nor with it.
- At K = 1.5 there are 2.4 times as many breakouts, with the same result. K stays at 3.0.
- A breakout alert therefore reports an event. It does not predict direction.

**Live review (D22).** On the first day in use, 2026-12-16, version 0.9.0 sent 25 alerts on 13 markets (15m). They belong to 17 ranges. The owner judged each one on a review page: 6 good, 11 bad. [The case file](../tests/cases/live-2026-12-16.md) lists them.

- **Reasons for "bad":** no clear range, an impulse that only corrects the move before it, an impulse that is too small, a single bar, or a slow move over hours. The owner looks for 3 to 4 strong bars in one direction and then a clear, longer range.
- **What separates the two groups:** the length of the range. All 6 good ranges have at least 16 joined bars at the breakout, 9 of the 11 bad ones have 6 to 11.
- **Rule:** ranges with fewer than 12 joined bars send no alert (8.2). It only filters alerts, so the engine and every golden master stay as they are.

| Measured | Without the rule | With the rule |
|---|---|---|
| Alerts of the 6 good ranges | 8 | 8 |
| Alerts of the 11 bad ranges | 17 | 2 |
| 18 labelled cases: ranges / breakouts | 14 of 18 / 8 of 15 | 14 of 18 / 8 of 15 |
| 18 labelled cases: unlabelled alerts | 29 | 22 |
| Breakouts on 125 charts (56,214 bars, the 18 labelled ones included; throwaway model) that end FAILED | 98 of 536 (18%) | 54 of 342 (16%) |

The 194 breakouts that the rule leaves out failed more often in this sample (44, or 23%). The larger count below doesn't confirm that.

Tested on the same verdicts and not adopted:

| Variant | Why not |
|---|---|
| a minimum impulse size of 4 V | drops two ranges that the owner rates as good |
| no impulse that corrects the move before it | drops a confirmed labelled case |
| a pullback of at most 45% of the impulse | drops a range that the owner rates as good and none of the bad ones |
| a minimum speed of the impulse | drops the lower zone that the owner drew by hand ([case 2](../tests/cases/gbpusd-15m-2026-12-14-lower-zone.md)) |
| waiting one more bar after the breakout | skips only 39 of 535 breakouts, and not the false one of that day |

- **Caution:** the rule was found on these verdicts, so they don't prove it. The alerts of the following days are the first independent check.
- **Case 9** asks for a range that widens when an excursion comes back. The next block tests this.

**Growing edges (D23).** In case 9 price closed below the range for about an hour and came back. The owner expects a new lower edge at that level. Tested rule: after at least 3 closes in a row more than tau * V_r outside, the active edge moves to the most extreme of them as soon as price closes inside again. The rule and the criteria were fixed before the first run. The numbers come from a throwaway model with the 12-bar rule, which counts one unlabelled alert more than the table above.

| Measured | Today | Growing edges |
|---|---|---|
| 18 labelled cases: ranges / breakouts | 14 of 18 / 8 of 15 | 13 of 18 / 7 of 15 |
| 18 labelled cases: unlabelled alerts | 23 | 27 |
| Live review: alerts of the 6 good ranges | 8 of 8 | 6 of 8 |
| Live review: alerts of the 11 bad ranges | 2 | 2 |
| Breakout alerts on 125 charts that end FAILED | 63 of 418 (15.1%) | 81 of 434 (18.7%) |
| N3 in Core mode: FAILED per 100 bars | 0.12 | 0.17 |

- **Not adopted.** The edge in case 9 moves to the right level, but the alert of case 9 stays, because price closes below the new edge as well. Growing after 1 or 2 closes keeps 5 of the 8 good alerts. The second boundary "Full" already draws the wider zone.
- **Count:** the 418 breakouts are all breakout alerts, including repeated ones of the same range. They are not comparable with the 342 in the first table of the live review.

**Pullback (D23).** The pullback of 8.5, measured on the same data:

| Breakout alerts | Pullback up to 50% | Above 50% |
|---|---|---|
| Live review: alerts of good ranges | 7 (14% to 48%) | 0 |
| Live review: alerts of bad ranges | 1 (case 17, 32%) | 1 (case 9, 54%) |
| Labelled breakouts with an alert | 10 (12% to 41%) | 0 |
| 125 charts: breakout alerts | 366 | 52 |
| of these, ending FAILED | 56 (15%) | 7 (13%) |
| of these, price moves as far as the opposite Core edge is away before it reaches that edge (within 100 bars) | 173 of 340 (51%) | 22 of 51 (43%) |

- **Reading:** a limit at 50% would remove the alert of case 9 and no good one, but that is one case, and the gap to the good ranges is small (48% against 54%). The difference between 51% and 43% is about one standard error. Case 17 shows the limits of the number: the owner sees too much pullback there too.
- **Decision:** the messages show the pullback, and no alert is filtered. A limit is judged again on the verdicts of 50 to 100 live alerts.

**After a failed breakout.** In the sample of the live review, price left the range on the other side first in 43 of 54 cases, where chance would give 36. To check this, a throwaway Pine study ran on the 20 charts of the failure rate above (407,089 bars, without the last 800 bars of each chart). The rules and the criteria were fixed before the first run.

- **Trade:** entry at the close of the failed bar, against the failed breakout. The stop is the extreme of the excursion, the target the other Core edge. If one bar touches both, the trade counts as lost.
- **Chance** is the hit rate of a driftless random walk with the same distances. The placebo trades use the same direction and distances in V, 97 to 397 bars later.
- **Criteria, all required:** at least 5 points and 2 standard errors above chance, 2 standard errors above the placebo trades, and at least 14 of 20 charts above chance.

| Ranges with at least 12 bars | Trades | Reached | Chance |
|---|---|---|---|
| target: the other Core edge (main test) | 660 | 67.3% | 67.2% |
| target: the other Full edge | 660 | 49.8% | 50.6% |
| target: as far as the stop | 658 | 49.1% | 50.0% |

- **No effect.** The main test misses every criterion: 0.1 points above chance (standard error 1.7), 0.5 points above the placebo trades (standard error 1.8), 11 of 20 charts above chance. The idea is dropped. Trades with or against the impulse, and shorter ranges, don't differ from chance either.
- **Failure rate by length:** 804 of 3,864 breakouts from ranges with at least 12 joined bars end FAILED, and 334 of 1,615 from shorter ones (21% each). The 12-bar rule therefore removes about 30% of the breakout alerts, but it doesn't lower the share of failed ones. What speaks for it is only the owner's judgement of the ranges.

**Version 1.0 on real charts (D25).** Both versions ran on the same 24 charts (15m; 21 currency pairs and 3 stock indices; 476,929 bars), with a throwaway model that matches the Pine engine bar by bar on all cases of 12.5.

| Measured | 0.9.3 | 1.0 |
|---|---|---|
| Ranges formed | 5,536 | 6,992 |
| Bars in a range | 30% | 48% |
| Breakouts, all ranges | 4,960 | 7,101 |
| of these, failed | 22.9% | 33.5% |
| Breakouts of ranges with at least 12 bars (these send an alert) | 3,528 | 5,311 |
| of these, failed | 23.2% | 33.9% |
| NEW RANGE and BREAKOUT messages per chart and day, 12-bar rule | 1.5 | 2.1 |
| the same with FAILED messages | 1.7 | 2.5 |
| Height of the Core in V_r: median / 99% of the ranges | 1.5 / 4.0 | 1.7 / 6.7 |

The 18 labelled cases, measured again in TradingView with the same tool for both versions:

| Measured | 0.9.3 | 1.0 |
|---|---|---|
| Ranges detected | 14 of 18 | 14 of 18 |
| Breakouts | 8 of 15 | 7 of 15 |
| Unlabelled alerts, default inputs | 23 | 37 |
| Unlabelled alerts with failed breakouts | 23 | 45 |

- **Labelled cases:** case 12 is found now, because of the 55% cancel. Case 2 is lost: an older range continues there, so the breakout alert on the labelled bar belongs to that range and doesn't count. [The case file](../tests/cases/calibration.md) has the results per case.
- **Why more fail:** mostly because a breakout now has 5 bars to fail. Within the first 3 bars, 24.1% fail, against 22.9% before. Bars 4 and 5 add the rest.
- **By kind (1.0):** strong bar 36.4%, impulse 38.5%, two bars 17.1%. Before: 25.4%, 27.2% and 9.1%.
- **Returned moves (3.8):** an edge moves in 33% of the ranges.
- **Reopening (4.5):** 216 ranges continue after a confirmed breakout, about one confirmed breakout in 22.
- **Core height:** 90% of the ranges are at most 3.6 V_r tall, the tallest is 14.0 V_r.
- **No prediction:** nothing here says which way price goes after a breakout. The study above ("What follows a breakout") still applies: a breakout reports an event.

**Fourth pass (D32).** After the release the owner asked for 10 of the 15 labelled breakouts; 1.0 finds 7. Two rules reached this on the 18 known cases. They were measured with the throwaway model, which gives the same result as TradingView on each of the 18 cases, for 0.9.3 and for 1.0:

| # | Change | Definition |
|---|---|---|
| H4 | Earlier start | When a range forms, its first bar moves back to the first candidate of the same impulse that lasted at least 2 bars before a restart. These bars join backwards by the acceptance zone of 3.4, and the Core and Full are updated as they join. Moves outside of up to 3 bars are skipped. |
| H5 | A fourth breakout clause (4.1), the three-bar move | Three closes in a row outward, together at least 2.0 V_r, the last one at least 2.0 V_r beyond the active edge; each bar passes the gap guard. |

| Measured | 1.0 | 1.0 with H4 and H5 |
|---|---|---|
| 18 labelled cases: ranges / breakouts | 14 of 18 / 7 of 15 | 15 of 18 / 10 of 15 |
| 18 labelled cases: unlabelled alerts, default inputs / with failed breakouts | 37 / 45 | 37 / 45 |
| 24 charts of 1.0: breakouts with an alert | 5,311 | 6,444 |
| of these, failed | 33.9% | 32.2% |
| NEW RANGE and BREAKOUT messages per chart and day, 12-bar rule | 2.12 | 2.45 |
| N2 (Core): events with an alert per 100 bars | 1.81 | 2.17 |

- **On the known cases:** cases 3, 8 and 12 are gained, the range of case 15 is lost. The reference day keeps its breakouts at #7 and #30.
- **Why a new test:** both rules were shaped on these 18 cases, so these numbers prove nothing (D21). Looser values found at most 11 of 15 and added up to 64% more messages.
- **Criteria, fixed before any new bars were looked at:** on the new confirmed cases alone, H4 and H5 together find at least one more labelled breakout than 1.0.0 and lose none, detect no fewer labelled ranges, and send no more unlabelled alerts in total (default inputs). Each rule is also measured alone. If neither changes any new case, the test counts as failed. No value is changed on the new cases.
- **Selection:** by a script, from 109 charts that had never been on a review page and are not among the 24 charts, without running the indicator on them:
  - The impulse has 3 to 6 bars and at least 5 median true ranges, its closes move in a nearly straight line (efficiency at least 0.75), and no single bar makes more than 60% of it.
  - At least 12 closes follow in a box no higher than 60% of the impulse and 6 units, with a pullback of at most 50%, and then a close clearly outside.
  - 20 cases, 4 per market class and at most 5 per timeframe.
- **Labels:** the review page shows the proposed impulse. The owner sets the range and the breakout bar without a proposal.

**Result of the fourth pass.** The owner confirmed 8 of the 20 new cases and rejected 12, all because the impulse is too weak. In all four passes, 29 of the 32 rejected cases have this reason. The set has 26 confirmed cases, 20 of them with a breakout. On the 8 new cases (5 with a breakout), 0.9.3 and 1.0.0 were measured in TradingView. The two rules were measured with the model, which matches TradingView on each new case for both versions:

| Measured | 0.9.3 | 1.0.0 | 1.0.0 with H4 and H5 | H4 alone | H5 alone |
|---|---|---|---|---|---|
| Ranges detected | 4 of 8 | 4 of 8 | 4 of 8 | 4 of 8 | 4 of 8 |
| Breakouts | 3 of 5 | 3 of 5 | 3 of 5 | 3 of 5 | 3 of 5 |
| Unlabelled alerts, default inputs | 21 | 22 | 25 | 22 | 25 |
| Unlabelled alerts with failed breakouts | 21 | 28 | 31 | 28 | 31 |

- **Verdict:** H4 changes no new case. H5 finds no breakout more and adds three unlabelled alerts in case 19. The first and the third criterion fail, so neither rule is adopted (D32). The gain on the 18 known cases came from fitting to them.
- **Misses of 1.0.0:** as in the third pass, mostly the range start. In cases 24 to 26 the range starts 5 to 11 bars late; in case 26 the breakout alert still comes on the labelled bar. In case 20 no range forms. [The case file](../tests/cases/calibration.md) has the results per case.
- **Blind rates:** no rule of 1.0 was fitted to these 8 cases. On them 1.0.0 detects half of the ranges and 3 of 5 breakouts, with 2.8 unlabelled alerts per case. Five breakouts are too few for a reliable share.
- **All 26 cases, 1.0.0:** 18 of 26 ranges (69%), 10 of 20 breakouts (50%), 2.3 unlabelled alerts per case (59 in total; 73 with failed breakouts).

**Fifth pass (D33 to D35).** The owner asked for at least 80% of the hand-drawn ranges; 1.0 finds 18 of 26. Six of the 8 misses are late starts: the range that forms starts 3 to 11 bars after the labelled one. A third rule came from two charts of daily use, on which a slow drift became a range:

| # | Change | Definition |
|---|---|---|
| H6 | Earlier start | Like H4 of the fourth pass, but the first candidate also counts if it lasted a single bar (3.10). |
| H5 | The three-bar move | As in the fourth pass. Tested only on top of H6. |
| W | Quiet exit | A quiet exit on either side looks for the next range, which forms only with an impulse of full strength behind it (4.4). |

| 26 known cases (model) | 1.0 | with H6 | with H6 and H5 |
|---|---|---|---|
| Ranges detected | 18 of 26 | 21 of 26 | 20 of 26 |
| Breakouts | 10 of 20 | 12 of 20 | 13 of 20 |
| Unlabelled alerts, default inputs | 59 | 56 | 61 |

- **Why a new test:** H6 was found after all 26 cases were known, so these numbers prove nothing (D21). It gains cases 3, 8, 24 and 26 and loses case 17, whose range then starts 3 bars early. W changes none of the 26 cases.
- **Criteria, fixed on 2026-12-21, before any new bars were fetched**, each on the new confirmed cases alone:
  - **H6** is adopted only if it detects at least 80% of the ranges and more than 1.0.0, loses no labelled breakout that 1.0.0 finds, and sends at most 10% more unlabelled alerts.
  - **H5** is adopted only on top of an adopted H6, if it finds at least one more breakout, loses none, and sends at most 10% more unlabelled alerts than H6 alone.
  - **W** is confirmed only if it loses no labelled range or breakout and sends no more unlabelled alerts.
  - **Impulse measures** that could separate confirmed from rejected cases count only with an AUC of at least 0.65 on the new cases alone.
  - With fewer than 8 confirmed cases, a second batch follows. No value is changed on the new cases.
- **Selection:** by the script of the fourth pass, with two more conditions: the impulse covers at least 40% of the visible height, and the median true range is at least 4 ticks. 25 cases, 5 per market class, every timeframe 3 to 6 times. No symbol was used in an earlier pass or is among the 24 charts.
- **Labels:** as in the fourth pass.

**Result of the fifth pass.** The owner confirmed 14 of the 25 new cases, 10 of them with a breakout, and rejected 11: five because the impulse is too weak, three because the breakout is unclear, two because there is no clear range, one without a reason. In all five passes 40 of 83 cases are confirmed, and 34 of the 43 rejected ones have an impulse that is too weak. On the 14 new cases:

| Measured | 1.0.0 | with H6 | with H6 and H5 | with W | 1.2.0 (H6 and W) |
|---|---|---|---|---|---|
| Ranges detected | 10 of 14 | 13 of 14 | 13 of 14 | 10 of 14 | 13 of 14 |
| Breakouts | 5 of 10 | 6 of 10 | 5 of 10 | 5 of 10 | 6 of 10 |
| Unlabelled alerts, default inputs | 34 | 36 | 37 | 34 | 36 |
| Unlabelled alerts with failed breakouts | 39 | 43 | 44 | 39 | 43 |

1.0.0 and 1.2.0 were measured in TradingView, the other columns with the throwaway model. The model gives the same result as TradingView on each of the 14 cases for both versions.

- **Verdict:** H6 meets every criterion and is adopted (D33). H5 loses the breakout of case 32 and finds none, so it stays out. W changes no new case and is confirmed (D35). The new cases show only that W does no harm; its use rests on the two charts it was made for.
- **All 40 cases in TradingView:**

| Measured | 1.0.0 | 1.2.0 |
|---|---|---|
| Ranges detected | 28 of 40 (70%) | 34 of 40 (85%) |
| Breakouts | 15 of 30 (50%) | 18 of 30 (60%) |
| Unlabelled alerts, default inputs | 93 | 92 |
| Unlabelled alerts with failed breakouts | 112 | 114 |

- **Targets:** the range target of 80% is met on the new cases and on all 40. The breakouts stay below their target, and there are 2.3 unlabelled alerts per case. 14 cases are few: the share of 13 in 14 has a wide margin.
- **Six ranges still missed:** in two cases no range forms after the impulse, in two an older range continues, and in two the range starts 3 bars early or 5 bars late. [The case file](../tests/cases/calibration.md) has the results per case.
- **Impulse measures:** the share of the visible height that the impulse covers separates the 14 confirmed cases from the 5 with a weak impulse (AUC 0.81, medians 0.55 and 0.44). The distance in units (0.37) and the height of the range (0.36) don't. A rule built on the first measure would need a further pass.

The 24 charts of 1.0 (476,929 bars), throwaway model:

| Measured | 1.0 | 1.2 |
|---|---|---|
| Ranges formed | 6,992 | 6,662 |
| Bars in a range | 48% | 48% |
| Breakouts, all ranges | 7,101 | 6,903 |
| of these, failed | 33.5% | 33.6% |
| Breakouts of ranges with at least 12 bars (these send an alert) | 5,311 | 5,600 |
| of these, failed | 33.9% | 34.2% |
| NEW RANGE and BREAKOUT messages per chart and day, 12-bar rule | 2.12 | 2.21 |
| Ranges whose box is larger than the breakout edges (3.9) | 49% | 11% |
| Height of the Core in V_r: median / 90% / 99% of the ranges | 1.7 / 3.6 / 6.7 | 1.8 / 3.8 / 7.0 |

- **More messages:** a range that starts earlier has more bars, so more ranges reach the 12 bars that an alert needs.
- **By kind (1.2):** strong bar 36.5% failed, impulse 38.7%, two bars 16.9%. Within the first 3 bars, 24.2% fail. Both are as in 1.0.
- **Mature ranges:** 35% of the ranges have 3 taps on both sides at some time, but only 24% of the breakouts come from a range that is mature on that bar (3.7).
- **Returned moves (3.8):** an edge moves in 34% of the ranges. The tallest Core is 14.0 V_r, as in 1.0.
- **Hour after the daily rollover at 17:00 New York (8.6):** 274 of 359 breakouts with an alert failed (76%; 1.0: 283 of 407, 70%). In the five hours after it 253 of 967 failed (26%), in the rest of the day 1,388 of 4,274 (32%).
- **Cost:** a slow, persistent swing that 1.0 held as one long range can end early with a quiet exit, and nothing forms after it (S16, 12.5).

## 13. Milestones

| Milestone | Scope | Exit criteria |
|---|---|---|
| M0 Probes | P1 to P8 | results recorded in CLAUDE.md; design changes made here first |
| M1 Units and impulses | TR, expanding V, cw, scan | the scan on every bar fires up at #7 to #11 and #13 and down at #32 to #37 and #47, nowhere else; called only on every third bar, it gives identical results on those bars; V equals an array median, including warm-up |
| M2 Forming | phases to FORMING, Core, zone, NOJOIN, candidate and forming boxes, shift code | 12.6.1 to 12.6.3; 12.6.9 to #31; S7; S16 |
| M3 Endings | record, gap guard, EXIT (removed in 1.0), pending, FAILED, CONFIRMED, LEFT with deferral, DISSOLVED, STALE; native alerts and markers | 12.6.4 to 12.6.7; 12.6.9 (#32 by impulse); S1 to S12, S14, S15, S17 to S19 (S3: no IMPULSE after LEFT); N1 to N3; T1 |
| M3a Taps | tap counts, tap envelope, Taps boundary, maturity label and alert, quiet continuation | 12.6.14; S20 to S22; N1 to N3 in Core and Taps mode; T1; the second calibration case on the real chart (11.1) |
| M4 Ledger | relevance, retention, export, renderer | 12.6.8; S11, S23 to S25; budget with 30 kept |
| M5 Overlap | links, bands, texts, re-entry alert | S13, S26; on the real chart, if a lower-zone range is found, r2 links to it with ov >= 0.3 |
| M6 Higher timeframes | validation, request sites with export, arrival, alerts, status table (early warning parked, D15) | P3, P8, T2, T7 |
| M7 Robustness | invariants, profiling | T3 to T6, T9; no invariant warning on 5 symbols × 3 timeframes |
| M8 Beta release | calibration (12.7), README, case file of the labelled cases | T8 and the reference day pass; the measured rates are published in the README, also where they miss the targets of 12.7 (D21); README covers inputs, alerts, usage, status and known limits |
| M9 Version 1.0 | the rules of the owner's trial version (3.8, 3.9, 4.5, 5 pending bars, 55% cancel, no EXIT phase), tap numbers, two new alert switches, both harness scripts, README and description | T8 and the runtime checks pass; the 18 labelled cases and 24 real charts are measured again, and the README names the rates, also where they miss the targets of 12.7 (D25) |
| Version 1.2 | the earlier start (3.10), the drawn zone from the second returned move (3.9), full strength after a quiet exit on both sides (4.4) | T8, the runtime checks and the reference day pass; the 40 labelled cases and 24 real charts are measured again, and the README names the rates |
| after 1.2 | more labelled cases from real use, with sideways stretches | 12.7 targets, including the sideways budget (D2) |

The exit criteria of M1 to M8 name the bars and events of their time. The current values are those of 12.5 and 12.6.

## 14. Risks and open questions

### 14.1 Risks

| Risk | Mitigation |
|---|---|
| Calibration rests on few cases: one digitised chart and 40 labelled cases. 18 of them were known when the rules of 1.0 were chosen, and 26 when the earlier start was (D33). Only the 14 cases of round 5 are a blind test of it (12.7) | the README names the measured rates (D21, D25); more labelled cases with sideways stretches; only K and M are inputs |
| The rules of 1.0 come from the owner's use of a trial version, not from a blind test. More breakouts are signalled, and a larger share of them fails (12.7) | measured rates in the README; failed breakouts send no message by default (D30) |
| A slow, wide grind pulls the edge along: each swing beyond the edge that comes back moves it (S4, 3.8) | none yet; in 24 markets the Core is at most 3.8 V_r tall in 90% of the ranges and at most 14.0 V_r (12.7) |
| Narrow margins: only M = 6 keeps all alert bars; #63 joins by 0.35 V; the breakout bar holds only for coverage shares of 0.15 to 0.40 | track in calibration; do not expose as inputs |
| The real V (about 102 px) is near the top of the robust Core span of 30 to 105 px (0.45 to 1.57 × 67); Full holds only to 74 px | Core is the default; check the reference at the real V on the real chart in every milestone from M2 on |
| Full mode reacts late at a higher V | Core is the default; documented |
| Sideways data still alerts: 1.0 to 2.6 events with an alert per 100 bars in the suites (Core, without the 12-bar rule) | rec; suites as ceilings; D1, D2, D22, D25, D36 |
| A slow drift stretches the Core (S9: 7.4 V tall) | migration bit and text; density floor; D3 |
| The earlier start can narrow the Core: bars taken back shift the coverage, and price then leaves a range that 1.1 would have kept (S16: 9 instead of 150 bars) | none yet; in 24 markets price is in a range for 48% of the bars, as with 1.0 (12.7) |
| The 100-bar median mixes sessions; gaps can still create impulses (the guard covers breakouts only) | measure in calibration |
| Requested slots show events one chart bar after the slot close | inherent to non-repainting; the early warning is parked (D15) |
| State export and other platform behaviour are unverified | P1 to P8 in M0; scalar fallback in P8 |
| Cost of three requested contexts | `calc_bars_count`; P7, T6 |
| Harness copy drift; unknown MCP tool set | verbatim markers; every test can be run by hand |

### 14.2 Open questions for the project owner

The decisions D1 to D36 and their status are listed under "Decisions" at the end of this document.

## Changes from review

- Blocker 1 (scan history): the engine builds the closes window c_t to c_{t-8} once per bar, and impulseScan takes no history. M1 now tests conditional calls, and M3 covers Full-mode #32 and S3 after LEFT.
- Blocker 2 (higher-timeframe ledger): the ledger (relevance, links, retention, expiry) moved into the engine. Its state is exported as an array, on the last slot bar only, and the chart side renders from it. The 5.1 claim is qualified, probe P8 and a scalar fallback were added, and range ids became start-time keys.
- Strong-bar false breakouts: added the range-record condition and the gap guard, plus seeded sideways suites N1 to N3 and a release metric. The 2.0 default was not adopted: it narrows the reference's robust V span from 30 to 105 px to 30 to 79 px, below the window's own median TR. 2.0 with rec remains an option (D1).
- Core collapse: the threshold is now relative to peak coverage, with a 1/8 density floor and the new case S16. r2's Core changes from #60 (154 to 361 at #65), and the drift policy goes to D3.
- Silent slow exits: LEFT is deferred while the exit leg is on impulse pace (S14).
- Ranges without an impulse: after a strong-bar breakout, the EXIT phase requires a U = V impulse within 8 bars (S15).
- Full mode: an excursion must also lie beyond the active edge; closes between the zone and the edge are NOJOIN (S18).
- Structureless forming: the forming test requires 2 midline crossings (S19), and the M sensitivity was rerun: still 6 only.
- Warm-up: V uses an expanding window of 20 to 100 bars, warm-up ends by counter, and the status table shows the remaining bars.
- Candidates are drawn by default and never alert. Rejected: keeping cancelled candidates by default. The premise is wrong: after the cancel bar, the live view and a reload are identical, and Bar Replay reproduces earlier views.
- Minor issues fixed:
  - forming alerts of requested slots name their link (from per-bar fields)
  - lastEvent and rendered are initialised to 0
  - colours come from inputs, and T6 checks the plot count
  - rendering happens only on a new state version, and P7 uses a measured budget
  - constants became harness parameters, 12.6.13 was regenerated (which supersedes the three reported slips), and T8 covers every row
  - T2, T3 and T4 were restated
  - 12.6.10 is illustrative, and M5 was restated
  - Bar Replay timing was corrected, T1 runs twice, and P1 records isrealtime and isconfirmed
  - LEFT counts M excursions in the last 2M bars, and a 600-bar age cap was added
  - the V floor is now 4 ticks, a Core must be 2 ticks tall, and T9 was added. Not adopted: "3 distinct closes", which would reject valid two-level zigzag ranges (S7, S8, S11, S13).
  - X tracks small extremes; V_r is defined from V_t and the TR sample after t-1; relevance starts the bar after the end is final
- Also changed:
  - every second or later consecutive close inside an old range is an acceptance event
  - 12.6.11 was rechecked under the new rules
  - the walk-through, cases, inputs, codes, budgets, probes and milestones were updated

## Changes after M3

The owner reviewed M3 on the live chart (2026-12-14). Three observations led to changes:

- **A missed range:** price left a range slowly in the direction of its impulse and then built a clear range, which the engine did not see because no new impulse fired. Change: the quiet continuation (4.4, D12, S20, S21).
- **An early breakout:** the Core had moved up inside a long range, so a pullback to the range's old bottom was signalled as a breakout while price was still inside the zone the owner had drawn. Change: the tap envelope as a third boundary variant (3.7, D13, S22).
- **Taps matter:** the owner reads a range by the turns at its edges. Change: taps are counted per side, shown and exported, and a range with enough taps on both sides is labelled mature (1.1, 3.7, 8.2).

Not adopted:

- **A hard minimum tap count for alerts:** it would suppress the confirmed reference breakout. It is available as an opt-in filter.
- **A volume profile (value area, point of control) as the range boundary:** on the second calibration case the 70% value area (by tick volume) was almost the same as the Core, so it did not reach the tested bottom edge either. A point-of-control line may follow later as a display option.
- **A change of the unit V:** the breakout bar in question was 1.4 times the strong-bar threshold; the boundary, not the unit, was the cause.
- **A volatility-expansion breakout test** (the mean true range of the last 4 bars at least twice that of the 20 to 50 bars before), parked. As a replacement for the strong-bar clause it moved the confirmed reference breakout from #30 to #37 at the real V, because the sell-off ran with bars of normal size. On six markets at 15m it added little to the impulse clause: about 10% more breakouts than the impulse clause alone, and 41% of the added ones failed. Follow-through after 8 bars was the same for every variant.

## Changes after M4

Before M5 the owner noted (2026-12-14) that a new range in old value is not the old range: its edges are often a little shifted, because the market sees fair value differently after some time. What matters is to see that the range existed before and that the market is likely to stop and consolidate there. Changes:

- The rule that ranges are never merged is stated with this reason (6.3).
- An optional alert on the first close inside an untested former range, off by default (6.1, 8.2, D14).

## Changes after M5

Before M6 the owner asked what higher timeframes add (2026-12-15). Their main use is context: a higher-timeframe range is a larger fair value zone where price is likely to stop, and a chart-timeframe range inside it or a breakout into it reads differently. Their alerts arrive only after the higher-timeframe bar has closed. The owner chose a slim M6 (D15): higher-timeframe ranges are drawn and send the same alerts as the chart timeframe, and a status table shows each slot. The early warning is parked.

## Changes in M7

The runtime checks of 3.6 were specified and run on 5 symbols and 9 timeframes. Three invariants were made precise:

- **I2:** "after FORMING" meant once the range leaves FORMING. A forming range's edges change on every joined bar.
- **I5:** V_r is not compared on bars that don't join, because it follows V on every bar (1.2).
- **Debug drawings dropped:** cancelled candidates and the six threshold step lines of debug mode were never built. The owner dropped them (2026-12-15); the invariant checks and the debug table cover their use. The state's debug tail stays as one reserved float.
- **I8:** a requested slot bar is applied on the first chart bar of the next slot bar. On GBPUSD 1H with a D slot, a gap of more than three months in the chart's history dropped the events of the D bar before the gap, although that bar held chart bars. The slot's own state was unaffected. I8 now requires a chart bar in the slot bar after it as well.

## Changes in M8

The calibration on labelled charts (12.7) led to two rule changes:

- **Candidate restart at 0.75 V instead of tau = 0.25 V** (3.2, D18). The threshold is now a constant of its own; tau keeps its other uses. Most labelled ranges were found too late or not at all, because a small new extreme inside the pause restarted the candidate.
- **Golden master:** in the reference case only the RESTART of #46 moves to #47. S8 forms two bars earlier. S16 uses the mirrored swing, and its old bars are the new case S27. The rates of N2 and N3 change.
- **Two-bar breakout** (4.1, D20). A third breakout clause covers moves that are spread over two bars. No existing case of 12.5 or 12.6 changes. S28 is new, the rates of N2 and N3 change, and in 12.6.13 the span of the coverage share ends at 0.35.

Not adopted: K = 3.3 (H2 in 12.7), and a lower K (12.7, "What follows a breakout").

The first release is a beta (D21). The release targets and the sideways measurement move to milestone M9.

## Changes in 0.9.1

The first day of live alerts led to two changes on the chart side (D22). The engine is the same as in 0.9.0.

- **Minimum range bars for alerts** (8.2, 9): ranges with fewer than 12 joined bars send no alert. Boxes and markers stay.
- **Message texts** (8.4): the market, the event and its direction come first, "with" or "against the impulse" replaces "continuation" and "reversal", and lengths replace clock times.
- **Input order:** a study keeps its saved inputs by position. The new input is therefore declared last and shown in the group "Alerts".

## Changes in 0.9.2

The alert messages for new ranges, mature ranges and breakouts name the pullback of the range (8.4, 8.5, D23). The change is on the chart side. The engine, the boxes, the markers, the inputs and the selection of alerts are the same as in 0.9.1.

## Changes in 0.9.3

Three days of live use led to a new display (D24). The change is on the chart side. The engine, the events, the alerts and their texts are the same as in 0.9.2.

- **Labels with tooltips** (10.6): a range's text stands in a label at its box, and the details are in the label's tooltip. Boxes have no text.
- **Past ranges as edge lines** (10.1): an ended range is filled over its own bars, and two lines carry its edges on to the right. "Bands" keeps the former look.
- **Compact view** (10.7): the default. Short labels, solid lines, strength by relevance, fewer markers (10.2), a short status table whose corner can be chosen (10.3), and a short status line.
- **Colours by breakout direction** (10.7): the default. "Timeframe" keeps the former colours.
- **Point of control** (10.8): a dashed line per range.
- **Former look:** View "Detailed", Colours "Timeframe", Past ranges "Bands" and "Show POC" off give the boxes of 0.9.2, with the texts in labels.
- **Input order:** the new inputs are declared last and shown in the group "Display".

## Changes in 1.0

Between 0.9.3 and 1.0 the owner used a trial version with more rules, next to the public one. Version 1.0 takes over its rules (D25). The engine changes, so every expected value of 12.5 and 12.6 was worked out again.

- **Next range right after a breakout** (4.2, D26): the phase EXIT is gone. Every breakout starts the next cycle at once.
- **A breakout is confirmed after 5 bars** instead of 3 (4.3, D26).
- **The cancel limit is 55%** instead of 50% (3.2, D26).
- **Returned moves** (3.8, D28): the second move outside on the same side that comes back moves the edge.
- **Reopening** (4.5, D29): a confirmed breakout that comes back soon and not from far continues the old range.
- **Drawn zone and taps** (3.7, 3.9, D27): the box includes the levels of short moves outside. Taps are counted at this box, after the turn, and numbered on the chart (10.9). The tap envelope and the boundary "Taps" work as before.
- **Alerts** (8.2, 8.6, D30): failed breakouts have their own switch, off by default. A second switch, also off, holds back breakout alerts in the first 6 hours of the trading day. "Range mature" is sent once per range.
- **Events:** REOPEN and MOVED are new, the phase code 5 is gone, and the state array carries the tap points (7.3, 11.3).
- **Harness:** two scripts instead of one, with checksums over every output of every bar (12.2). S29 to S34 are new cases.
- **Name** (D31): "Impulse Fair Value Range". The short title stays FVR.
- **Input order:** the three new inputs are declared last.

Tried in the trial version and left out of 1.0: alerts only on certain days by the shape of the day's profile, and a machine-readable alert format (D9).

## Changes after 1.0

- **Calibration** (12.7, D32): 8 more labelled cases, the first ones labelled after the rules of 1.0 were chosen. Two rules for more breakouts (H4, H5) were tested on them and dropped. No rule changes.

## Changes in 1.1

- The alerts can be sent as JSON (input "Alert format", 8.7, D9). The text alerts are unchanged.
- The JSON adds the day form, which is reported only in the JSON.
- No detection rule and no engine code changed (the engine section equals the copies in the harness). Version 1.1 keeps the rules of 1.0 (D25).

## Changes in 1.2

Three rules that were first built into the owner's trial version, after charts from daily use and round 5 of the labelled cases. The engine changes, so every expected value of 12.5 and 12.6 was worked out again.

- **Earlier start** (3.10, D33): the first bar of a range moves back to the first candidate of the same impulse. The range forms on the same bar as before, but it holds more bars, so the alerts of the 12-bar rule can come earlier.
- **Drawn zone** (3.9, D34): the box takes in a level outside only after two moves have reached it and come back. Failed breakouts count as such moves. Taps are measured at this box (3.7).
- **Quiet exits** (4.4, D35): the slot looks for the next range on both sides, and a range forms only with an impulse of full strength behind it.
- **Harness:** S35 to S38 are new cases. The first chart bar it needs is later (12.2).
- **Calibration** (12.7): 14 more labelled cases.
- Alerts, message formats and inputs are unchanged.

## Decisions

Status as of 2026-12-22. "Adopted" means the recommended default is in force and is revisited during calibration (12.7).

1. **D1 Strong-bar rule.** Adopted: 1.5 V_r plus the range record. The alternative, 2.0 V_r plus the record, halves choppy false breakouts (0.57 to 0.29 per 100 bars) but loses the #30 breakout for V > 79 px.
2. **D2 Sideways alert budget for release.** Adopted: at most 1 breakout alert per 100 unlabelled sideways bars on the labelled charts, and no increase on N1 to N3 beyond D12. The measurement on the labelled charts follows after the beta (D21).
3. **D3 Drift policy.** Adopted: the density floor only, with the migration flag. Alternatives for calibration: a Core height cap in V_r, or ending a range after 2M bars of migration.
4. **D4 Candidates drawn by default.** Adopted: on, faint and without alerts; cancelled candidates vanish.
5. **D5 Quiet endings.** Adopted: no alert, marker only.
6. **D6 Relevance horizon and kept ranges.** Adopted: 500 slot bars and 10 per slot.
7. **D7 Default slots.** Adopted: chart only, with 1H and 4H available as presets.
8. **D8 Offline model in the repository.** Decided: no. All tests run in Pine, through the harness (12.2) and Bar Replay.
9. **D9 Alert format.** Adopted: plain text in 1.0. Decided by the owner (2026-12-21): version 1.1 adds a JSON format as an input, "Alert format" (Text by default), so that a bot can read the alerts (8.7). The text messages stay byte for byte as in 1.0, and no detection rule changes.
10. **D10 Reference data.** Decided:
    - #30 is confirmed as the expected Core breakout.
    - The bar times are recorded in the reference case file (11.1), and more than 120 bars before #1 are available on the chart.
    - The real V is about 102 px. The harness keeps V fixed at 67 px.
    - Since M3a the lower zone is a range on the real chart. It breaks out at #7 (at #8 before the two-bar clause, D20), not at #6, so 12.6.10 stays illustrative (reference case file).
11. **D11 Labelled cases.** Decided: candidate cases are proposed from TradingView charts and confirmed or corrected by the project owner. 20 to 30 cases across markets and timeframes, including sideways stretches, are needed before version 1.0 (D21). 40 cases are confirmed so far, without sideways stretches; 22 of them were labelled after version 1.0 (12.7). The 17 verdicts of the live review (12.7) are a separate set, because they judge ranges that the indicator had proposed.
12. **D12 Quiet continuation.** Adopted after the owner's review of M3: a range that ends LEFT on the side of its impulse keeps the cycle alive (4.4). It closes a detection gap on the real chart and raises the suite rates slightly: breakouts from 0.47 to 0.48 (N2) and from 0.58 to 0.61 (N3) per 100 bars, failed breakouts from 0.18 to 0.19 (N2). The new rates became the ceilings of 12.5. D18 and D20 later added exceptions. Since 1.2 a quiet exit on either side keeps the cycle alive, but only an impulse of full strength starts a range (D35).
13. **D13 Taps.** Adopted after the owner's review of M3:
    - Taps are counted per side and shown; the number of taps for a mature range is an input (default 3 per side).
    - The tap envelope is a third boundary variant. Core stays the default.
    - Tap counts change no engine rule. Maturity can filter the breakout alerts, and that filter is off by default.
14. **D14 Re-entry alert.** Adopted after the owner's note before M5: the first close inside an untested former range can send an alert, off by default (6.1).
15. **D15 Slim M6.** Decided by the owner before M6: slots, request sites, arrival, alerts and the status table; the early warning (7.5) is parked.
16. **D16 Slim calibration first.** Decided by the owner before M8 (2026-12-15): 10 labelled cases, 2 per market class, reviewed on a review page; the set grows to at least 20 cases if a target is missed or met narrowly (12.7).
17. **D17 Second pass with fixed hypotheses.** Decided by the owner (2026-12-15): the strict detection metric stays, 14 new cases are labelled, and two changes (restart threshold 0.75 V, K = 3.3) are judged on them by criteria set in advance (12.7).
18. **D18 Candidate restart at 0.75 V.** Decided by the owner after the second pass (2026-12-15): the restart threshold is adopted, K stays at 3.0. The N3 breakouts may rise from 0.61 to 0.64 per 100 bars in Core mode and from 0.62 to 0.64 in Taps mode, as an exception to D12. No FAILED rate rises.
19. **D19 Third pass with one hypothesis.** Decided by the owner (2026-12-15): 14 new cases are labelled, and the two-bar breakout clause H3 is judged on them by criteria set in advance (12.7). If H3 is adopted, the suite rates may rise to its trial values, as an exception to D12.
20. **D20 Two-bar breakout.** Decided by the owner after the third pass (2026-12-16): the two-bar clause is adopted (4.1). The owner accepts that the range in the lower zone of the reference case now breaks out one bar earlier. The suite rates rise to the trial values of 12.7.
21. **D21 Beta before the targets are met.** Decided by the owner (2026-12-16): the first release is a beta, although the targets of 12.7 are missed. Its version is 0.9.0. More rules tuned on the same 18 cases would fit those cases, not the market. The README names the measured rates. The targets apply to version 1.0. Labelled sideways stretches (D2) and more cases follow after the beta, from real use.
22. **D22 Minimum length for alerts, new message texts.** Decided by the owner after the first day of live alerts (2026-12-16): ranges with fewer than 12 joined bars send no alert, and the messages follow 8.4. The number is an input. This is version 0.9.1.
23. **D23 Pullback in the messages, no growing edges.** Decided by the owner (2026-12-17): the messages show how much of the impulse the range has given back (8.5). Edges that grow after an excursion are tested and not adopted (12.7). A filter on the pullback is open until 50 to 100 live alerts have a verdict. This is version 0.9.2.
24. **D24 New display.** Decided by the owner after three days of live use (2026-12-19): labels with tooltips, edge lines for past ranges, a compact view and colours by breakout direction as the defaults, and a POC line per range (10.1, 10.6 to 10.8). A chart with several ranges was too full to read, and dashed and dotted borders needed an explanation. No rule of the engine changes. This is version 0.9.3.
25. **D25 Content of version 1.0.** Decided by the owner (2026-12-20): version 1.0 has the rules of the trial version that the owner has been using. The targets of 12.7 and the old ceilings of 12.5 are missed, and the owner accepts this as an exception to D2, D12, D20 and D21. The README and the TradingView description name the measured rates, also where they are worse than those of 0.9.3.
26. **D26 Faster restart, longer wait.** Decided by the owner during the trial: no EXIT phase after a breakout, 5 pending bars instead of 3, cancel at 55% instead of 50%. The reasons are missed ranges right after a breakout, breakouts that came back on the fourth or fifth bar, and a labelled range cancelled at 51%.
27. **D27 Drawn zone and tap numbers.** Decided by the owner during the trial: the box includes the levels of moves outside with at most 3 closes. Taps are counted at the box, only after the turn, and stand as numbers on the chart. The edges for breakouts and alerts are not affected. Since 1.2 a level counts from the second returned move on (D34).
28. **D28 Returned moves.** Decided by the owner during the trial: the second move outside on one side that comes back moves the edge to the level that two moves have reached. Failed breakouts count.
29. **D29 Reopening.** Decided by the owner during the trial: a confirmed breakout that comes back within 24 bars, from at most 2 V_r away and with two closes inside, continues the old range.
30. **D30 Fewer messages by default.** Decided by the owner during the trial and for 1.0: failed breakouts are not sent unless their switch is on. The switch for the first 6 hours of the trading day is off by default, because it suits forex traders who don't want messages at night, not everyone.
31. **D31 Name.** Decided by the owner (2026-12-20): "Impulse Fair Value Range" on TradingView, short title FVR. "Fair Value Range" alone is close to names of other scripts.
32. **D32 Fourth pass.** Decided by the owner (2026-12-20): two rules that find 10 of the 15 labelled breakouts on the known cases (H4, H5 in 12.7) are first tested on new cases, by criteria fixed in advance. On the 8 confirmed new cases they find no breakout more and send more alerts, so neither is adopted. Version 1.0.0 stays as it is.
33. **D33 Earlier start.** Decided by the owner (2026-12-22): when a range forms, its first bar moves back to the first candidate of the same impulse (3.10). The rule met all criteria that were fixed before round 5 (12.7). The three-bar breakout (H5) failed there again and stays out.
34. **D34 Drawn zone from the second returned move.** Decided by the owner (2026-12-21): a single short move outside, or a single failed breakout, no longer moves the box. The box changes when a second move on the same side has come back (3.9). It draws and counts taps only; no alert changes, except those that depend on maturity.
35. **D35 Full strength after a quiet exit.** Decided by the owner (2026-12-21), after two charts from daily use: a quiet exit on either side can start the next range, but only if an impulse of full strength stands behind it (4.4). On the cases of round 5 the rule changes nothing.
36. **D36 Suite ceilings of 1.2.** Decided by the owner (2026-12-22): the rates of 1.2 in 12.5 are the new ceilings. On N2 they exceed those of 1.0 for breakouts (0.76 against 0.72 per 100 bars in Core mode, 0.68 against 0.64 in Taps mode), failures (0.48 against 0.43 in Core mode) and events with an alert (1.84 against 1.81 in Core mode, 1.66 against 1.64 in Taps mode). On N3 they exceed them for quiet exits (0.22 against 0.20 in Core mode, 0.21 against 0.20 in Taps mode). The breakouts, failures and alerts of N1 and N3 fall. Reason: the increase is small, and 1.2 finds clearly more of the labelled ranges (12.7).
