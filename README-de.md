# 🌊 Tide · Lebendige Daten

### *Echtzeit-Gezeitenvisualisierung — Mondphasen & Erde-Mond-Dynamik*

> Eine abhängigkeitsfreie Single-File Web-App, die Echtzeit-Gezeitendaten für über 60 chinesische Küstenstädte anzeigt, mit animierten Mondphasen und Erde-Mond-Position.

![Vorschau](https://img.shields.io/badge/demo-live-06b6d4?style=for-the-badge)
![Lizenz](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Kein Build](https://img.shields.io/badge/zero--build-pure_HTML-orange?style=for-the-badge)

---

## Funktionen

- 🗺️ **60+ Küstenstädte** — vollständige Abdeckung der chinesischen Küste
- 📈 **24-Stunden-Gezeiten-Diagramm** — powered by Chart.js
- 🌕 **Echtzeit-Mondphase** — algorithmisch berechnet mit animiertem Canvas
- 🌍 **Erde-Mond-Visualisierung** — Position des Mondes relativ zur gewählten Stadt
- ⚡ **Kein Build-Schritt** — `index.html` direkt im Browser öffnen

## Schnellstart

```bash
# Klonen
git clone https://github.com/YOUR_USERNAME/tide-app.git
cd tide-app

# Direkt öffnen (kein Server nötig)
open index.html

# Oder lokal servieren
python -m http.server 8080
# → http://localhost:8080
```

## Datenquelle

Gezeitendaten werden von der [TideTimes Global API](https://tidetimesglobal.com) abgerufen:

```
GET https://tidetimesglobal.com/api/tide?location={id}&date={YYYYMMDD}
```

## Technologie-Stack

| Schicht | Technologie |
|---------|-------------|
| Struktur | Reines HTML5 |
| Styling | CSS3 (Variablen, Animationen) |
| Diagramme | Chart.js (CDN) |
| Schriften | Google Fonts (Syne + Space Mono) |
| Gezeiten-API | TideTimes Global |

## Architektur

Single-File App mit eingebettem CSS und JavaScript:

```
index.html
├── <style>         CSS-Variablen & Komponentenstile
├── <body>          hero → chart → forecast → earth-moon → moon
└── <script>
    ├── init()              Stadtauswahl, Partikel, Mond, Erde-Mond
    ├── loadCityData()      Gezeitendaten von der API abrufen
    ├── updateUI()          Wasserstand, Status, Vorhersagekarten aktualisieren
    ├── createOrUpdateChart()  Chart.js Gezeitenkurve
    ├── initMoonPhase()     Mondphasen-Berechnung & Rendering
    └── updateEarthMoon()   Erde-Mond-Umlaufposition
```

## Mondphasen-Algorithmus

```javascript
const synodicMonth = 29.530588853; // Tage
const refNewMoon = new Date('2000-01-06T18:14:00Z');
const phase = (daysSince % synodicMonth) / synodicMonth;
// 0 = Neumond, 0.25 = Erstes Viertel, 0.5 = Vollmond, 0.75 = Letztes Viertel
```

---

## Andere Sprachen

- [English](README.md)
- [中文](README-zh.md)
- [Français](README-fr.md)
- [日本語](README-ja.md)
- [Español](README-es.md)

---

Lizenz: MIT © 2026
