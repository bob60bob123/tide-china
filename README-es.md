# 🌊 Marea · Datos Vivos

### *Visualización de mareas en tiempo real — fases lunares y dinámica Tierra-Luna*

> Una aplicación web HTML de archivo único sin dependencias que muestra datos de mareas en vivo para más de 60 ciudades costeras chinas, con fases lunares animadas y posición relativa Tierra-Luna.

![Vista previa](https://img.shields.io/badge/demo-live-06b6d4?style=for-the-badge)
![Licencia](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Sin compilación](https://img.shields.io/badge/zero--build-pure_HTML-orange?style=for-the-badge)

---

## Características

- 🗺️ **60+ ciudades costeras** — cobertura completa de la costa china
- 📈 **Gráfico de mareas de 24h** — impulsado por Chart.js
- 🌕 **Fase lunar en tiempo real** — calculada algorítmicamente con canvas animado
- 🌍 **Visualización Tierra-Luna** — posición de la Luna relativa a la ciudad seleccionada
- ⚡ **Sin compilación** — abre `index.html` en cualquier navegador

## Inicio Rápido

```bash
# Clonar
git clone https://github.com/YOUR_USERNAME/tide-app.git
cd tide-app

# Abrir directamente (no necesita servidor)
open index.html

# O servir localmente
python -m http.server 8080
# → http://localhost:8080
```

## Fuente de Datos

Los datos de mareas se obtienen de la [API TideTimes Global](https://tidetimesglobal.com):

```
GET https://tidetimesglobal.com/api/tide?location={id}&date={YYYYMMDD}
```

## Pila Tecnológica

| Capa | Tecnología |
|------|------------|
| Estructura | HTML5 puro |
| Estilos | CSS3 (variables, animaciones) |
| Gráficos | Chart.js (CDN) |
| Fuentes | Google Fonts (Syne + Space Mono) |
| API de Mareas | TideTimes Global |

## Arquitectura

Aplicación de archivo único con CSS y JavaScript incrustados:

```
index.html
├── <style>         Variables CSS y estilos de componentes
├── <body>          hero → chart → forecast → earth-moon → moon
└── <script>
    ├── init()              Selector de ciudad, partículas, luna, tierra-luna
    ├── loadCityData()      Obtener datos de mareas desde la API
    ├── updateUI()          Actualizar nivel, estado, tarjetas de previsión
    ├── createOrUpdateChart()  Curva de marea Chart.js
    ├── initMoonPhase()     Cálculo y renderizado de fase lunar
    └── updateEarthMoon()   Posición orbital Tierra-Luna
```

## Algoritmo de Fase Lunar

```javascript
const synodicMonth = 29.530588853; // días
const refNewMoon = new Date('2000-01-06T18:14:00Z');
const phase = (daysSince % synodicMonth) / synodicMonth;
// 0 = Luna Nueva, 0.25 = Primer Cuarto, 0.5 = Luna Llena, 0.75 = Último Cuarto
```

---

## Otros Idiomas

- [English](README.md)
- [中文](README-zh.md)
- [Français](README-fr.md)
- [Deutsch](README-de.md)
- [日本語](README-ja.md)

---

Licencia: MIT © 2026
