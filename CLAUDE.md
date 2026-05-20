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

---

## 已安裝的 MCP 服務

MCP 設定檔：`config/mcp_servers.json`
環境變數範例：`.env.example`

### GitHub MCP
- **套件**：`@modelcontextprotocol/server-github`（透過 npx 執行）
- **傳輸方式**：stdio（本地子程序）
- **需要的環境變數**：`GITHUB_TOKEN`（GitHub Personal Access Token）
- **能做的事**：讀取 repo 內容、搜尋程式碼、建立/讀取 issue、管理 PR、取得 commit 記錄

**取得 GitHub Token：** https://github.com/settings/tokens
需要的權限：`repo`、`read:org`

---

### DOCX Skill
路徑：`skills/docx/`

處理所有 Word 文件操作，包含建立、編輯（含追蹤修訂）與內容擷取。使用前請閱讀：

- `skills/docx/SKILL.md` — 核心流程與設計原則

**輔助腳本**（路徑：`skills/docx/scripts/`）：
- `accept_changes.py` — 接受文件中的追蹤修訂
- `comment.py` — 新增/管理文件批註
- `office/unpack.py` — 將 DOCX 解包為可編輯的 XML 目錄
- `office/pack.py` — 將 XML 目錄重新打包為 DOCX

---

### XLSX Skill
路徑：`skills/xlsx/`

處理所有 Excel 試算表操作，包含建立、編輯與資料分析。使用前請閱讀：

- `skills/xlsx/SKILL.md` — 核心流程與設計原則

**輔助腳本**（路徑：`skills/xlsx/scripts/`）：
- `recalc.py` — 觸發試算表重新計算公式
- `office/unpack.py` — 將 XLSX 解包為可編輯的 XML 目錄
- `office/pack.py` — 將 XML 目錄重新打包為 XLSX

---

### PDF Skill
路徑：`skills/pdf/`

處理 PDF 讀取、表單填寫與內容分析。使用前請閱讀：

- `skills/pdf/SKILL.md` — 核心流程
- `skills/pdf/forms.md` — 可填寫表單的操作指南
- `skills/pdf/reference.md` — 技術參考文件

**輔助腳本**（路徑：`skills/pdf/scripts/`）：
- `convert_pdf_to_images.py` — 將 PDF 轉換為圖片
- `fill_fillable_fields.py` — 填寫 PDF 表單欄位
- `fill_pdf_form_with_annotations.py` — 以標注方式填寫非互動式 PDF 表單
- `extract_form_field_info.py` / `extract_form_structure.py` — 擷取表單結構
- `check_fillable_fields.py` / `check_bounding_boxes.py` — 驗證表單欄位
- `create_validation_image.py` — 產生填寫結果的驗證圖片

**⚠️ Windows 注意事項**：`convert_pdf_to_images.py` 可能需要安裝 `poppler`，其他腳本通常只需 `pypdf` / `pymupdf` 套件。

---

### Frontend Design Skill
路徑：`skills/frontend-design/`

產製高品質、有個性的網頁介面（HTML/CSS/React），避免 AI 千篇一律的版面。使用前請閱讀：

- `skills/frontend-design/SKILL.md` — 設計流程、排版、色彩、動畫規範

**核心原則**：先決定設計風格（極簡、繁複、復古等），再動手寫程式碼。

---

### Canvas Design Skill
路徑：`skills/canvas-design/`

使用 HTML Canvas API 產製視覺化圖形與動畫。使用前請閱讀：

- `skills/canvas-design/SKILL.md` — Canvas 繪圖規範與字型使用指引
- `skills/canvas-design/canvas-fonts/` — 可用的字型資源

---

### Web Artifacts Builder Skill
路徑：`skills/web-artifacts-builder/`

建立可互動的獨立 Web 元件（單一 HTML 檔案，可直接在瀏覽器執行）。使用前請閱讀：

- `skills/web-artifacts-builder/SKILL.md` — 元件建立規範
