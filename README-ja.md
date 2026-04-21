# 🌊 潮汐 · 生きているデータ

### *リアルタイム潮汐可視化 — 月相と地球・月ダイナミクス*

> 中国の60以上の沿岸都市のリアルタイム潮汐データ、月の満ち欠けアニメーション、地球・月相対位置を表示するゼロ依存の単一HTML Webアプリ。

![プレビュー](https://img.shields.io/badge/demo-live-06b6d4?style=for-the-badge)
![ライセンス](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![ビルド不要](https://img.shields.io/badge/zero--build-pure_HTML-orange?style=for-the-badge)

---

## 機能

- 🗺️ **60以上の沿岸都市** — 中国全沿岸をカバー
- 📈 **24時間潮汐チャート** — Chart.js 使用
- 🌕 **リアルタイム月相** — アルゴリズム計算 + Canvasアニメーション
- 🌍 **地球・月の可視化** — 選択した都市に対する月の位置を表示
- ⚡ **ビルド不要** — `index.html` をブラウザで直接開くだけ

## クイックスタート

```bash
# クローン
git clone https://github.com/YOUR_USERNAME/tide-app.git
cd tide-app

# 直接開く（サーバー不要）
open index.html

# またはローカルサーバー
python -m http.server 8080
# → http://localhost:8080
```

## データソース

潮汐データは [TideTimes Global API](https://tidetimesglobal.com) から取得：

```
GET https://tidetimesglobal.com/api/tide?location={id}&date={YYYYMMDD}
```

## 技術スタック

| レイヤー | 技術 |
|---------|------|
| 構造 | 純粋な HTML5 |
| スタイリング | CSS3（変数、アニメーション）|
| チャート | Chart.js（CDN）|
| フォント | Google Fonts（Syne + Space Mono）|
| 潮汐 API | TideTimes Global |

## アーキテクチャ

単一ファイルアプリ（CSS・JavaScript埋め込み）：

```
index.html
├── <style>         CSS変数とコンポーネントスタイル
├── <body>          hero → chart → forecast → earth-moon → moon
└── <script>
    ├── init()              都市選択器、粒子、月、地月
    ├── loadCityData()      APIから潮汐データを取得
    ├── updateUI()          潮位、状態、予報カード更新
    ├── createOrUpdateChart()  Chart.js潮汐曲線
    ├── initMoonPhase()     月相計算とレンダリング
    └── updateEarthMoon()   地球・月軌道位置
```

## 月相アルゴリズム

```javascript
const synodicMonth = 29.530588853; // 日数
const refNewMoon = new Date('2000-01-06T18:14:00Z');
const phase = (daysSince % synodicMonth) / synodicMonth;
// 0 = 新月, 0.25 = 上弦, 0.5 = 満月, 0.75 = 下弦
```

---

## 他の言語

- [English](README.md)
- [中文](README-zh.md)
- [Français](README-fr.md)
- [Deutsch](README-de.md)
- [Español](README-es.md)

---

ライセンス: MIT © 2026
