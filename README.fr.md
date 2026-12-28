# Indicateurs Pine — Truth System & HA Extreme Radar

Deux indicateurs TradingView en Pine Script v6, conçus pour le trading en price action sur les perpétuels crypto et actions américaines. Maintenu par cash99696.

[English](README.md) · [中文](README.zh-CN.md) · [Deutsch](README.de.md) · Français · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

## 🤝 Ouvert à la communauté — construisons-le ensemble

Ce projet n'a pas vocation à être maintenu par une seule personne. Que vous tradiez, codiez, testiez ou traduisiez, vous êtes chaleureusement invité à améliorer ces indicateurs : affiner la logique, partager des exemples de graphiques (échecs inclus), apporter des notes de backtest, enrichir la boîte à outils ou améliorer la documentation. Nous apprenons en contribuant, en nous inspirant les uns des autres et en partageant nos expériences ouvertement.

Voir **[CONTRIBUTING.md](CONTRIBUTING.md)** pour participer.


## 1. Truth System V5.5 (`truth-system-v5.5.pine`, recommandé)

Superposition épurée et profondément optimisée sur le graphique principal, fusionnant trois approches. La V5.1 (`truth-system-v5.1.pine`) est conservée pour comparaison et retour arrière.

- **Price action de Brooks** — cycle de marché et Always-In (les ranges à fort chevauchement basculent automatiquement en TR bidirectionnel), H2/L2 et drapeaux haussiers/baissiers symétriques (PA_Agent), marques d'échec de Follow-Through, MA Gap Bar (MAG) 20 barres en alerte de fin de tendance, objectifs Measured Move calculés sur la vraie jambe d'impulsion de 5 barres
- **SMC** — Sweep + MSS (y compris les forts retournements en une barre à mèche), retests d'order blocks institutionnels avec validation « partir d'abord, retester ensuite » et anti-perforation profonde, zones FVG effacées automatiquement une fois comblées
- **VSA** — analyse volume-amplitude, coloration des bougies selon le RVOL (seuil 1,8), marques de volume d'arrêt

Extras : moyennes affichées (EMA 24/360, MA 16/200) découplées de la base structurelle interne (EMA 24/120/200) avec repli pour les symboles 1W/1D à historique court ; force du Squeeze et des order blocks mesurée sur une base longue ATR(50) ; classement ★A+ des setups ; garde anti-climax au-delà de 1,8 ATR de la ligne rapide ; priorité des labels, anti-chevauchement et cooldown pour un graphique lisible.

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
