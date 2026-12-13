# CLAUDE.md

開始任何工作前，先讀 `docs/交接說明_20261214.md`（功能清單、已知問題、測試做法、重構計畫、不可改變的使用者決定）。

- 回覆與介面文字用台灣繁體中文；醫學專有名詞保留英文。
- 網站由 `main` 分支的 `index.html` 直接發布到 GitHub Pages：改完要先跑測試再推送。
- 使用者的 Anthropic API key 只存在瀏覽器 localStorage，絕不能寫進任何檔案或提交。
- 保留現有 localStorage 鍵名（`lt_*`）的相容性。
