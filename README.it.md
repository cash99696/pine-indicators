# Indicatori Pine — Truth System & HA Extreme Radar

Due indicatori TradingView in Pine Script v6, creati per il trading price action su perpetual crypto e azionari USA. Manutenuto da cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · Italiano · [Polski](README.pl.md)

## 🤝 Aperto alla community — costruiamolo insieme

Questo progetto non è pensato per essere mantenuto da una sola persona. Se fai trading, programmi, testi o traduci, sei calorosamente invitato a migliorare questi indicatori: affina la logica, condividi esempi di grafici (fallimenti inclusi), porta note di backtest, amplia la cassetta degli attrezzi o migliora la documentazione. Impariamo contribuendo, imparando gli uni dagli altri e condividendo apertamente le esperienze.

Vedi **[CONTRIBUTING.md](CONTRIBUTING.md)** per partecipare.


## 1. Truth System V5.5 (`truth-system-v5.5.pine`, consigliato)

Overlay snello e profondamente ottimizzato sul grafico principale, che unisce tre approcci. La V5.1 (`truth-system-v5.1.pine`) è conservata per confronto e rollback.

- **Price action di Brooks** — ciclo di mercato e Always-In (i range ad alta sovrapposizione passano automaticamente a TR bidirezionale), H2/L2 e flag rialziste/ribassiste simmetriche (PA_Agent), segni di fallimento del Follow-Through, MA Gap Bar (MAG) a 20 barre come avviso di fine trend, target Measured Move dalla vera gamba d'impulso a 5 barre
- **SMC** — Sweep + MSS (incluse forti inversioni a singola barra con ombra), retest di order block istituzionali con validazione «prima allontanarsi, poi ritestare» e anti-perforazione profonda, zone FVG cancellate automaticamente una volta riempite
- **VSA** — analisi volume-range, colorazione delle candele in base all'RVOL (soglia 1,8), segni di stopping volume

Extra: medie visualizzate (EMA 24/360, MA 16/200) disaccoppiate dalla base strutturale interna (EMA 24/120/200) con fallback per simboli 1W/1D con storico breve; forza di Squeeze e order block misurata su base lunga ATR(50); classificazione ★A+ dei setup; protezione anti-climax oltre 1,8 ATR dalla linea veloce; priorità delle etichette, anti-sovrapposizione e cooldown per un grafico pulito.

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
