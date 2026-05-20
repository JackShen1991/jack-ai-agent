# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案說明

Jack 的個人日常 AI Agent，用於協助處理文件、產生簡報、搜尋網路，並透過 MCP 服務擴充能力。

## 已安裝的 Skills

### PPTX Skill
路徑：`skills/pptx/`

處理所有 PowerPoint 相關操作，包含建立、編輯、分析與內容擷取。使用前請閱讀：

- `skills/pptx/SKILL.md` — 核心流程與設計原則
- `skills/pptx/pptxgenjs.md` — 使用 PptxGenJS 從零建立簡報（注意：hex 顏色不可加 `#`）
- `skills/pptx/editing.md` — 編輯現有簡報的 unpack/edit/repack 流程

**輔助腳本**（路徑：`skills/pptx/scripts/`）：
- `add_slide.py` — 新增投影片到已解包的 PPTX 目錄
- `clean.py` — 移除未被參照的孤立檔案
- `thumbnail.py` — 產生縮圖格（需要 LibreOffice + pdftoppm，Windows 需另行安裝）
- `office/unpack.py` — 將 PPTX 解包為可編輯的 XML 目錄
- `office/pack.py` — 將 XML 目錄重新打包為 PPTX

**⚠️ Windows 注意事項**：`thumbnail.py` 依賴 LibreOffice 與 pdftoppm，在 Windows 上需額外安裝才能使用。核心的建立/編輯/讀取功能不受影響。
