# 🌊 Marée · Données Vivantes

### *Visualisation des marées en temps réel — phases lunaires et dynamique Terre-Lune*

> Une application web monopage (HTML unique) affichant les données de marée en direct pour plus de 60 villes côtières chinoises, avec phases lunaires animées et position relative Terre-Lune.

![Aperçu](https://img.shields.io/badge/demo-live-06b6d4?style=for-the-badge)
![Licence](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Aucun build](https://img.shields.io/badge/zero--build-pure_HTML-orange?style=for-the-badge)

---

## Fonctionnalités

- 🗺️ **60+ villes côtières** — couverture complète du littoral chinois
- 📈 **Graphique de marée 24h** — propulsé par Chart.js
- 🌕 **Phase lunaire en temps réel** — calcul algorithmique avec canvas animé
- 🌍 **Visualisation Terre-Lune** — position de la Lune relative à la ville choisie
- ⚡ **Aucune compilation** — ouvrez `index.html` dans n'importe quel navigateur

## Démarrage Rapide

```bash
# Cloner
git clone https://github.com/YOUR_USERNAME/tide-app.git
cd tide-app

# Ouvrir directement (aucun serveur nécessaire)
open index.html

# Ou servir localement
python -m http.server 8080
# → http://localhost:8080
```

## Source de Données

Les données de marée proviennent de l'[API TideTimes Global](https://tidetimesglobal.com) :

```
GET https://tidetimesglobal.com/api/tide?location={id}&date={YYYYMMDD}
```

## Pile Technique

| Couche | Technologie |
|--------|-------------|
| Structure | HTML5 pur |
| Style | CSS3 (variables, animations) |
| Graphiques | Chart.js (CDN) |
| Polices | Google Fonts (Syne + Space Mono) |
| API Marées | TideTimes Global |

## Architecture

Application monopage avec CSS et JavaScript embarqués :

```
index.html
├── <style>         Variables CSS et styles des composants
├── <body>         hero → chart → forecast → earth-moon → moon
└── <script>
    ├── init()              Sélecteur de ville, particules, lune, terre-lune
    ├── loadCityData()     Récupérer les données de marée depuis l'API
    ├── updateUI()          Mettre à jour le niveau, statut, cartes de prévision
    ├── createOrUpdateChart()  Courbe de marée Chart.js
    ├── initMoonPhase()     Calcul et rendu de la phase lunaire
    └── updateEarthMoon()   Position orbitale Terre-Lune
```

## Algorithme de Phase Lunaire

```javascript
const synodicMonth = 29.530588853; // jours
const refNewMoon = new Date('2000-01-06T18:14:00Z');
const phase = (daysSince % synodicMonth) / synodicMonth;
// 0 = Nouvelle Lune, 0.25 = Premier Quartier, 0.5 = Pleine Lune, 0.75 = Dernier Quartier
```

---

## Autres Langues

- [English](README.md)
- [中文](README-zh.md)
- [Deutsch](README-de.md)
- [日本語](README-ja.md)
- [Español](README-es.md)

---

Licence : MIT © 2026
