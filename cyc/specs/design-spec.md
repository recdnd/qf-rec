# qf · design spec

version: 0.1
last-updated: 2026-07-28
mode: 01 lab instrument（`derivatives/design-spec/01-mode-lab-instrument.md`）

## 不變式

- 白底 `#fff`、墨 `#000`、1px 實線邊、零圓角（mobile modal 22px 頂部圓角為唯一例外，ANTI_PATTERNS 33）。
- 紅只有一支：`#ff0000`，僅用於 status 文字與 clear 二段確認（警示語義）。
- Courier New 12px（mobile 13px）、字重 400、label lowercase 單字。
- hover 反白 `#000/#fff`；mobile 用 `:active` + vibrate 20ms。
- 全域 `transition: none`；scroll 永遠即時。
- 訊息第三人稱被動：`copied.` / `cleared.` / `n recorded.`，3 秒自清；無 alert/confirm/toast。
- 空狀態 = 單一淡 glyph `📃`，無句子。
- 桌機 viewport 鎖死，只有 `#list` 可捲。
- mobile 是獨立檔 `mobile/index.html`（`<head>` 硬重定向），非 responsive。

## 禁止回歸項

- 不加 onboarding / 教學副標 / placeholder 句。
- 不加 primary CTA、不給任何按鈕獨大。
- 不引入第二種語義色、不引入圓角、陰影（modal CRT glow `0 0 15px #000` 例外）。
- 匯入之外不新增任何把資料寫進 repo 的路徑。
