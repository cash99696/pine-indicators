# Indicateurs Pine — Truth System & HA Extreme Radar

Deux indicateurs TradingView en Pine Script v6, conçus pour le trading en price action sur les perpétuels crypto et actions américaines. Maintenu par cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · Français · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

## 1. Truth System V5.1 (`truth-system-v5.1.pine`)

Superposition sur le graphique principal fusionnant trois approches :

- **Price action de Brooks** — comptage H/L (H1/H2, L1/L2), barres de signal, 2BR (retournement en deux barres), configurations ii, setups de piège (trap)
- **SMC** — order blocks avec filtre de force (corps ≥ 0,45 ATR, amplitude ≥ 0,8 ATR, clôture ≥ 70 % de l'amplitude), sweep + MSS (market structure shift), détection de squeeze
- **VSA** — analyse volume-amplitude, coloration des bougies selon le RVOL (seuil 1,8)

Extras : EMA 25/120/200 (activées par défaut) et MA 25/120/200 (désactivées par défaut), chaque ligne activable individuellement ; classement ★A+ des setups ; garde anti-climax qui signale les entrées lorsque le prix s'écarte de plus de 1,8 ATR de l'EMA25.

Configuration recommandée : désactiver les labels faibles H1/DB et ne garder que les signaux forts (Trap / 2BR / MSS / OB).

## 2. HA Extreme Radar v1.4 (`ha-extreme-radar-v1.4.pine`)

Oscillateur de valeurs extrêmes en sous-graphique pour repérer les creux survendus :

- Score extrême = RSI14 (40 %) + Stochastique (30 %) + Williams %R 21 (30 %)
- −35 alerte précoce, −40 « golden pit », +40 surchauffe
- Confirmation côté droit par retournement Heikin-Ashi, pinbar et détection de piège
- Filtre de proximité EMA100/200

Seuils suggérés par unité de temps (doubler l'unité ≈ relâcher le seuil de 2 points) :
1H −43 · 2H −42 · 4H −40 · 1D −36 · 1W −32. Le côté surchauffe n'a pas besoin d'être symétrique ; +43 fonctionne bien en 2H.

## Utilisation

1. Ouvrir TradingView → Pine Editor
2. Coller l'intégralité du contenu de l'un des fichiers `.pine`
3. « Ajouter au graphique »

Idée d'association : le radar vous dit *où* (le prix a suffisamment baissé), le Truth System vous dit *quand* (une barre de signal forte avec du volume). Une bougie verte/rouge faible n'est pas un retournement — attendez.

## Avertissement

À des fins de recherche et d'éducation uniquement. Ceci n'est pas un conseil financier. Les indicateurs ne prédisent pas l'avenir ; gérez toujours votre risque.

## Licence

MIT
