# `BookReader` 架構藍圖（Architecture Blueprint）

> 本文件為 `BookReader`（阿豆看小說）的系統架構總覽與模組快查表（四大支柱之二：**【目前怎樣】**）。
> 當功能開發新增、刪除或修改了模組職責、公開介面、資料表或目錄結構時，請透過 `rb-arch-update` 同步更新本文件。

---

## 一、系統概觀與技術棧

- **專案名稱**：`BookReader`（阿豆看小說）
- **核心技術棧**：純前端靜態網頁（HTML5 + Vue 3 Global Build + Bootstrap 5.1.1 + SCSS/CSS）
- **主要進入點**：`index.html`、`js/main.js`
- **自動化測試指令**：目前為純前端靜態無建置專案，暫無自動化測試框架（基礎 JavaScript 語法檢查：`node --check js/main.js`，詳見 `.opencode/skills/rb-iron-rules/SKILL.md`）

---

## 二、目錄結構與模組職責快查表

| 目錄 / 模組路徑 | 核心職責說明 | 公開介面 / 關鍵檔案 |
| :--- | :--- | :--- |
| `index.html` | 應用程式單頁 HTML 結構（書籤 Modal、上傳與翻頁導覽列、章節內容渲染區） | `#app` Vue 掛載容器 |
| `js/main.js` | Vue 3 應用程式狀態與核心邏輯（FileReader 讀取 TXT、正規表示式章節解析、分頁切換、鍵盤翻頁快捷鍵、防拖放卡死） | `readBook`、`parseContent`、`changePage`、`updateOnePage`、`toggleBookmarkWin`、`handleKeyDown` |
| `js/vue3/` | Vue 3 本地靜態資源（Global Production Build） | `vue.global.prod.js` |
| `css/` | 樣式表與 Bootstrap 5.1.1 本地靜態資源 | `main.scss`、`main.css`、`bootstrap-5.1.1-dist/` |
| `images/` | 網站 Favicon 與圖片資源 | `icon_16.ico`、`icon_32.ico`、`icon_64.ico` |
| `specs/` | `redbean-flow` 正式實作規格 (`YYYY-MM-DD-<摘要>-a.md`) | 各次任務之目標與 Testing Seams |
| `doc/arch/` | 系統架構藍圖與子模組文件 | `README.md`、`adr/` |
| `.opencode/skills/rb-iron-rules/` | 專案開發鐵則與自動化檢查指令 | `SKILL.md` |

---

## 三、核心資料流與關鍵邊界（Seams）

- **檔案讀取與章節解析流**：使用者透過 `<input type="file">` 選取本地 UTF-8 文字檔 ➔ `FileReader.readAsText(file, "UTF-8")` 讀取字串 ➔ `parseContent(text)` 依章節標題正規表示式（如 `第X話/章/卷`、`01 標題` 等）切分為 `pages` 陣列（結構：`{ pageIndex, pageTitle, pageTxt }`）。
- **互動與導覽邊界**：透過導覽按鈕、書籤 Modal (`isBookmarkOpen`) 或鍵盤快捷鍵（`ArrowLeft` / `ArrowRight` 切換章節、`PageUp` / `PageDown` 捲動畫面 70% 高度）更新 `currentPage` 並捲動回頂部。
- **架構決策紀錄（ADR）**：重大的技術取捨請存放於 `doc/arch/adr/NNNN-<決策標題>.md`，並於下方列表索引：
  - *(尚無 ADR 紀錄)*
