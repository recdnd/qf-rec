# qf · journal

## 2026-07-28 · 初建

- 起因：PD+FC 手機填表斷點。三層方案（文字替換 / password manager / quick-fill 頁）之第三層。
- shape：08-single-page-tool 變體 — 資料不進 repo（T0/T1 個資），SoT 在裝置 localStorage。
- mode：01 lab instrument。desktop `index.html` + 獨立 `mobile/index.html`。
- hosting：GH Pages public（Rec 裁定 2026-07-28；頁面零個資故 public 成立）+ CNAME `qf.rec.ooo`。
- PWA：manifest + sw（network-first, cache fallback）。icons 空缺 — 之後補 `qf32.png`。
- 種子資料在 PD+FC 私庫 `human/quick_fill/qf_seed.json`，經剪貼簿/AirDrop 過渡到手機，永不進本 repo。
