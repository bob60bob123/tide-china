# 🌊 潮汐 · 活着的数据

### *实时潮汐可视化 — 月相与地月动力学*

> 一个单文件 HTML Web 应用，展示中国 60+ 沿海城市的实时潮汐数据、动画月相、和地月相对位置。

![预览](https://img.shields.io/badge/demo-live-06b6d4?style=for-the-badge)
![许可证](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![零构建](https://img.shields.io/badge/zero--build-pure_HTML-orange?style=for-the-badge)

---

## 功能特点

- 🗺️ **60+ 沿海城市** — 覆盖中国全线海岸
- 📈 **24 小时潮汐图** — 由 Chart.js 渲染
- 🌕 **实时月相** — 算法计算 + Canvas 动画渲染
- 🌍 **地月可视化** — 展示月球相对于所选城市的位置
- ⚡ **零构建** — 直接用浏览器打开 `index.html`

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/tide-app.git
cd tide-app

# 直接打开（无需服务器）
start index.html

# 或本地服务
python -m http.server 8080
# → http://localhost:8080
```

## 数据来源

潮汐数据来自 [TideTimes Global API](https://tidetimesglobal.com)：

```
GET https://tidetimesglobal.com/api/tide?location={城市ID}&date={YYYYMMDD}
```

## 技术栈

| 层级 | 技术 |
|------|------|
| 结构 | 纯 HTML5 |
| 样式 | CSS3（变量、动画）|
| 图表 | Chart.js（CDN）|
| 字体 | Google Fonts（Syne + Space Mono）|
| 潮汐 API | TideTimes Global |

## 架构

单文件应用，内嵌 CSS 和 JavaScript，按逻辑模块组织：

```
index.html
├── <style>         CSS 变量和组件样式
├── <body>          hero → chart → forecast → earth-moon → moon
└── <script>
    ├── init()           城市选择器、粒子、月相、地月
    ├── loadCityData()   从 API 获取潮汐数据
    ├── updateUI()       更新潮位、状态、预报卡片
    ├── createOrUpdateChart()  Chart.js 潮汐曲线
    ├── initMoonPhase()  月相计算与渲染
    └── updateEarthMoon()  地月轨道位置
```

## 月相算法

```javascript
const synodicMonth = 29.530588853; // 朔望月天数
const refNewMoon = new Date('2000-01-06T18:14:00Z');
const phase = (daysSince % synodicMonth) / synodicMonth;
// 0 = 新月, 0.25 = 上弦月, 0.5 = 满月, 0.75 = 下弦月
```

---

## 其他语言

- [English](README.md)
- [Français](README-fr.md)
- [Deutsch](README-de.md)
- [日本語](README-ja.md)
- [Español](README-es.md)

---

许可证：MIT © 2026
