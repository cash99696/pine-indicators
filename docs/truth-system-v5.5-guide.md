# Truth System V5.5 — User Guide

A detailed guide to every feature in `truth-system-v5.5.pine`: what each label means, what triggers it, how to judge it, and how to use it without chasing.

> **The one rule that matters most:** a label is a *candidate*, not an order. Read the market context first (trend, channel, or range), then the label, then the distance to the nearest wall. Most losses with any indicator come from taking a good pattern in the wrong context, or chasing it after price has already travelled.

The on-chart labels and settings are in Chinese. This guide gives the English meaning of every label exactly as it appears on the chart, so you can match them one to one.

---

## 1. What this indicator is

Truth System V5.5 is a main-chart overlay that combines three frameworks:

- **Brooks price action** — market cycle (spike / channel / trading range), Always-In direction, High 2 / Low 2 pullback entries, bull/bear flags, follow-through failure, MA Gap Bar (MAG) late-trend warning, and Measured Move targets.
- **SMC (Smart Money Concepts)** — liquidity sweep + market structure shift (Sweep + MSS), institutional order block retests, and Fair Value Gaps (FVG).
- **VSA (Volume Spread Analysis)** — candle colouring by relative volume (RVOL) and stopping-volume marking.

It was built for crypto and US-stock perpetual contracts, mainly on intraday timeframes (1H–4H), but nothing in the logic is symbol-specific. It does not place trades, does not predict, and every signal still needs your own risk plan.

### Install

1. Open TradingView → Pine Editor.
2. Paste the full contents of `truth-system-v5.5.pine`.
3. Click **Add to chart**.
4. Start with the default settings. They are the maintainer's live configuration; change one thing at a time, and only after you know what it does (Section 9).

**Wait for the bar to close.** On the live bar, labels can appear and disappear as price moves. A signal is only confirmed at the close of its bar. The same applies to alerts: set them to trigger on bar close if you want confirmed signals only.

---

## 2. Read the chart in this order

Do not start from the labels. Start from context, in four steps:

1. **Market cycle** (dashboard, bottom row): spike, narrow channel, wide channel, or high-overlap trading range? In a range, most breakouts fail; in a strong trend, counter-trend signals are usually donations.
2. **Always-In direction** (dashboard: `AIL多` = Always-In Long, `AIS空` = Always-In Short, `双向TR` = two-sided range): if you had to hold a position to the close, which side would you rather be on? Trade with that side unless a signal is truly exceptional.
3. **Location**: where is price relative to the moving-average ribbon and the nearest FVG / order block? A long signal directly under a bearish order block is a different trade from the same signal in open space.
4. **The label itself**: pattern quality, volume confirmation (★), and whether the anti-climax guard (`⚠️禁追`) is warning you not to chase.

If steps 1–3 disagree with the label, the label loses.

---

## 3. The moving-average system

Four lines are drawn:

| Line | Default | Colour | Role |
| --- | --- | --- | --- |
| EMA fast | 24 | Purple | Short-term trend reference; most signals are measured against it |
| MA fast | 16 | Cyan | Fast value zone; pullbacks to MA16/EMA24 are the classic Brooks entry area |
| MA slow | 200 | Grey-blue | Long-term bias line |
| EMA slow | 360 | White | Long-term structure / major support-resistance |

Internally, structure calculations use a fixed EMA 24/120/200 set, decoupled from the drawn lines, so changing the drawn periods does not distort the ribbon logic. On symbols with short history (some weekly/daily charts), the calculation degrades gracefully instead of locking up.

### Ribbon state (dashboard: `均线结构`)

- **`🟢L3多头全排列` (bullish alignment)** — price above the whole ribbon and EMA24 on top. Trend context favours longs; pullbacks are buying opportunities until proven otherwise.
- **`🔴L3空头全排列` (bearish alignment)** — mirror image. Favour shorts on rallies.
- **`⚠️三线粘合绞肉区` (ribbon squeeze / "meat grinder")** — the ribbon is compressed (width ≤ 1.25× ATR50) and price is inside it. This is a no-trade or scalp-only zone: signals flip back and forth, and breakouts from here need a strong close *outside* the ribbon plus follow-through before they mean anything.
- **`↕️均线阶梯过渡` (transition)** — lines are stair-stepping but not fully aligned. Direction is forming, not confirmed; demand stronger signal bars.

