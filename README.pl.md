# Wskaźniki Pine — Truth System & HA Extreme Radar

Dwa wskaźniki TradingView w Pine Script v6, stworzone do tradingu price action na kontraktach perpetual krypto i akcji amerykańskich. Opiekun: cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · Polski

## 🤝 Otwarte dla społeczności — budujmy to razem

Ten projekt nie ma być utrzymywany przez jedną osobę. Jeśli handlujesz, programujesz, testujesz lub tłumaczysz, serdecznie zapraszamy do ulepszania tych wskaźników: poprawiaj logikę, dziel się przykładami wykresów (w tym porażkami), przynoś notatki z backtestów, rozbudowuj zestaw narzędzi lub ulepszaj dokumentację. Uczymy się, wnosząc wkład, czerpiąc od siebie nawzajem i otwarcie dzieląc się doświadczeniem.

Jak wziąć udział, znajdziesz w **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## 1. Truth System V5.5 (`truth-system-v5.5.pine`, zalecany)

Odchudzona, głęboko zoptymalizowana nakładka na wykres główny łącząca trzy podejścia. V5.1 (`truth-system-v5.1.pine`) zachowano do porównania i wycofania zmian.

- **Price action Brooksa** — cykl rynku i Always-In (zakresy o głębokim nakładaniu automatycznie przełączają się na dwukierunkowe TR), H2/L2 i symetryczne flagi bycze/niedźwiedzie (PA_Agent), oznaczenia porażki Follow-Through, 20-słupkowy MA Gap Bar (MAG) jako ostrzeżenie końca trendu, cele Measured Move z prawdziwej 5-słupkowej nogi impulsu
- **SMC** — Sweep + MSS (w tym silne odwrócenia jednosłupkowe z knotem), retesty instytucjonalnych order blocków z walidacją „najpierw odejście, potem retest” i ochroną przed głębokim przebiciem, strefy FVG automatycznie usuwane po wypełnieniu
- **VSA** — analiza wolumenu i zakresu, kolorowanie świec według RVOL (próg 1,8), oznaczenia stopping volume

Dodatki: wyświetlane średnie (EMA 24/360, MA 16/200) oddzielone od wewnętrznej bazy strukturalnej (EMA 24/120/200) z zabezpieczeniem dla symboli 1W/1D o krótkiej historii; siła Squeeze i order blocków mierzona względem długiej bazy ATR(50); klasyfikacja setupów ★A+; zabezpieczenie anti-climax poza 1,8 ATR od szybkiej linii; priorytet etykiet, zapobieganie nakładaniu i cooldown dla czystego wykresu.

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
