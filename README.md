# 1220 臺中民俗總會跳繩｜賽事行政專案

本專案用於管理 **115年臺中市體育總會民俗體育委員會主委盃民俗體育運動錦標賽**（2026/12/20）之參賽家長同意書製作與進階文書校稿。

## 目錄結構（去識別化說明）
- `報名表.pdf`：原始賽事報名表（本機保管，不進 Git）
- `1220跳繩比賽家長同意書_全體.docx`：可編輯 Word 總檔（5 頁，本機保管，不進 Git）
- `1220跳繩比賽家長同意書_全體.pdf`：合併總檔 PDF（5 頁，本機保管，不進 Git）
- `個人同意書/`：5 份個人獨立 PDF（本機保管，不進 Git）
- `校稿報告_20261207.md`：去識別化三方校稿與版面實測報告
- `rdq/`：RDQ 需求規格卡留存目錄
- `AGENTS.md` / `ANTIGRAVITY.md` / `handoff.md`：Antigravity 2 專案規範與交接紀錄

## 最後校稿指令（`doc-final-proofread`）
```powershell
python "C:\Users\ccps\.gemini\config\skills\doc-final-proofread\scripts\audit_doc.py" "1220跳繩比賽家長同意書_全體.pdf" --docx "1220跳繩比賽家長同意書_全體.docx" --split-dir "個人同意書"
```