**`带宽(ATR)` (ribbon width)** shows the ribbon width in ATR units. Narrow = compression (energy building, direction undecided). Wide = trend already extended (late entries get worse prices).

---

## 4. The dashboard (top-right panel)

| Row | Meaning | How to use it |
| --- | --- | --- |
| `周线 (1W)` / `日线 (1D)` / `4小时 (4H)` / `2小时 (2H)` / `1小时 (1H)` | Multi-timeframe direction: `看涨 ▲` bullish, `看跌 ▼` bearish | The higher timeframes set the bias. A 1H long against bearish 1D + 4H is a counter-trend scalp, not a trend trade |
| `强度` — `强` strong / `弱` weak | Whether that timeframe has full EMA alignment with price separated from EMA24 | Strong + aligned across 2H/4H/1D is the highest-quality backdrop |
| `反转预警` — `⚠️ 警告` warning / `正常` normal | Possible reversal: wick through the swing high/low with close back inside, RSI beyond 72/28, or structure break against the trend | A warning does not flip the bias; it tells you to tighten stops and stop adding |
| `当前通道` (current channel) | `趋势通道 (强多/强空)` strong trend channel, `上涨/下跌通道` rising/falling channel, `震荡区间` range | Channel = trade pullbacks with the trend. Range = fade edges or stand aside |
| `市场状态` (market state) | `多头趋势` uptrend, `空头趋势` downtrend, `震荡整理` consolidation | Quick bias check before looking at any label |
| `PA 信号` | The current bar's active label (or `无信号` = no signal) | Same label as on the chart |
| `当前建议` (current suggestion) | e.g. `★ 顺势做多 (H2)` trend long, `High 2 准备中` H2 forming, `轻仓试多 (H1)` small H1 probe, `等待信号` wait | A summary, not an instruction. It already accounts for 2H/4H alignment |
| `均线结构` / `带宽(ATR)` | Ribbon state and width (Section 3) | Compression vs alignment |
| `Brooks周期` (Brooks cycle) | `🚀强多突破(Spike)` bull spike, `💥强空突破(Spike)` bear spike, `📈窄多头通道` narrow bull channel, `↗️宽多头通道` wide bull channel, mirror for bears, `📦高重叠震荡(TR)` high-overlap range, `⚖️双向过渡` two-sided transition | The single most important context read |
| `重叠/AID` | Bar-overlap percentage + Always-In direction (`AIL多` / `AIS空` / `双向TR`) | Overlap ≥ 52% ≈ range behaviour; ≥ 55% forces two-sided mode |

### Overlap percentage — why it matters

Overlap measures how much consecutive bars overlap each other (8-bar average). Low overlap = bars are marching in one direction (trend). High overlap = bars are stacked on top of each other (range), where breakouts mostly fail and both sides get trapped. When overlap is high, the indicator deliberately switches Always-In to two-sided (`双向TR`) instead of clinging to a stale direction. Respect that: in two-sided mode, only edge trades with strong signal bars are worth taking, and targets should be modest.

---

## 5. Signal labels — the complete glossary

Labels appear below the bar for bullish signals and above the bar for bearish signals. By default only the highest-priority label shows per bar; a `+N` suffix means N more signals fired on the same bar — hover the label to see the full list plus the Brooks cycle and overlap at that moment.

Priority order (highest first): **⚡MSS → 🧱机构 (order block) → 🔥OB → 🚀破 (squeeze) → 🚩旗 (flag) → OB (outside bar) → H2/L2**.

A gold **★** prefix means an A+ setup (Section 5.9).

### 5.1 ⚡MSS — Sweep + MSS (liquidity sweep + market structure shift)

**Meaning:** price swept a recent swing low (grabbing stops/liquidity), then reversed hard enough to close above the recent 3-bar high — a shift in short-term structure. Bearish version mirrors it. `⚡粘MSS` is the same signal inside the ribbon squeeze zone.

