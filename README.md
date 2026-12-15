# 手寫字體與筆畫變形

機器學習作業八的個人倉庫。這裡放了我手寫的工整與潦草字跡，打包成兩套可安裝的字型，並搭配網頁展示同筆畫的變形動畫。

> **線上展示**：[https://jheng-liang-lin.github.io/ml2026f-hw8/](https://jheng-liang-lin.github.io/ml2026f-hw8/)

## 專案內容

- **手寫資料集**：放在 `font_dataset/`，包含英文數字、千字文、注音符號、平假名與片假名、其他共 5 份稿紙，總計 1,693 組（3,386 張）工整與潦草配對的 SVG。
- **自製字型檔**：放在 `fonts/`，包含工整字型 `Afont115598097.ttf` 與潦草字型 `Merge.ttf`，可以直接在網頁上打字試用，也可以下載安裝到電腦。
- **展示網頁檔**：由 `index.html`、`config.js` 與 `css/`、`js/` 組成，用來瀏覽各分類字跡、測試兩套字型，以及播放工整轉潦草的筆畫變形動畫。

## 授權與工具

這裡的手寫 SVG 與兩個字型檔皆採用 **SIL Open Font License 1.1（OFL-1.1）** 授權，詳細條文見 [`LICENSE`](./LICENSE)。

展示網頁使用課程提供的 **Morphing** 模板，動畫部分則透過 CDN 載入 **GSAP** 與 **MorphSVGPlugin**。
