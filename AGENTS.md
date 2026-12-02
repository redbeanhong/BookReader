# 專案 AI 協作與 `redbean-flow` 引導規範

> 📌 **WorkFlow Template Version**: `redbean-flow v2.0.0` (Compatible with `Orca >= 1.4.271`)
> 本專案採用 `redbean-flow`（Orca 多代理工作流與四大支柱規範）。任何 AI Agent 在進行需求討論、草稿、拷問、產出 Spec、派工實作或收尾前，請優先讀取並遵守以下指引。

---

## 一、回覆語言與風格

- 回答、摘要、標題與文件註解一律使用**繁體中文**撰寫。
- 回答保持白話簡潔，避免冗長贅述。

---

## 二、個人工作區與專案四大支柱定位

1. **如何判斷專案名稱 (`BookReader`)**：
   - 執行 `git worktree list`，取**第一行（Main Worktree / 主 Repo）**的資料夾名稱作為 `BookReader`，**嚴禁**使用分支 worktree 的資料夾名。
2. **讀取個人工作區規範（必做）**：
   - 路徑：`D:/orca/MyWorkspace/BookReader_Doc/README.md`（專案補充）。
   - 設定檔：`D:/orca/MyWorkspace/BookReader_Doc/rb-flow.yml`（只寫要覆蓋全域 `D:/orca/MyWorkspace/_Global_Doc/rb-flow.yml` 的鍵）。
   - 若該目錄不存在，請提醒使用者執行 `rb-project-init`，從 `templates/_Project_Doc/` 冪等建立工作區骨架。
   - 開始進行草稿（`rb-draft`）、拷問（`rb-grill`）、拆單（`rb-to-spec`）、派工（`rb-implement`）、快速微調（`rb-quick`）或合併回收（`rb-merge` / `rb-cleanup`）前，**必須先讀取 `D:/orca/MyWorkspace/BookReader_Doc/README.md`**。
3. **讀取本專案四大支柱**：
   - **1. 鐵則（Iron Rules - 怎麼寫？）**：`.opencode/skills/rb-iron-rules/SKILL.md`（包含開發禁忌與自動化檢查指令；位置由 `rb-flow.yml` 的 `iron_rules` 決定）。
   - **2. 藍圖（Architecture - 目前怎樣？）**：`doc/arch/README.md` 與 `doc/arch/adr/`（模組職責與架構現況快查表；位置由 `rb-flow.yml` 的 `arch_dir` 決定）。
   - **3. 程式碼（Code - 實際是怎樣？）**：專案原始碼為唯一事實準則（Single Source of Truth）。
   - **4. 規格（Spec - 這次要完成什麼？）**：`specs/` 底下的 `YYYY-MM-DD-<摘要>-*.md`（可能在子資料夾；本次任務的實際路徑以待派工交接檔的「對應 Spec 路徑」為準）。

---

## 三、雙軌開發工作流與收尾守門員

- **標準通道（大功能 / 複雜變更）**：
  `rb-draft`（草稿確認關卡）➔ `rb-grill`（批次多輪拷問）➔ `rb-to-spec`（公私轉換與 `-a/-b` 拆單）➔ `rb-implement`（工頭開 Worktree 派發 `rb-tdd` ➔ `rb-arch-update` ➔ 獨立唯讀審核員 `rb-code-review` 產出 400 字審查包交人類裁決）➔ `rb-merge` ➔ `rb-cleanup`。
- **快速通道（`rb-quick` - 小微調 / In-Review 修補）**：
  免拷問與免拆單，但完工前**強制通過收尾三守門員**：
  1. 核對並遵守 `.opencode/skills/rb-iron-rules/SKILL.md`
  2. 執行專案自動化測試／語法檢查且全數通過（全綠）
  3. 執行 `rb-arch-update` 檢查並同步藍圖