**Trigger (bullish):** within the last 4 bars, price traded below the 10-bar swing low; the current bar is bullish with body ≥ 0.60× ATR14, body at least 52% of its range, and closes above the prior 3-bar high. Single-bar pin-bottom reversals are included.

**How to judge it:**

- Best at a meaningful location: prior day low, range edge, order block, EMA200/MA200, or after an extended move into support. A sweep in the middle of nowhere is noise.
- The close matters more than the wick. A long lower wick with a weak close is a *possible* trap, not a confirmed shift.
- In a strong downtrend, the first bullish MSS is often just a pause. Brooks would call it a minor reversal until there is a higher high and follow-through. Size accordingly.
- `⚡粘MSS` (inside the squeeze) needs extra confirmation: wait for price to leave the ribbon and hold outside it.

**Invalidation:** a close back below the sweep low. If the next bar engulfs the signal bar downward, treat it as a failed breakout (see the ✕ marker, Section 6.1).

### 5.2 🧱机构 — SMC institutional order block retest

**Meaning:** price returned to a previously identified institutional order block (the last opposing candle before a displacement move that left an FVG), and reacted from it with a strong bar. Teal box = bullish block, red box = bearish block. Boxes disappear when the block is used, invalidated, or older than 40 bars.

**Trigger (bullish):** an order block was registered, price first moved *away* from it by at least 0.3× ATR (this "leave first" rule filters out sideways grind), then came back into the block without piercing deeper than 0.35× ATR below its low, and printed a bullish bar with body ≥ 0.40× ATR closing in its upper 40%.

**How to judge it:**

- This is a *location + reaction* signal, not a prediction that the block must hold. The reaction bar is the confirmation.
- Strongest when the block aligns with the Always-In direction, a higher-timeframe level, or the MA16/EMA24 value zone.
- First retest is the highest quality. The indicator removes the block after a valid retest, so you will not get repeated labels from the same block.
- Deep pierce = weak block. If price slices through the box and closes beyond it, the block is dead (the box is removed) — do not keep buying a broken level because it used to be an order block.

**Invalidation:** close beyond the far side of the block.

### 5.3 🔥OB — Pinch OB (outside bar at the moving averages after compression)

