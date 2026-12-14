# PROMPT 紀錄 (Prompt Log)

本檔案依據 `GEMINI.md` 規範（規則 A），完整記錄本專案從頭到尾所有使用過與未來出現的 Prompts。

---

## #1 — 2026-12-14 11:22 (UTC+8)
```text
git clone https://github.com/vicabon/fitness_factory.git的所有最新程式碼
```
- **執行摘要**：拉取 `vicabon/fitness_factory` 最新 `main` 分支（commit `bd2a4a1`）至工作目錄。

---

## #2 — 2026-12-14 11:28 (UTC+8)
```text
完全遵造GEMINI.md 剛剛看有些老師教授"輕流動"也被標記為"流動" 請只限定教授過"流動瑜珈"才標記"流動" 先列出目前有標記"流動"的老師且目前課程有包含"流動"卻非"流動瑜珈" 等我指令刪除這些老師"流動"的標記
```
- **執行摘要**：盤點 `teachers.json` 與 `index.html`（並交叉比對 Git 歷史 98 筆課表紀錄），列出 14 位被標記為「流動」但目前僅教授「輕流動」而非「流動瑜珈」的老師名單，並產出符合 AI 六層驗證框架與手機響應式設計的 Markdown / HTML 報告，等待使用者進一步指令再執行刪除與規則修改。

---

## #3 — 2026-12-14 11:32 (UTC+8)
```text
正確  請開始實作並更新到github
```
- **執行摘要**：
  1. 修改 `generate.py` 第 53 行，限定僅課程名稱包含 `流動瑜珈` 時才自動標記 `流動`。
  2. 從 `teachers.json` 刪除 14 位僅教「輕流動」老師的 `流動` 標籤，並同步更新 `index.html` 內嵌之 `TEACHERS_DATA`。
  3. 執行 9/9 單元測試與資料一致性驗證（100% 通過），產出 `.md` / `.html` 實作與驗證報告。
  4. 依使用者指示執行 `git add`、`git commit` 與 `git push` 更新至 GitHub。
