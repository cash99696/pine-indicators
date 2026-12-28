# Indicadores Pine — Truth System & HA Extreme Radar

Dos indicadores de TradingView en Pine Script v6, creados para operar price action en perpetuos de cripto y acciones de EE. UU. Mantenido por cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · Español · [Italiano](README.it.md) · [Polski](README.pl.md)

## 1. Truth System V5.1 (`truth-system-v5.1.pine`)

Superposición en el gráfico principal que fusiona tres enfoques:

- **Price action de Brooks** — conteo H/L (H1/H2, L1/L2), barras de señal, 2BR (reversión de dos barras), patrones ii, setups de trampa (trap)
- **SMC** — order blocks con filtro de fuerza (cuerpo ≥ 0,45 ATR, rango ≥ 0,8 ATR, cierre ≥ 70 % del rango), sweep + MSS (market structure shift), detección de squeeze
- **VSA** — análisis de volumen y rango, coloración de velas según RVOL (umbral 1,8)

Extras: EMA 25/120/200 (activadas por defecto) y MA 25/120/200 (desactivadas por defecto), cada línea se puede activar por separado; clasificación ★A+ de setups; protección anti-clímax que marca las entradas cuando el precio se desvía más de 1,8 ATR de la EMA25.

Configuración recomendada: desactivar las etiquetas débiles H1/DB y quedarse solo con las señales fuertes (Trap / 2BR / MSS / OB).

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
