# Pine-Indikatoren — Truth System & HA Extreme Radar

Zwei TradingView-Pine-Script-v6-Indikatoren für Price-Action-Trading mit Krypto- und US-Aktien-Perpetuals. Gepflegt von cash99696.

[English](README.md) · [中文](README.zh-CN.md) · Deutsch · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

## 1. Truth System V5.1 (`truth-system-v5.1.pine`)

Overlay für den Hauptchart, der drei Ansätze verbindet:

- **Brooks Price Action** — H/L-Zählung (H1/H2, L1/L2), Signalbars, 2BR (Two-Bar Reversal), ii-Muster, Trap-Setups
- **SMC** — Order Blocks mit Stärkefilter (Körper ≥ 0,45 ATR, Spanne ≥ 0,8 ATR, Schlusskurs ≥ 70 % der Spanne), Sweep + MSS (Market Structure Shift), Squeeze-Erkennung
- **VSA** — Volumen-Spread-Analyse, Kerzenfärbung nach RVOL (Schwelle 1,8)

Extras: EMA 25/120/200 (standardmäßig an) und MA 25/120/200 (standardmäßig aus), jede Linie einzeln schaltbar; ★A+-Setup-Einstufung; Anti-Climax-Schutz, der Einstiege markiert, wenn der Preis mehr als 1,8 ATR von der EMA25 abweicht.

Empfohlene Konfiguration: Die schwachen H1/DB-Labels deaktivieren und nur die starken Signale behalten (Trap / 2BR / MSS / OB).

## 2. HA Extreme Radar v1.4 (`ha-extreme-radar-v1.4.pine`)

Extremwert-Oszillator im Subchart, um ausverkaufte Tiefs zu erkennen:

- Extremwert-Score = RSI14 (40 %) + Stochastic (30 %) + Williams %R 21 (30 %)
- −35 Frühwarnung, −40 „Golden Pit“, +40 überhitzt
- Bestätigung auf der rechten Seite durch Heikin-Ashi-Wechsel, Pinbar und Trap-Erkennung
- EMA100/200-Nähefilter

Empfohlene Schwellen je Zeitrahmen (Verdopplung des Zeitrahmens ≈ Schwelle um 2 Punkte lockern):
1H −43 · 2H −42 · 4H −40 · 1D −36 · 1W −32. Die überhitzte Seite muss nicht symmetrisch sein; +43 funktioniert auf 2H gut.

## Verwendung

1. TradingView öffnen → Pine Editor
2. Den vollständigen Inhalt einer der beiden `.pine`-Dateien einfügen
3. „Zum Chart hinzufügen“

Kombinationsidee: Das Radar sagt dir, *wo* (der Preis ist weit genug gefallen), das Truth System sagt dir, *wann* (eine starke Signalbar mit Volumen). Eine schwache grüne/rote Kerze ist keine Umkehr — warte.

## Haftungsausschluss

Nur für Forschung und Bildung. Keine Anlageberatung. Indikatoren sagen die Zukunft nicht voraus; verwalte dein Risiko stets selbst.

## Lizenz

MIT
