# Pine Indicators — Truth System & HA Extreme Radar

Two TradingView Pine Script v6 indicators built for price-action trading on crypto and US-stock perpetuals. Maintained by cash99696.

English · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)
## 1. Truth System V5.1 (`truth-system-v5.1.pine`)

Main-chart overlay fusing three frameworks:

- **Brooks Price Action** — H/L counting (H1/H2, L1/L2), signal bars, 2BR (two-bar reversal), ii patterns, trap setups
- **SMC** — order blocks with a strength gate (body ≥ 0.45 ATR, range ≥ 0.8 ATR, close ≥ 70% of range), sweep + MSS (market structure shift), squeeze detection
- **VSA** — volume-spread analysis, RVOL-based bar coloring (threshold 1.8)

Extras: EMA 25/120/200 (default on) and MA 25/120/200 (default off), each line independently toggleable; ★A+ setup grading; anti-climax guard that flags entries when price deviates more than 1.8 ATR from EMA25.

Recommended configuration: disable the weak H1/DB labels, keep only strong signals (Trap / 2BR / MSS / OB).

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
