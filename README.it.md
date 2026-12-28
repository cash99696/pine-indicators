# Indicatori Pine — Truth System & HA Extreme Radar

Due indicatori TradingView in Pine Script v6, creati per il trading price action su perpetual crypto e azionari USA. Manutenuto da cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · Italiano · [Polski](README.pl.md)

## 1. Truth System V5.1 (`truth-system-v5.1.pine`)

Overlay sul grafico principale che unisce tre approcci:

- **Price action di Brooks** — conteggio H/L (H1/H2, L1/L2), barre di segnale, 2BR (inversione a due barre), pattern ii, setup trap
- **SMC** — order block con filtro di forza (corpo ≥ 0,45 ATR, range ≥ 0,8 ATR, chiusura ≥ 70% del range), sweep + MSS (market structure shift), rilevamento squeeze
- **VSA** — analisi volume-range, colorazione delle candele in base all'RVOL (soglia 1,8)

Extra: EMA 25/120/200 (attive di default) e MA 25/120/200 (disattive di default), ogni linea attivabile singolarmente; classificazione ★A+ dei setup; protezione anti-climax che segnala le entrate quando il prezzo devia di oltre 1,8 ATR dall'EMA25.

Configurazione consigliata: disattivare le etichette deboli H1/DB e tenere solo i segnali forti (Trap / 2BR / MSS / OB).

## 2. HA Extreme Radar v1.4 (`ha-extreme-radar-v1.4.pine`)

Oscillatore di valori estremi in sottografico per individuare minimi ipervenduti:

- Punteggio estremo = RSI14 (40%) + Stocastico (30%) + Williams %R 21 (30%)
- −35 allerta precoce, −40 «golden pit», +40 surriscaldato
- Conferma sul lato destro tramite inversione Heikin-Ashi, pinbar e rilevamento trap
- Filtro di prossimità EMA100/200

Soglie suggerite per timeframe (raddoppiare il timeframe ≈ allentare la soglia di 2 punti):
1H −43 · 2H −42 · 4H −40 · 1D −36 · 1W −32. Il lato surriscaldato non deve essere simmetrico; +43 funziona bene sul 2H.

## Utilizzo

1. Apri TradingView → Pine Editor
2. Incolla l'intero contenuto di uno dei file `.pine`
3. «Aggiungi al grafico»

Idea di abbinamento: il radar ti dice *dove* (il prezzo è sceso abbastanza), il Truth System ti dice *quando* (una barra di segnale forte con volume). Una candela verde/rossa debole non è un'inversione — aspetta.

## Avvertenza

Solo per ricerca e formazione. Non è una consulenza finanziaria. Gli indicatori non prevedono il futuro; gestisci sempre il tuo rischio.

## Licenza

MIT