**Meaning:** a strong outside bar (engulfing the prior bar's range) that fires right at the EMA24/EMA120 value zone after a period of compression. This is the "coiled spring at the average" setup: energy stored, then released in one decisive bar.

**Trigger (bullish):** outside bar with body ≥ 0.45× ATR, range ≥ 0.80× ATR, body at least 46% of range, close in the top 30%, small upper wick; price within roughly ±0.55× ATR of EMA24 (or the structural midline); prior 6 bars compressed relative to ATR50.

**How to judge it:**

- One of the highest-quality labels, because location (at the average), compression (stored energy), and a decisive bar all agree.
- Still check the backdrop: 🔥OB long inside a bearish ribbon alignment is a counter-trend bounce, not a trend entry.
- Follow-through on the next bar (another close in the same direction, ideally beyond the signal bar's extreme) upgrades it further; a ✕ marker downgrades it immediately.

**Invalidation:** close back through the signal bar's midpoint, or below its low.

### 5.4 🚀破 — Squeeze release (narrow-box compression breakout)

**Meaning:** price was compressed in a narrow box, then broke out with a large-bodied bar. `破` means "breakout".

**Trigger:** prior 5 bars' average range ≤ 0.68× ATR50 and total box height ≤ 1.85× ATR50; breakout bar body ≥ 0.80× ATR, body at least 55% of range, closing beyond the 5-bar high (bullish) or low (bearish). ATR50 (not ATR14) is used as the compression baseline so long sideways periods do not shrink the yardstick and hide the setup.

**How to judge it:**

- Squeeze breakouts in the Always-In direction, out of a ribbon squeeze, are trend-start candidates.
- Squeeze breakouts *against* the higher timeframe, or straight into a nearby order block / FVG wall, fail often. Check what is directly ahead of price before entering; if the first obstacle is closer than your stop, the trade equation is bad no matter how good the bar looks.
- The Measured Move line (Section 6.3) is drawn automatically for squeeze breakouts — use it as a first target reference, not a promise.

**Invalidation:** close back inside the box.

### 5.5 🚩多旗 / 🚩空旗 — Brooks compact bull/bear flag breakout

**Meaning:** after a strong impulse (spike), price pulled back for 2–5 bars without breaking the impulse midpoint, then broke out again with a strong bar — the classic Brooks flag continuation.

**Trigger (bullish):** a bull spike above EMA24 sets the flag; within 2–5 bars the pullback holds above the impulse midpoint; a bullish bar with body ≥ 0.50× ATR and body at least 50% of range closes above the prior 3-bar high.

**How to judge it:**

- Flags are continuation patterns: they work when the trend is real (channel or spike context, Always-In aligned). In a high-overlap range, "flags" are usually just range noise.
- The shallower and shorter the pullback, the stronger the trend. A flag that takes many bars and retraces deep is a weakening trend, even if the label fires.
- Late flags (the third or fourth push in the same direction, far from EMA24) carry climax risk — check for `⚠️禁追` context and the MAG warning.

**Invalidation:** close below the flag pullback low / impulse midpoint.

### 5.6 OB — Outside bar (plain)

**Meaning:** a strong outside bar with body/range filters, but without the compression + at-the-average conditions of 🔥OB. A decisive bar, weaker context.

**How to judge it:** treat it as a signal bar that still needs context: trend alignment, location, and follow-through decide. On its own, in the middle of a range, it means little. With ★ (A+) it becomes more interesting (Section 5.9).

**Invalidation:** close through the bar's midpoint against the signal direction.

### 5.7 H2 / L2 — High 2 / Low 2 (Brooks second-entry pullback)

**Meaning:** in an uptrend, price pulled back, tried to resume (H1), pulled back again, and is now attempting to resume a second time (H2). Brooks' logic: the first entry often fails because counter-trend traders are still active; by the second attempt they are trapped and become fuel. L2 mirrors it in a downtrend. H1/L1 reference lines are drawn while the setup is forming, and the dashboard shows `High 2 准备中` / `Low 2 准备中` ("forming") and suggests position sizing (`★ 顺势` when 2H and 4H align, smaller otherwise).

**How to judge it:**

- H2 only makes sense in a bull channel / uptrend context with Always-In long. The indicator suppresses H2/L2 labels inside the ribbon squeeze for exactly this reason.
- Best H2s pull back to MA16/EMA24 or a prior breakout level, show shrinking bearish bars during the pullback, and trigger with a strong bullish bar.
- If the pullback breaks EMA24 decisively and overlap jumps, the "trend" may already be a range — the H2 is then a range-top long. Check the cycle row before acting.

**Invalidation:** close below the pullback low (for H2). A failed H2 in a strong trend is itself information: trapped longs can fuel a deeper correction.

### 5.8 ⚠️禁追 — Anti-climax guard ("do not chase")

**Meaning:** a strong outside bar fired, but price is already stretched too far from EMA24 (more than 1.8× ATR by default, or more than 1.2× ATR with RSI beyond 72/28). Instead of a signal label, you get a warning: this is climax territory.

**How to use it:** do not chase entries here. Options are: wait for a pullback to the value zone (MA16/EMA24) and a fresh signal; take profits / tighten stops if you are already in; or, for experienced traders, watch for reversal confirmation (MSS in the opposite direction, MAG, follow-through failure) — but never fade a climax on the warning alone. Climaxes can extend much further than feels reasonable.

### 5.9 ★A+ — Volume + value-zone confluence

**Meaning:** any core signal (outside bar, Sweep+MSS, order block retest, squeeze) that fires **at the value zone** (near EMA24, structural EMA120, or MA16) **with high relative volume** (RVOL above the threshold, default 1.8× the 50-bar average), and is not a climax bar. The label gets a gold ★ prefix and gold background.

**How to judge it:** ★ means location and participation agree with the pattern — historically the best subset of signals. It does not override context: a ★ long in a bearish Always-In, high-overlap range is still a counter-trend trade. And high volume at the *end* of an extended move can be exhaustion rather than initiation — which is why climax bars are excluded from ★, and why you should still check distance travelled.

---

## 6. Markers and lines

### 6.1 ✕ — Follow-through failure

A small amber ✕ appears when the bar after a bullish impulse (Sweep+MSS, squeeze, or 🔥OB) reverses and closes below the impulse bar's midpoint (mirror for bearish). Brooks' rule: a real breakout gets follow-through; if the next bar immediately takes back half the move, the breakout is suspect.

**Use:** downgrade or exit trades based on that impulse; do not add. A ✕ after a breakout into resistance is often the first sign of a trap. It is a warning marker, not a reversal signal by itself.

### 6.2 MAG — MA Gap Bar (late-trend / MTR warning)

After 20+ consecutive closes on one side of EMA24 (default; adjustable), the first bar that gaps entirely to the other side of EMA24 is marked `MAG`. In Brooks' framework this often appears near the end of a trend: price makes one final test of the extreme, then a major trend reversal (MTR) can develop.

**Use:** stop chasing the old trend; protect profits; start watching for reversal structure (MSS against the trend, lower highs / higher lows). MAG alone is not a reversal entry — trends can resume after a MAG, especially if the gap bar is quickly reclaimed. MAG + opposite MSS + follow-through is a much stronger combination than any one of them alone.

### 6.3 MM 1x — Measured Move target line

When a squeeze, Sweep+MSS, or 🔥OB fires, a dashed line is drawn at the 1:1 measured-move target: the recent 5-bar impulse leg projected from the breakout point (leg length is floored at 1.2× ATR and capped at 4.5× ATR50 to avoid absurd targets from a single spike). When price reaches it, the label becomes `MM✓`.

**Use:** a first profit-taking reference and a sanity check on the trade equation — if MM 1x is closer than your stop distance, the setup does not pay. It is a projection of *typical* follow-through, not a forecast; strong trends exceed it, weak ones never reach it. Only the most recent MM is shown; a new impulse replaces the old line.

### 6.4 FVG boxes — Fair Value Gaps

Green/red translucent boxes mark unfilled Fair Value Gaps (three-bar gaps where the middle bar's displacement left an inefficiency). A box is deleted when price mitigates it (default: touch; optionally full fill), and only the most recent 10 per side are kept.

**Use:** FVGs are magnets and reaction zones. Price returning into a bullish FVG in an uptrend is a standard pullback area; an unfilled bearish FVG directly above price is a ceiling to respect when judging long entries (and vice versa). An FVG that price slices through without reaction has failed — stop treating it as support/resistance.

### 6.5 Order block boxes

Teal (bullish) / red (bearish) boxes show active institutional order blocks awaiting a retest (Section 5.2). They vanish on retest, invalidation, or after 40 bars. Use them as a map of where reactions are *likely to be attempted*, and let the reaction bar (🧱机构 label) confirm.

### 6.6 Optional structure lines (off by default)

- **Pivot S/R** (`显示高低点结构位`): dashed lines at the latest 10-bar pivot high/low.
- **Dynamic Fibonacci** (`显示动态斐波那契回撤`): retracement levels of the last 50-bar swing (lookback adjustable), with 50% and 61.8% highlighted.

These are research aids. Turn them on if they fit your method; the core signals do not depend on them.

---

## 7. VSA candle colouring

Candles are recoloured by relative volume (RVOL = volume ÷ 50-bar average; threshold default 1.8):

| Colour | Meaning |
| --- | --- |
| Bright green | Bullish bar with high volume — aggressive buying participation |
| Dark green | Bullish bar, normal/low volume |
| Bright magenta-red | Bearish bar with high volume — aggressive selling participation |
| Dark red | Bearish bar, normal/low volume |
| **Fluorescent yellow** | **Stopping volume**: high volume but tiny body (body < 25% of range by default) — heavy trading with little price progress |

**How to read it:**

- A signal bar that is bright in its direction has participation behind it; a signal bar that is dark is a weaker statement.
- Yellow stopping volume after an extended move suggests the other side is absorbing aggressively — a reason to protect profits and watch for reversal structure, not a standalone reversal signal. Yellow in the middle of a range usually means nothing.
- Volume data quality varies by feed (especially spot crypto vs perps). If your feed's volume is unreliable, raise the RVOL threshold or turn colouring off and rely on price structure.

---

## 8. Putting it together — a decision workflow

For every label, run this checklist. If two or more answers are "no", skip the trade.

1. **Context:** Is the Brooks cycle a trend/channel (not high-overlap range), or is this a deliberate range-edge trade?
2. **Direction:** Does the signal agree with Always-In and the 2H/4H dashboard bias? If not, is it small-size counter-trend by design?
3. **Location:** Is price at a value zone (MA16/EMA24), an order block, or an FVG — rather than extended into space or directly into a wall?
4. **Signal quality:** Strong body, close near the extreme, ★ volume confluence, follow-through on the next bar?
5. **Equation:** Is the distance to the first obstacle / MM 1x at least ~1.2× your stop distance (stop beyond the signal bar or structure invalidation)?
6. **No chase check:** Is `⚠️禁追` absent, and is price not already multiple ATR from EMA24?

### Three typical scenarios

- **Trend pullback (highest quality):** bull channel, Always-In long, 2H/4H bullish. Price pulls back to MA16/EMA24, prints 🔥OB or H2 with ★. Enter on the signal bar close or a break of its high; stop below the pullback low; first target prior high / MM 1x.
- **Range edge reversal:** high overlap, two-sided mode. Price sweeps the range low into a bullish order block and prints ⚡MSS. This is a scalp toward mid-range, not a trend trade — take profits at the middle, do not hold for a breakout that statistics say usually fails.
- **Climax (do nothing):** spike after spike, price 2+ ATR above EMA24, bright green bars, then ⚠️禁追. The correct action is usually nothing: no chase long, no heroic short. Wait for a pullback and a fresh, located signal.

### Pairing with the HA Extreme Radar

The companion indicator in this repository (`ha-extreme-radar-v1.4.pine`) marks *location* — how washed-out price is. Truth System marks the *trigger*. A radar extreme plus a Truth System signal bar in the same direction is a stronger combination than either alone. A radar extreme with weak, dark, overlapping bars is not a bottom — it is a falling market that has not stopped yet. Wait for the trigger.

---

## 9. Settings reference

Defaults are the maintainer's live configuration. The settings panel is in Chinese; groups and options are translated below.

### Group 1 — Interface & label de-overlap

| Setting | Default | Effect |
| --- | --- | --- |
| Label size | Tiny | Chart label font size |
| Label style | Translucent capsule | Or plain text, no background (cleanest) |
| Max labels per bar | 1 | Higher shows more simultaneous signals; hover always shows all |
| Anti-overlap offset | On | Staggers nearby labels so they do not cover each other |
| Same-direction cooldown | 2 bars | Suppresses repeat low-priority labels; VIP signals (MSS, order block, 🔥OB, squeeze, flag, ★) always show |
| Dashboard size | Tiny | Panel font size |

### Group 2 — Core toggles

| Setting | Default | Effect |
| --- | --- | --- |
| VSA candle colouring | On | Section 7 |
| Show FVG | On | Section 6.4 |
| Show core PA/SMC labels | On | Master switch for signal labels |
| PA_Agent channel & structure | On | H2/L2, flags, channel state, dashboard suggestion |
| Show dashboard | On | Section 4 |
| MTF swing lookback | 5 | Swing length for dashboard reversal warnings; larger = slower, fewer warnings |

### Group 3 — Moving averages

EMA fast 24 (purple), EMA slow 360 (white), MA fast 16 (cyan), MA slow 200 (grey-blue), each with a show/hide toggle. Changing drawn periods does not change the internal 24/120/200 structure calculations — but signals measured against EMA24 use your EMA-fast setting, so changing it changes signal behaviour. Know why before you change it.

### Group 4 — VSA & FVG

| Setting | Default | Effect |
| --- | --- | --- |
| RVOL period | 50 | Volume average length |
| RVOL threshold | 1.8 | Higher = fewer "high volume" bars, stricter ★ |
| Stopping volume marker | On | Yellow candles |
| Stopping body ratio | 0.25 | Max body/range for stopping volume |
| FVG minimum size | 0.12% | Filters trivial gaps; raise on noisy symbols |
| FVG mitigation | Touch | Or Full Fill (box survives until completely filled) |
| Max active FVGs per side | 10 | Older boxes are dropped beyond this |

### Group 5 — Core signals

| Setting | Default | Effect |
| --- | --- | --- |
| Sweep + MSS | On | Section 5.1 |
| Sweep lookback | 10 bars | Swing length that must be swept; larger = more significant liquidity, fewer signals |
| SMC order block retest | On | Section 5.2 |
| Show order block boxes | On | Hide boxes but keep labels if you prefer a clean chart |
| Squeeze release | On | Section 5.4 |
| Outside bar (+ 🔥OB) | On | Sections 5.3, 5.6 |
| OB min body | 0.45× ATR | Raise for stricter signal bars, fewer labels |
| OB min range | 0.80× ATR | Same |
| Anti-climax max extension | 1.8× ATR | Lower = earlier `⚠️禁追` warnings, more conservative |
| Show climax warning | On | Section 5.8 |

### Group 6 — Brooks advanced module

| Setting | Default | Effect |
| --- | --- | --- |
| Cycle & overlap in dashboard | On | Bottom dashboard row |
| Follow-through failure ✕ | On | Section 6.1 |
| MAG warning | On | Section 6.2 |
| MAG minimum run | 20 bars | Classic Brooks value; lower = earlier, noisier warnings |
| Measured Move line | On | Section 6.3 |

### Group 7 — PA_Agent structure (research)

| Setting | Default | Effect |
| --- | --- | --- |
| H2/L2 & flag labels | On | Sections 5.5, 5.7 |
| Pivot S/R lines | Off | Section 6.6 |
| Dynamic Fibonacci | Off | Section 6.6 |
| Fibonacci lookback | 50 bars | Swing length for retracements |

**Tuning advice:** change one parameter at a time, screenshot before/after on the same chart segment, and keep a sample log (the repository's CONTRIBUTING guide explains how to share samples). Parameter changes that "fix" one memorable trade usually break ten others.

---

## 10. Alerts

Six alert conditions are built in: 🔥OB, ⚡Sweep+MSS, 🧱order block retest, 🚀squeeze, ★A+, and ⚠️MAG. Create them from TradingView's alert dialog after adding the indicator. For confirmed signals, use "once per bar close". An alert tells you to look at the chart and run the Section 8 checklist — it is not an entry instruction, and there is deliberately no alert for plain OB / H2 / L2, which need the most context.

---

## 11. Limitations — read before trusting any label

- **No indicator removes uncertainty.** Every setup here fails regularly; the edge, if any, comes from context filtering and risk management, not from the label itself.
- **Ranges are the graveyard.** In high-overlap, two-sided conditions, breakout-style labels (squeeze, flag, MSS) fail at a high rate. The dashboard tells you when you are in that regime — believe it.
- **Live-bar labels are provisional.** They can appear, change, and vanish before the close. Judge and alert on closed bars.
- **Volume depends on your feed.** RVOL, ★, and stopping volume are only as good as the volume data of your symbol/exchange.
- **Thin / illiquid symbols** produce exaggerated wicks and false sweeps. The filters reduce this; they do not eliminate it.
- **Past samples are not a promise.** If you backtest or log samples, include the failures — this project explicitly values failure samples as much as successes.

---

## 12. FAQ

**A label appeared but price immediately reversed. Is the indicator broken?**
No — that is a failed signal, and the ✕ follow-through marker exists to flag exactly that. Log it as a failure sample; a setup that never fails does not exist.

**Why did a strong bar get ⚠️禁追 instead of a signal?**
Because it fired too far from EMA24. The pattern is fine; the location is late. Wait for a pullback.

**Why is there no label on an obvious breakout?**
Possible reasons: body/range filters not met, same-direction cooldown, label cap per bar (check the `+N` / hover), the relevant module toggled off, or the bar had not closed yet.

**Which timeframe should I use?**
The maintainer's workflow centres on 2H with 4H/1D bias from the dashboard. The logic is timeframe-agnostic, but lower timeframes produce more noise and more labels; if you go lower, expect to filter harder.

**Can I use it without the dashboard?**
Yes, but you lose the context read that this guide keeps insisting on. If screen space is tight, shrink it (Tiny) rather than removing it.

---

*Truth System V5.5 is open source under the MIT license. Corrections, samples (especially failures), and improvements are welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md). This guide is for research and education, not financial advice.*
