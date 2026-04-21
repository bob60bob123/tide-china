# 🌊 Tide · Living Data

### *Real-time tide visualization with moon phase & Earth-Moon dynamics*

> A single-file HTML web app showing live tidal data for 60+ Chinese coastal cities, animated moon phases, and Earth-Moon relative position.

![Preview](https://img.shields.io/badge/demo-live-06b6d4?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![No Build](https://img.shields.io/badge/zero--build-pure_HTML-orange?style=for-the-badge)

---

## 🌍 Read in Your Language

| Language | File |
|----------|------|
| 🌐 **English** (main) | `README.md` |
| 🇨🇳 简体中文 | [README-zh.md](README-zh.md) |
| 🇫🇷 Français | [README-fr.md](README-fr.md) |
| 🇩🇪 Deutsch | [README-de.md](README-de.md) |
| 🇯🇵 日本語 | [README-ja.md](README-ja.md) |
| 🇪🇸 Español | [README-es.md](README-es.md) |

---

## Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/tide-app.git
cd tide-app

# Open directly (no server needed)
open index.html

# Or serve locally
python -m http.server 8080
# → http://localhost:8080
```

## Features

- 🗺️ **60+ coastal cities** — full coverage of China's coastline
- 📈 **24-hour tide chart** — powered by Chart.js
- 🌕 **Real-time moon phase** — algorithmically computed with animated canvas
- 🌍 **Earth-Moon visualization** — shows the Moon's position relative to your selected location
- ⚡ **Zero build step** — open `index.html` in any browser

## Data Source

Tidal data is fetched from the [TideTimes Global API](https://tidetimesglobal.com):

```
GET https://tidetimesglobal.com/api/tide?location={id}&date={YYYYMMDD}
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | Pure HTML5 |
| Styling | CSS3 (variables, animations) |
| Charts | Chart.js (CDN) |
| Fonts | Google Fonts (Syne + Space Mono) |
| Tide API | TideTimes Global |

## Architecture

Single-file app with inline CSS and JavaScript, organized into logical modules:

```
index.html
├── <style>         CSS variables & component styles
├── <body>          hero → chart → forecast → earth-moon → moon
└── <script>
    ├── init()           City selector, particles, moon, earth-moon
    ├── loadCityData()   Fetch tide data from API
    ├── updateUI()       Update tide level, status, forecast cards
    ├── createOrUpdateChart()  Chart.js tide curve
    ├── initMoonPhase()  Moon phase calculation & rendering
    └── updateEarthMoon()  Earth-Moon orbital position
```

## Moon Phase Algorithm

```javascript
const synodicMonth = 29.530588853; // days
const refNewMoon = new Date('2000-01-06T18:14:00Z');
const phase = (daysSince % synodicMonth) / synodicMonth;
// 0 = New Moon, 0.25 = First Quarter, 0.5 = Full Moon, 0.75 = Last Quarter
```

---

License: MIT © 2026
