# Indicadores Pine — Truth System & HA Extreme Radar

Dos indicadores de TradingView en Pine Script v6, creados para operar price action en perpetuos de cripto y acciones de EE. UU. Mantenido por cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · Español · [Italiano](README.it.md) · [Polski](README.pl.md)

## 🤝 Abierto a la comunidad — construyámoslo juntos

Este proyecto no está pensado para ser mantenido por una sola persona. Si operas, programas, pruebas o traduces, estás cordialmente invitado a mejorar estos indicadores: perfeccionar la lógica, compartir ejemplos de gráficos (incluidos los fallos), aportar notas de backtest, ampliar la caja de herramientas o mejorar la documentación. Aprendemos contribuyendo, aprendiendo unos de otros y compartiendo la experiencia abiertamente.

Consulta **[CONTRIBUTING.md](CONTRIBUTING.md)** para participar.


## 1. Truth System V5.5 (`truth-system-v5.5.pine`, recomendado)

Superposición simplificada y profundamente optimizada en el gráfico principal, que fusiona tres enfoques. La V5.1 (`truth-system-v5.1.pine`) se conserva para comparación y reversión.

- **Price action de Brooks** — ciclo de mercado y Always-In (los rangos de alto solapamiento cambian automáticamente a TR bidireccional), H2/L2 y banderas alcistas/bajistas simétricas (PA_Agent), marcas de fallo de Follow-Through, MA Gap Bar (MAG) de 20 barras como aviso de fin de tendencia, objetivos Measured Move desde la pierna de impulso real de 5 barras
- **SMC** — Sweep + MSS (incluidas reversiones fuertes de una sola barra con mecha), retests de order blocks institucionales con validación «salir primero, retestear después» y antiperforación profunda, zonas FVG que se borran automáticamente al rellenarse
- **VSA** — análisis de volumen y rango, coloración de velas según RVOL (umbral 1,8), marcas de volumen de frenado

Extras: medias mostradas (EMA 24/360, MA 16/200) desacopladas de la base estructural interna (EMA 24/120/200) con respaldo para símbolos 1W/1D de historial corto; fuerza de Squeeze y order blocks medida contra una base larga ATR(50); clasificación ★A+ de setups; protección anti-clímax más allá de 1,8 ATR de la línea rápida; prioridad de etiquetas, anti-solapamiento y enfriamiento para un gráfico limpio.

## 2. HA Extreme Radar v1.4 (`ha-extreme-radar-v1.4.pine`)

Oscilador de valores extremos en subgráfico para detectar suelos sobrevendidos:

- Puntuación extrema = RSI14 (40 %) + Estocástico (30 %) + Williams %R 21 (30 %)
- −35 alerta temprana, −40 «golden pit», +40 sobrecalentado
- Confirmación por la derecha mediante giro Heikin-Ashi, pinbar y detección de trampas
- Filtro de proximidad a EMA100/200

Umbrales sugeridos por temporalidad (duplicar la temporalidad ≈ relajar el umbral 2 puntos):
1H −43 · 2H −42 · 4H −40 · 1D −36 · 1W −32. El lado de sobrecalentamiento no necesita ser simétrico; +43 funciona bien en 2H.

## Uso

1. Abrir TradingView → Pine Editor
2. Pegar el contenido completo de cualquiera de los archivos `.pine`
3. «Añadir al gráfico»

Idea de combinación: el radar te dice *dónde* (el precio ya ha caído lo suficiente) y el Truth System te dice *cuándo* (una barra de señal fuerte con volumen). Una vela verde/roja débil no es una reversión: espera.

## Aviso legal

Solo con fines de investigación y educación. No es asesoramiento financiero. Los indicadores no predicen el futuro; gestiona siempre tu riesgo.

## Licencia

MIT
