# 1220 臺中民俗總會跳繩賽務專案 - AGENTS.md

## 專案資訊
- 專案名稱：1220 臺中民俗總會跳繩（115年臺中市體育總會民俗體育委員會主委盃民俗體育運動錦標賽）
- 專案用途：賽事報名資料整理與參賽家長同意書製作、校稿與歸檔
- 主要工作目錄：`g:\我的雲端硬碟\1220台中民俗總會跳繩`
- GitHub Repo：https://github.com/asc103138/doc-final-proofread（公開儲存庫；含學生個資之 PDF/DOCX/rdq 已列入 `.gitignore`）

## Obsidian 關聯筆記
- Vault 路徑：尚未偵測到本機 Obsidian Vault（如需同步請補填路徑）
- 專案駕駛艙：待建立

## 工作與安全規則
- 回應使用繁體中文（台灣）。
- 開工時讀本檔、讀 `handoff.md`、檢查 Git 狀態。
- 收工時更新 `handoff.md`，檢查 `git diff` 後僅精準 stage 無個資之專案檔案。
- 絕不 commit API Key、Token、密碼或學生個資（報名表、同意書 `.pdf`/`.docx` 已透過 `.gitignore` 隔離）。
- 文件與報告僅記錄學生代號（如 `S01 王○○`），不在版本控制檔案或報告中儲存學生真名。
- **全域最後校稿規範（`doc-final-proofread`）**：凡產出或修改 `.docx` / `.pdf` 行政文件成品，交付前必須執行 `C:\Users\ccps\.gemini\config\skills\doc-final-proofread\scripts\audit_doc.py` 驗證三方一致、安全邊界、手寫空間與全半形標點。
- **全域教材審查規範**：凡涉及生成考卷、學習單、教學簡報或教材，必須嚴格落實三階段審查，通過自我檢測並隨附審查報告後始得輸出交付。
