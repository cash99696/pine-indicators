# Wskaźniki Pine — Truth System & HA Extreme Radar

Dwa wskaźniki TradingView w Pine Script v6, stworzone do tradingu price action na kontraktach perpetual krypto i akcji amerykańskich. Opiekun: cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · Polski

## 1. Truth System V5.1 (`truth-system-v5.1.pine`)

Nakładka na wykres główny łącząca trzy podejścia:

- **Price action Brooksa** — liczenie H/L (H1/H2, L1/L2), słupki sygnałowe, 2BR (odwrócenie dwusłupkowe), formacje ii, setupy trap
- **SMC** — order blocki z filtrem siły (korpus ≥ 0,45 ATR, zakres ≥ 0,8 ATR, zamknięcie ≥ 70% zakresu), sweep + MSS (market structure shift), wykrywanie squeeze
- **VSA** — analiza wolumenu i zakresu, kolorowanie świec według RVOL (próg 1,8)

Dodatki: EMA 25/120/200 (domyślnie włączone) i MA 25/120/200 (domyślnie wyłączone), każdą linię można włączać osobno; klasyfikacja setupów ★A+; zabezpieczenie anti-climax oznaczające wejścia, gdy cena odchyla się o ponad 1,8 ATR od EMA25.

Zalecana konfiguracja: wyłączyć słabe etykiety H1/DB i zostawić tylko silne sygnały (Trap / 2BR / MSS / OB).

## 2. HA Extreme Radar v1.4 (`ha-extreme-radar-v1.4.pine`)

Oscylator wartości skrajnych w podwykresie do wykrywania wyprzedanych dołków:

- Wynik skrajny = RSI14 (40%) + Stochastic (30%) + Williams %R 21 (30%)
- −35 wczesne ostrzeżenie, −40 „golden pit”, +40 przegrzanie
- Potwierdzenie po prawej stronie: odwrócenie Heikin-Ashi, pinbar i wykrywanie trapów
- Filtr bliskości EMA100/200

Sugerowane progi dla interwałów (podwojenie interwału ≈ poluzowanie progu o 2 punkty):
1H −43 · 2H −42 · 4H −40 · 1D −36 · 1W −32. Strona przegrzania nie musi być symetryczna; +43 dobrze działa na 2H.

## Użycie

1. Otwórz TradingView → Pine Editor
2. Wklej całą zawartość dowolnego pliku `.pine`
3. „Dodaj do wykresu”

Pomysł na połączenie: radar mówi ci, *gdzie* (cena spadła już wystarczająco), a Truth System mówi ci, *kiedy* (silny słupek sygnałowy z wolumenem). Słaba zielona/czerwona świeca to nie odwrócenie — poczekaj.

## Zastrzeżenie

Wyłącznie do celów badawczych i edukacyjnych. To nie jest porada finansowa. Wskaźniki nie przewidują przyszłości; zawsze zarządzaj swoim ryzykiem.

## Licencja

MIT
