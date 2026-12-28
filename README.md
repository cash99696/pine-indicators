# Pine Indicators — Truth System & HA Extreme Radar

Two TradingView Pine Script v6 indicators built for price-action trading on crypto and US-stock perpetuals. Maintained by cash99696.

English · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

## 🤝 Open to the community — let's build this together

This project is not meant to be maintained by one person alone. If you trade, code, test, or translate, you are warmly invited to help make these indicators better: improve the logic, share chart samples (failures included), bring backtest notes, expand the toolbox, or improve the docs. We learn by contributing, borrowing from one another, and sharing experience in the open.

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for how to take part.


## 1. Truth System V5.5 (`truth-system-v5.5.pine`, recommended)

Streamlined, deeply optimized main-chart overlay fusing three frameworks. V5.1 (`truth-system-v5.1.pine`) is kept for comparison and rollback.

- **Brooks Price Action** — market cycle & Always-In (deep-overlap ranges auto-switch to two-way TR), H2/L2 and symmetric bull/bear flags (PA_Agent), Follow-Through failure marks, 20-bar MA Gap Bar (MAG) late-trend warning, Measured Move targets from the real 5-bar impulse leg
- **SMC** — Sweep + MSS (including single-bar pin-bottom/pin-top strong reversals), institutional order-block retests with "leave first, then retest" and deep-pierce validation, FVG zones with auto-clearing on fill
- **VSA** — volume-spread analysis, RVOL-based bar coloring (threshold 1.8), stopping-volume marks

Extras: display MAs (EMA 24/360, MA 16/200) decoupled from the internal structure baseline (EMA 24/120/200) with short-history fallback for 1W/1D symbols; Squeeze and order-block strength measured against a long ATR(50) baseline; ★A+ setup grading; anti-climax guard that flags chasing beyond 1.8 ATR from the fast line; label priority, de-overlap and cooldown controls to keep the chart clean.

📖 **New here? Read the [Truth System V5.5 User Guide](docs/truth-system-v5.5-guide.md)** — what every label means, what triggers it, how to judge it, and how to use it without chasing.

## 2. HA Extreme Radar v1.4 (`ha-extreme-radar-v1.4.pine`)

Sub-chart extreme-value oscillator for spotting washed-out bottoms:

- Extreme score = RSI14 (40%) + Stochastic (30%) + Williams %R 21 (30%)
- −35 early warning, −40 "golden pit", +40 overheated
- Right-side confirmation via Heikin-Ashi flip, pinbar and trap detection
- EMA100/200 proximity filter

Suggested thresholds by timeframe (period doubling ≈ loosen by 2 points):
1H −43 · 2H −42 · 4H −40 · 1D −36 · 1W −32. The overheated side need not be symmetric; +43 works well on 2H.

## Usage

1. Open TradingView → Pine Editor
2. Paste the full contents of either `.pine` file
3. "Add to chart"

Pairing idea: the radar tells you *where* (price has fallen enough), the Truth System tells you *when* (a strong signal bar with volume). A weak green/red bar is not a reversal — wait.

## Disclaimer

For research and education only. Not financial advice. Indicators do not predict the future; always manage risk.

## License

MIT
