# qf

device-local quick-fill panel. `qf.rec.ooo`

一排「欄名＋值＋📃」，點列即複製，切 App 貼上。給手機填求職表用（PD+FC 行動端第三層）。

- 頁面零內建資料；`📥import` 貼 JSON → 存裝置 localStorage，不上傳、不同步。
- 支援長文（自己PR / 志望動機），這是文字替換層放不下的。
- 離線可用（PWA）。手機請「加入主畫面」。
- schema 與匯入格式：`cyc/specs/data-model.md`。

deploy: GH Pages，push 即發（`rituals/自動push.command`）。
