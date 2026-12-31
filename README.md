# Impulse Fair Value Range

A free, open-source TradingView indicator that finds **fair value ranges**. A fair value range is the zone where price moves sideways after an unusually strong rise or fall.

> **Status:** version 1.5.0. It adds two things to the display. A star marks ranges after a large impulse that are flat, gave back little and have several taps on both sides; the alert messages show it too. And an optional trade plan draws an entry, a stop and a target after a confirmed breakout. The rules, and which alerts are sent, are those of 1.3.1. On 24 charts (15 minutes), the indicator draws about a third fewer ranges than 1.2.0 and, with the default inputs, sends about a third as many alerts for new ranges and breakouts. It still misses many breakouts, and about one breakout in three fails. Read [Known limits](#known-limits) before you rely on its alerts.

The indicator detects ranges, counts their taps, draws the current range and past ranges, marks a new range that forms inside an old one, and sends alerts when a range forms or breaks out. It does this for up to three timeframes in one chart: the chart's own and up to two higher ones.

## Idea

After a strong impulse move, a market often pauses and trades sideways in a range before its next move. The indicator:

- **Detects impulse moves** that are unusual for the instrument. Each move is measured against the instrument's own volatility, so the indicator works on any market: forex, indices, commodities, crypto or stocks.
- **Draws the range** that forms after the impulse. A faint outline appears as soon as a pause starts. A solid box replaces it once the pause qualifies as a range: price has turned at least twice at one edge and once at the other, and the range has given back at most 40% of the impulse. The box updates on every closed bar.
- **Offers three kinds of range edges:**
  - **Core** (default): the dense zone where most candle bodies trade. Single wicks may stick out.
  - **Taps:** the widest zone the Core has covered, moved out to levels where price has turned twice.
  - **Full:** the highest high to the lowest low.
- **Corrects the edges when price shows they are wrong.** If price leaves the range on the same side twice and comes back both times, the edge moves out to the level that both moves have reached.
- **Checks where the impulse comes from.** By default you only get alerts for ranges whose impulse started from a quiet phase, not in the middle of a move that was already running. The other ranges are drawn too, just without alerts (see [Alerts](#alerts)).
- **Continues a range that isn't over.** If price comes back soon after a confirmed breakout, and the breakout didn't go far, the old range goes on. You don't get a second range next to it.
- **Counts taps.** A tap is a test of the top or bottom of the range that price turned away from. Each tap has its number on the chart. The counts show how well a range is established (see [Taps](#taps)).
- **Finds the next range after a slow exit.** If price drifts out of a range without a breakout, the next pause can become a new range, but only if the move before it was as strong as an impulse. A weak drift doesn't count.
- **Shows past ranges.** The edges of a past range run on to the right as two lines until price has closed clearly beyond it on both sides; then they end at that bar. The last past range and the nearest ones above and below price always run on, so you can see which zones price could reach next. A range disappears once price hasn't traded in it for a long time. Its colour shows whether price left it upwards or downwards. Ranges that price hasn't revisited yet are drawn strong, and the range price is in right now is drawn strongest.
- **Shows the point of control (POC)** of every range: the price at which most volume traded among exactly the bars of that range.
- **Marks overlaps.** When price returns to an older range and forms a new one inside it, the overlap is shown as a band and named in the alert. The new range keeps its own edges: they are often a little shifted, because the market's fair value has moved since then. The link shows that this zone has stopped price before.
- **Shows up to three timeframes in one chart.** Example: 15m ranges with the 1H and 4H ranges on top. Each timeframe has its own colour for the range that is forming, and the labels name the timeframe. Each higher timeframe is calculated on its own bars, so its ranges are the same as on a chart of that timeframe. A status table shows what each timeframe is doing.
- **Marks setups.** A star shows ranges with one particular picture: a large impulse, a small pullback, a flat range and at least three taps on each side. It helps you find such ranges at a glance, on the chart and in the alerts (see [Setups and trade plan](#setups-and-trade-plan)).
- **Can draw a trade plan** (optional): entry, stop and target after a confirmed breakout, similar to TradingView's position tools.
- **Keeps the chart readable.** A range has a short label, and its details appear when you hover over the label. A detailed view with full texts and all markers is one input away.
- **Never repaints.** Every decision is taken on a closed bar and never looks ahead. Two things on the chart can still change, always on a closed bar and always because of what price did next: the edges and tap numbers of the current range, and the end of a range that continues after a breakout (see [What can change](#what-can-change)).

## Alerts

One TradingView alert with the condition "Any alert() function call" covers every alert type. Alerts are sent when the bar closes.

By default you get two kinds of alerts, new ranges and breakouts, and only for ranges whose impulse started from a quiet phase (see "Impulse filter" below). The other kinds can be switched on.

**Alert format:** the input "Alert format" chooses the message. Text, the default, sends the messages described here. JSON sends one machine-readable document per alert, for a webhook: in TradingView's alert settings, set "Alert format" to JSON and send the alert to your own address with the webhook option. The document holds every event of a range, including the ones the text format leaves out; each event says in "alert" whether the text format would send it. The fields are described in [docs/concept.md](docs/concept.md) §8.7.

**Only ranges with at least 12 bars send alerts.** Shorter ranges are still drawn, with their markers. You can change the number with the input "Minimum range bars for alerts".

Each message starts with the market, the timeframe and what happened. Then come the length of the range in bars, the pullback, the edges of the range and the closing price. `taps 3/2` means three taps at the top and two at the bottom. Examples (illustrative values):

- **New range:** a range after an impulse has reached 12 bars, with at least two taps at one edge and one at the other. You get it once per range. If it forms inside an older range, the message says how much of the smaller range lies in the overlap.
  `EURUSD 15m: NEW RANGE after an UP impulse | 12 bars | pullback 22% | Core 1.10250 - 1.10380 | taps 2/1`
  `EURUSD 15m: NEW RANGE after a DOWN impulse | 12 bars | pullback 35% | Core 1.10240 - 1.10330 | taps 1/2 | overlaps a former range (70%)`
- **Breakout:** price closes outside a range with a strong move. "With the impulse" means that price goes on in the direction of the impulse that built the range, "against the impulse" means that it turns back. The last part says what decided the breakout: one strong bar, two bars that only together make a strong move, or a new impulse. The alert reports a breakout; it does not predict how far price will go.
  `EURUSD 15m: BREAKOUT DOWN, against the impulse | range of 16 bars | pullback 22% | Core 1.10250 - 1.10370 | close 1.10220 | taps 3/2 | strong bar`
- **Failed breakout** (optional, off by default): price closes back inside the range within five bars of a breakout. About one breakout in three fails, so this adds many messages. The chart marks failed breakouts in any case.
  `EURUSD 15m: BREAKOUT DOWN FAILED, price is back inside | Core 1.10250 - 1.10370 | close 1.10290`
- **Range mature** (optional, off by default): a range has reached the chosen number of taps on each side. You get it once per range.
  `EURUSD 15m: RANGE MATURE | 24 bars | pullback 22% | Core 1.10250 - 1.10370 | taps 3/3`
- **Price in former range** (optional, off by default): price closes inside a past range for the first time since that range ended. Such a range is where price often stops and trades sideways again.
  `EURUSD 15m: PRICE IN FORMER RANGE | Core 1.10250 - 1.10370 | range of 21 bars, ended 5 hours ago | close 1.10300 | taps 3/2`

**Star:** a star after the timeframe marks a setup (see [Setups and trade plan](#setups-and-trade-plan)): ★ on a breakout with the impulse, ☆ on a new or mature range that already has everything but the breakout. The star changes only the text. No alert is added or held back because of it. In the JSON format, the field "setup" says the same.
  `EURUSD 15m: ★ BREAKOUT UP, with the impulse | range of 41 bars | pullback 13% | Core 1.10250 - 1.10370 | close 1.10420 | taps 4/4 | strong bar`

**Pullback:** this is how much of the impulse the range has given back. At 0% the far edge of the range lies at the end of the impulse, at 50% it has come back half of the way, and at 100% all of it. A range only forms if it has given back at most 40%, measured at the edge of its Core. The number in a message can be higher, because the range can grow later. And if price has closed clearly beyond the far edge at least three times and then comes back, the most extreme of these closes counts instead of the edge. If a higher timeframe's range began before the first bar of the chart, the message leaves the pullback out.

**Impulse filter:** this input decides which ranges send alerts, judged by the impulse that led into the range.

- **Quiet start:** the impulse has to come out of a quiet phase. In the ten bars before it, either the bars were on average no larger than in the hundred bars before, or the closes stayed in a zone at most 60% as tall as the impulse.
- **Full strength:** the impulse has to be at least as large as the indicator asks of a move of its length. After a breakout, a range can also form on a smaller move.
- **Both** (default since version 1.3.1): both conditions have to be met.
- **Off:** every range can send alerts.

The filter only mutes alerts, of all kinds. It changes no range, no box and no marker, and the tooltip of a muted range says why it is muted. On 24 charts, the default holds back about half of the alerts for new ranges and breakouts, and "Quiet start" a bit more than a third. In a blind test, the project owner judged the impulses behind 81 alerts. Scaled up to all alerts, about 54% follow a strong impulse, with "Quiet start" about 71% and with the default about 81%. The price is that the default also holds back about a quarter of the alerts that follow a strong impulse. This is a small sample and one person's eye, not a measure of success: breakouts fail about as often with the filter as without it (34% and 33%).

If the indicator was on your chart before version 1.3.1, check "Impulse filter" in its settings: it can still have your old setting. For the new default, set it to Both. Then delete your alert and create it again, because an alert keeps the settings it was created with.

**Quiet hours:** with "Breakout alerts: not in the first 6 hours" switched on, no breakout alerts are sent in the first 6 hours of the trading day, counted from 17:00 New York time. On the test charts, most breakouts in the first of these hours failed, but in the other five hours fewer than in the rest of the day (see [Known limits](#known-limits)). It works on charts up to 1H. Markers and drawings stay.

**Higher timeframes:** every timeframe that is switched on sends the same alerts, with its own name, such as `EURUSD 1H: BREAKOUT UP`. A higher timeframe's alert arrives at the start of the first chart bar after its own bar has closed. If several timeframes have an event at the same moment, they come in one alert, one line each.

A range that continues after a breakout isn't announced again as a new range.

A range can also end quietly, without an alert: price leaves it slowly, the range thins out, or it gets too old. Such a range is drawn grey afterwards. In the detailed view a small circle marks that bar.

## Taps

A tap is a turn at an edge of the range's box: the closing price visits the top or bottom quarter of the box, and then comes back to the middle or beyond. Taps therefore count how often price went to an edge and turned, not how many bars it spent there.

- **Numbers on the chart:** every tap has its number at the bar where price turned, above the bar for the top and below it for the bottom. Hover over a number to see the price and the time.
- **When a tap counts:** only after the turn. While price is still at the edge, there is no number yet. If price leaves the range on the other side, the visit counts as a tap too. A visit that ends in a breakout on its own side doesn't.
- **Counts:** the range's label and the alerts show the taps as top/bottom, for example `taps 3/2`.
- **Recount:** if the box of the current range grows, all taps are counted again at the new box. Numbers can then move or disappear.
- **Needed for a range:** a pause becomes a range only with at least two taps at one edge and one at the other, measured at its Core. The alert for a new range also waits until the box shows these taps.
- **Mature range:** a range with at least three taps on each side is labelled "mature". You can change the number, get an alert when a range becomes mature, and limit breakout alerts to mature ranges.
- **Taps boundary:** with Boundaries set to Taps, the range's edges never move inward. An edge moves outward when the Core grows, or when price has turned twice at about the same level beyond the edge. A breakout is then signalled only beyond every edge the range has tested. Compared with Core, the breakout alert can come later, and a dip back to an old edge is not a breakout.

## Setups and trade plan

**Setup mark:** a range gets a star if all of these are true:

- The impulse before it was at least 8 units tall. A unit is about the size of a typical bar of that range.
- The range has given back at most 25% of the impulse.
- The range is at most a quarter as tall as the impulse.
- Price has turned at least three times at each edge.

While the range is forming, its label starts with an empty star: ☆. If price then breaks out in the direction of the impulse, the star is filled (★) and so is the label, in the colour of the breakout. After a breakout against the impulse there is no star. The tooltip shows the size of the impulse, the pullback and the height. You can switch the mark off with "Mark setups".

A star helps you find this picture. It doesn't mean that the breakout is more likely to run (see [Known limits](#known-limits)).

**Trade plan:** switch on "Trade plan after a breakout" to see an entry, a stop and a target for the last confirmed breakout of each timeframe. The prices follow a fixed rule:

- **Entry:** the closing price of the bar that confirms the breakout. That is five bars after the breakout and its alert, because only then it's clear that price didn't close back inside.
- **Stop (SL):** the far edge of the range's box.
- **Target (TP):** the near edge of the nearest past range in the direction of the breakout, if it's at least as far away as the stop. If there is none, the target is as far away as the stop (1 : 1). Only the past ranges that the indicator keeps count.

The chart shows one box from the entry to the target and one from the entry to the stop, with the three prices and the ratio of target to stop. The tooltip explains where each price comes from. Once a bar touches the stop or the target, the plan is finished: it gets fainter, says only "TP reached" or "SL reached", and disappears after 100 more bars. If one bar touches both, the stop counts. Only breakouts that pass your alert settings, such as the impulse filter and the minimum of 12 bars, get a plan. The alerts don't contain it.

The plan is a measuring aid, not a recommendation. Over many breakouts, this rule made neither a profit nor a loss before costs (see [Known limits](#known-limits)).

## What can change

The indicator never uses future prices and never changes a decision that a closed bar has made. A range is a living thing, though, and the drawing follows it:

- **The current range** is updated on every closed bar: its edges, its box and its tap numbers.
- **The box can be larger than the breakout edges.** One move outside that comes back changes nothing. After the second one on the same side, the box grows to the level that both have reached. A move counts if it had at most three closes outside, or if it was a breakout that came back. A dotted outline then shows the edges that count for breakouts and alerts. The input "Enlarged zone" switches this off.
- **An edge can move.** The edges for breakouts and alerts follow the same principle: after the second move outside on the same side that comes back, the edge moves to the level that both have reached. Failed breakouts count, and so do longer moves. Moves from before the bar on which the range was recognised don't.
- **A finished range can continue.** If price closes inside the range twice in a row, at most 24 bars after the breakout bar, and never closed further than 2 units beyond the edge, the breakout is taken back and the range goes on. A unit is about the size of a typical bar of that range. A newer range that has formed outside in the meantime disappears. No alert is sent for this.

Alerts that were sent are not taken back. The triangle of a breakout stays on the chart even if the range continues.

## Usage

1. Add the indicator to your chart from its [TradingView page](https://www.tradingview.com/script/2qCZb5fZ/). Or, to change the code yourself, open the Pine Editor in TradingView, paste the contents of [src/fair_value_range.pine](src/fair_value_range.pine) into a new indicator and click "Add to chart".
2. To get alerts, create one alert on the indicator with the condition "Any alert() function call".
3. An alert keeps the script version and the inputs it was created with. After you update the script or change an input, delete the alert and create it again.

**On the chart** (compact view, the default):

- **Candidate:** a dotted outline while the bars after an impulse are tested as a range. The test is repeated on every bar until the pause has enough bars and taps and a small enough pullback, or until price goes back too far. A small new high or low in the direction of the impulse belongs to the pause. A clear one shows that the impulse is still running, and the outline starts again. When the range then forms, its box also takes in the earlier bars of the same pause that fit into it, so it can start further left than the outline.
- **Forming range:** a solid box in its timeframe's colour, with a short label such as "14 bars · taps 3/2". "· mature" means the range has enough taps on each side. A dotted outline inside the box shows the breakout edges if the box is larger.
- **Label and tooltip:** hover over a range's label to see its details: its state, its length and the direction of the impulse before it, its edges, its drawn zone if that is larger, its taps, its POC, and whether price has come back to it. If the impulse filter mutes the range's alerts, the tooltip says so and gives the reason. For a forming range the tooltip also says if its value zone is drifting ("Migrating up" or "Migrating down") and which past range it overlaps.
- **Unconfirmed breakout:** the box turns dashed, freezes and takes the colour of the breakout's direction. Its label reads "breakout up?" or "breakout down?". The breakout is confirmed five bars later, or fails if price closes back inside before that.
- **Past ranges:** a past range is filled over its own bars, and its top and bottom edge run on to the right as two lines, with a very light fill between them.
  - **Colour:** green if price left the range upwards, red if it left downwards, grey if the range ended without a breakout.
  - **Strong lines:** price hasn't come back into the range since it ended.
  - **Faint lines:** price has closed inside it again.
  - **Lines of medium strength:** price has come back to the range or closed beyond both of its edges, but it is one of the zones around price: the last past range, the nearest one above price, the nearest one below, or the last one that price is in. These always run on to the right. They show where earlier ranges lie, not that price will turn there. To hide the used-up ones again, switch "Zones around price" off.
  - **Thick lines and a stronger fill:** price is in the range right now, or a new range is forming inside it.
  - **No lines, only a faint box:** price has closed clearly beyond both edges, and the range is none of the zones around price. It is used up.
- **POC:** a dashed line across the range's own bars marks its point of control, the price at which most volume traded among exactly these bars. On a chart without volume it is the price at which most bars traded.
- **Range in old value:** when a forming range overlaps a past range by at least 30% of the smaller one, a filled band marks the overlap, the tooltip names the past range, and the past range gets thick lines while the new range forms. A range links to at most two past ranges. The band stays after the new range has ended.
- **Timeframes:** with more than one timeframe switched on, every label starts with its timeframe, such as "1H · 20 bars", and each timeframe puts its labels at another corner of the box. A higher timeframe's boxes are placed by time, so they line up with that timeframe's bars.
- **Status table:** one row per timeframe that is switched on, with its state (warm-up, idle, impulse, candidate or forming) and the edges and bar count of its current range ("breakout pending" while a breakout is unconfirmed). A higher timeframe's row describes its last closed bar. A timeframe that can't be used shows "disabled" and the reason: it is lower than the chart's timeframe, it repeats another timeframe, its bars don't end where chart bars end, or the chart type isn't standard candles or bars.
- **Markers:** a triangle for a breakout, green upwards and red downwards, an x for a failed breakout, and a small number for each tap. With "Alert: price in former range" switched on, a flag marks the bar on which price first returns into a past range.

**Detailed view:** set "View" to "Detailed" to see more on the chart itself.

- **Labels:** full texts, such as "15m forming, 14 bars, taps 3/2, mature, migrating up, in old value".
- **Past ranges:** the line style shows the state. Solid: price hasn't come back. Dashed: price has closed inside it again. Dotted: price has closed clearly beyond both edges. The lines end at that bar, unless the range is one of the zones around price.
- **Overlap band:** dotted, with a text that names the past range.
- **Markers:** also a diamond when a range forms, a circle for a quiet end, the flag for a return into a past range, and a small dot on the bar on which price reaches the top or bottom quarter of the range.
- **Status table:** with a header and each timeframe's last event.

**Inputs:**

| Input | Default | Meaning |
|---|---|---|
| Boundaries | Core | The edges used for the breakout test and the alerts. The box starts from them, too. Core: the zone where most candle bodies of the range lie. Taps: the widest zone the Core has covered, moved out to levels where price has turned twice. Full: from the lowest low to the highest high. |
| Impulse size (K) | 3.0 | How strong a move must be to count as an impulse, in units of the instrument's typical bar range. |
| Minimum range bars (M) | 6 | How many sideways bars a range needs before it can form. It also needs two taps at one edge and one at the other, and a pullback of at most 40% of the impulse. Its Core must be at least two ticks tall, which matters only on markets with a coarse price step. |
| Timeframe 1 | on, Chart, blue | The first timeframe, its colour and whether it is shown. "Chart" follows the chart's timeframe. |
| Timeframe 2 | off, 1H, orange | A second timeframe. It must be higher than the chart's timeframe. |
| Timeframe 3 | off, 4H, purple | A third timeframe. It must be higher than the chart's timeframe and differ from the others. |
| Ranges kept per timeframe | 10 | How many past ranges stay on the chart (up to 30). When there are more, consumed ranges are removed first, then tested ones, then untested ones, the oldest first in each group. |
| Relevance horizon (bars) | 500 | A past range disappears after this many bars of its own timeframe without price trading in it. |
| Alert: range forming / breakout | on / on | Which alerts are sent. Failed breakouts have their own switch. |
| Alert format | Text | Text: the messages described under Alerts. JSON: one machine-readable document per alert, for a webhook. |
| Impulse filter | Both | Which ranges send alerts, judged by their impulse. Quiet start: the impulse comes out of a quiet phase. Full strength: the impulse is at least as large as the indicator asks of a move of its length. Both: both conditions. Off: every range. Ranges and markers stay the same. |
| Alert: failed breakout | off | Also sends an alert when a breakout fails. Needs "Alert: breakout". |
| Breakout alerts: not in the first 6 hours | off | Sends no breakout and failed-breakout alerts in the first 6 hours of the trading day, counted from 17:00 New York time. Works on charts up to 1H. |
| Alert: price in former range | off | Sends an alert when price first closes inside a past range that it had not come back to since the range ended. |
| Minimum range bars for alerts | 12 | A range sends alerts only once it has this many bars. Shorter ranges are drawn, but stay silent. |
| Show candidates | on | Draws the dotted candidate outline. |
| Second boundary | None | Also outlines another pair of edges (Core, Taps or Full) of the current range and of past ranges. |
| Show status table | on | Shows the status table. |
| Show taps | on | Shows the tap numbers on the chart, and the tap counts in the range's label and in the alerts. The alert for a mature range always names them. |
| Taps for a mature range | 3 | How many taps a range needs on each side to be called mature. |
| Alert: range mature | off | Sends an alert when a range becomes mature. |
| Breakout alerts: mature ranges only | off | Sends breakout and failed-breakout alerts only for ranges that were mature at the breakout. The markers stay. |
| Calculation start | off | Ignores bars before this time, so charts with different loaded history show the same ranges. |
| Debug mode | off | Shows the internal values in the Data Window, an event table and Pine Logs, and checks the indicator's internal rules. A broken rule appears as a warning in the table. |
| Label size | Small | The text size of the range labels: Tiny, Small or Normal. |
| Past ranges | Edge lines | Edge lines: a past range is filled over its own bars, and its edges run on to the right as lines. Bands: the filled box itself runs on to the right. |
| View | Compact | Compact: short labels, strong and faint lines, few markers and a short status table. Detailed: full texts, line styles for the state of a past range, all markers and the full status table. |
| Table position | Top right | The corner of the status table: top right, bottom right or bottom left. |
| Colours | Breakout direction | Breakout direction: a past range and the breakout markers show whether price left the range upwards or downwards. Timeframe: everything has its timeframe's colour. |
| Up, down, quiet end | green, red, grey | The three colours of "Breakout direction": left upwards, left downwards, ended without a breakout. |
| Show POC | on | Draws the dashed POC line of each range and names the POC in the label's tooltip. |
| Enlarged zone | on | Draws the box with the levels outside the range that price has reached twice before it came back. Off: the box shows the breakout edges. The taps are counted at the enlarged zone in both cases. |
| Zones around price | on | The last past range, the nearest ones above and below price and the last one that price is in always run on to the right, even if price has closed beyond both of their edges. Off: such a range ends at the bar on which that happened. Alerts don't change. |
| Mark setups | on | Marks ranges after a large impulse that are flat, gave back little and have at least three taps on each side with a star, in the label and in the alert messages. |
| Trade plan after a breakout | off | Draws the entry, the stop and the target of the last confirmed breakout of each timeframe, by a fixed rule. |

**Adjusting it:** the defaults are the tested settings. For fewer and stronger ranges, raise "Impulse size (K)" in small steps, such as 3.25 or 3.5. For more alerts, set "Impulse filter" to Quiet start or Off. To get alerts for shorter ranges too, lower "Minimum range bars for alerts"; 6 means every length. If you don't want to see short ranges on the chart at all, raise "Minimum range bars (M)".

## Known limits

The rules were checked on 40 charts on which a person had marked the range or confirmed a proposed one: forex, index futures, commodities, crypto and stocks, from 5 minutes to 1 day. In 30 of them the range ends with a breakout. All 40 charts were known when the rules of version 1.3.0 were chosen, so the results on new charts can be worse. Versions 1.4.0 and 1.5.0 change only the display and the star in the messages, so the rates of 1.3.1 also hold for them.

| Measured on the 40 charts | 1.2.0 | 1.3.1, impulse filter off | 1.3.1, defaults | Goal |
|---|---|---|---|---|
| Ranges drawn, starting within two bars of the marked start | 34 of 40 (85%) | 31 of 40 (78%) | 31 of 40 (78%) | at least 80% |
| Of these, ranges announced by an alert | 33 | 31 | 27 | |
| Breakouts signalled on the marked bar or the bar after | 18 of 30 (60%) | 16 of 30 (53%) | 14 of 30 (47%) | at least 80% |
| Extra alerts around the marked range | 2.3 per chart | 1.9 per chart | 1.0 per chart (41 in all) | at most 1 |

- **Fewer alerts, but also fewer good ranges:** since version 1.3.0 the rules are stricter on purpose. On 24 other charts (15 minutes, 21 currency pairs and 3 stock indices, about 477,000 bars) the indicator draws 34% fewer ranges than 1.2.0, and price is in a range in 32% instead of 48% of the bars. The alerts for new ranges and breakouts fall from 2.2 to 0.8 per chart and day, or to 1.0 with the impulse filter at "Quiet start" and 1.6 with it off. The price for this is that some ranges you would draw by hand are missing, or are drawn without an alert.
- **The stricter rules on new charts:** in a blind test after the release of 1.3.0, the project owner judged ranges on 60 new charts, of which 51 got a clear answer. The owner agreed with 19 of 23 ranges that the pullback and tap rules keep, but also with 16 of 28 that the indicator no longer shows. So the rules sort in the right direction, but they cost about one in five of the ranges that the owner accepts.
- **Later alerts:** because a range now has to show its taps first, it is recognised later: 3 bars later in the median of the 29 marked ranges that both versions find, and 28 bars later in the slowest case. The box still starts at the first bars of the pause.
- **Small sample:** 40 charts are few, and one person judged them. Two other breakout rules were tested on new charts and left out, because they were not clearly better. The charts and results are listed in [tests/cases/calibration.md](tests/cases/calibration.md).
- **12-bar rule:** the minimum length for alerts comes from one day of live alerts on 13 markets. It kept all 8 alerts of the ranges judged as good and 2 of the 17 alerts of the others. One day is little evidence. The verdicts are listed in [tests/cases/live-2026-12-16.md](tests/cases/live-2026-12-16.md).
- **Missed breakouts:** the typical reasons are a Core that is narrower than the range you would draw by hand, so that the breakout comes too early, a slow exit without a breakout, a breakout bar that is too weak, and a range that isn't found. If the Core is too narrow for you, try the boundaries Taps or Full.
- **Failed breakouts:** on the same 24 charts and with the default inputs, 699 of 2,029 breakouts with an alert closed back inside the range within five bars. That is 34%, about one in three, as in the versions before. The stricter rules and the impulse filter lower the number of failed breakouts, not their share.
- **First hour of the forex day:** in the hour after 17:00 New York time, 83 of 104 breakouts with an alert on these charts failed (80%). In the five hours after that it was 24%, in the rest of the day 34%.
- **Edges can be pulled along:** if price grinds slowly in one direction and swings back into the range each time, the edge follows it, and the range becomes much taller than you would draw it. On the 24 charts, 90% of the ranges were at most 3.7 units tall, and the tallest was 11.5 units. A unit is about the size of a typical bar.
- **Pullback limit:** the 40% are a choice of what counts as a range, not a proven advantage. Before there was a limit, on 125 charts, price reached a target as far away as the other side of the range in 22 of 51 cases (43%) with a pullback above 50%, and in 173 of 340 (51%) with less. The difference is within what chance can produce.
- **No forecast:** after a breakout, price did not move further in its direction than chance would explain (10,367 breakouts on 31 charts, measured with the rules of version 0.9). The same is true after a failed breakout: price reached the other side of the range as often as chance would (67%, 660 cases on 20 charts). Use the alert as a hint to look at the chart, not as a trade signal.
- **Zones around price:** they are a map of earlier ranges, not price targets. They also can't show a range that the indicator no longer keeps: on the same 24 charts with the default inputs, a past range runs on both above and below price on 43% of the bars (before 1.4.0: 23%). To see more of them, raise "Ranges kept per timeframe" and "Relevance horizon (bars)".
- **Marked setups:** the star has no measured advantage. On 31 charts (15 minutes, about 42 weeks), 121 of 5,413 breakouts carried the filled star, about three a week over all charts. After them, price moved 4 units in the breakout's direction before it moved 4 units against it in 46% of the cases, after the other breakouts in 47%. The limits come from one example and were not tuned.
- **Trade plan:** on the same 31 charts, 3,469 confirmed breakouts were followed with this rule. The target was reached first in 43% of the cases, and the average result was -0.01 times the risk, before spread and commission. Chance explains the difference from zero. With costs, it would have lost. The measurement used the breakout edges; the plan on the chart uses the box, which can be larger.
- **Sideways markets:** the indicator can send alerts where you would see no range. In artificial sideways data it signals 1.0 to 1.8 events per 100 bars with the default boundaries (new ranges, breakouts and failed breakouts, before the 12-bar rule and the impulse filter). On real charts this is not measured yet.
- **POC:** on short ranges the POC is approximate, because the volume is spread almost evenly over the prices. On 11 ranges of 9 to 51 bars on one chart, the strongest price level held only 5 to 8% of the range's volume. The POC is calculated from the chart's bars: a higher timeframe's range can have a slightly different POC on another chart timeframe, and a range that began before the chart's loaded history has none. In forex the volume is the number of price changes, not traded volume.
- **Data feeds:** prices differ slightly between brokers and exchanges, and a close decision can fall differently. On one day, seven GBPUSD feeds showed the same breakout at two different times: three feeds at 13:00 UTC, four at 14:45 UTC.
- **Chart types:** only standard candles and bars work, not Heikin Ashi, Renko or similar types.

## Feedback

Feedback from real use is the best way to improve the rules. Open a [GitHub issue](https://github.com/fritzcoded/tv-fair-value-range-indicator/issues) with the symbol, the timeframe, the time of the range and what you expected. [CONTRIBUTING.md](CONTRIBUTING.md) says what helps most and how to propose a change.

## Development

The script is written in Pine Script v6. The full specification is in [docs/concept.md](docs/concept.md).

During development the script is compiled and tested on live charts through [TradingView MCP Bridge](https://github.com/tradesdontlie/tradingview-mcp). This is a third-party MCP server, not affiliated with TradingView, that lets an AI coding assistant work with a locally running TradingView Desktop app. You don't need it to use the indicator.

## License

The indicator and all other files in this repository are published under the [Mozilla Public License 2.0](LICENSE). You may use, change and share them. If you share a changed version of a file, you must publish that file under the same license.

## Disclaimer

This indicator is for educational and informational purposes only. It is not financial advice.
