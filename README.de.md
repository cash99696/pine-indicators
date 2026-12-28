# Pine-Indikatoren — Truth System & HA Extreme Radar

Zwei TradingView-Pine-Script-v6-Indikatoren für Price-Action-Trading mit Krypto- und US-Aktien-Perpetuals. Gepflegt von cash99696.

[English](README.md) · [中文](README.zh-CN.md) · Deutsch · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

## 🤝 Offen für die Community — bauen wir das gemeinsam

Dieses Projekt soll nicht von einer Person allein gepflegt werden. Ob du tradest, programmierst, testest oder übersetzt: Du bist herzlich eingeladen, diese Indikatoren besser zu machen — Logik verbessern, Chart-Beispiele teilen (Fehlschläge inklusive), Backtest-Notizen einbringen, die Toolbox erweitern oder die Doku verbessern. Wir lernen, indem wir beitragen, voneinander übernehmen und Erfahrungen offen teilen.

Wie du mitmachen kannst, steht in **[CONTRIBUTING.md](CONTRIBUTING.md)**.


## 1. Truth System V5.5 (`truth-system-v5.5.pine`, empfohlen)

Verschlanktes, tief optimiertes Overlay für den Hauptchart, das drei Ansätze verbindet. V5.1 (`truth-system-v5.1.pine`) bleibt zum Vergleich und für Rollbacks erhalten.

- **Brooks Price Action** — Marktzyklus & Always-In (tiefe Überlappungs-Ranges schalten automatisch auf zweiseitiges TR), H2/L2 und symmetrische Bullen-/Bärenflaggen (PA_Agent), Follow-Through-Fehlermarken, 20-Bar MA Gap Bar (MAG) als Spättrend-Warnung, Measured-Move-Ziele aus dem echten 5-Bar-Impulsbein
- **SMC** — Sweep + MSS (inklusive starker Ein-Bar-Pin-Reversals), institutionelle Order-Block-Retests mit „erst weg, dann Retest“- und Tiefen-Pierce-Validierung, FVG-Zonen mit automatischem Löschen bei Füllung
- **VSA** — Volumen-Spread-Analyse, Kerzenfärbung nach RVOL (Schwelle 1,8), Stopping-Volume-Marken

Extras: Anzeige-MAs (EMA 24/360, MA 16/200) entkoppelt von der internen Strukturbasis (EMA 24/120/200) mit Kurz-Historie-Fallback für 1W/1D-Symbole; Squeeze- und Order-Block-Stärke gegen eine lange ATR(50)-Basis; ★A+-Setup-Einstufung; Anti-Climax-Schutz jenseits von 1,8 ATR von der schnellen Linie; Label-Priorität, Anti-Überlappung und Cooldown für einen sauberen Chart.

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
