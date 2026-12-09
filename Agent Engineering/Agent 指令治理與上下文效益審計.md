# Agent 指令治理與上下文效益審計

## 第一部分：中文翻譯

審查此 Repository 中所有未結構化、面向 Agent 的文字內容（包括 AGENTS.md、Skills、Cursor Rules、架構／規格 Markdown 文件），並盡可能以可執行程式碼、型別、Lint 規則及測試取代這些文字。接著，透過實證方式驗證哪些文字確實值得占用上下文視窗。

### 1. 盤點（Inventory）

列出每一份文件、規則及 Skill 檔案，記錄其位元組大小，並將每項聲明分類為：

- **重述程式碼或型別（Restates code or types）：** 刪除。
- **可透過機制強制執行（Mechanically enforceable）：** 將其轉換為 Linter、編譯器檢查、具型別的 API 或測試，接著刪除原有文字規範。
- **不可化約的判斷事項（Irreducible judgment call）：** 列為候選保留項目，但只有在內容精簡時才予以保留。

### 2. 精簡並落實強制機制（Prune and enforce）

優先將可強制執行的規則移入 CI、Lint 或測試中，再刪除已失去必要性的文字規範；根目錄的指令文件應精簡到只保留自動化檢查無法涵蓋的內容。

### 3. 保留任何指令或 Skill 之前，先執行盲測消融評估（Run a blinded ablation eval）

- 從此 Repository 中挑選 1 至 2 項具代表性的真實任務，並為其制定客觀評分規準與壓力測試。
- 在執行實驗前，預先登記刪減規則（例如：除非較大的文字集合在中位數分數上至少高出 2 分，否則刪除較大的文字集合）。
- 在乾淨的 Commit 上，針對每種實驗條件執行 3 次全新且彼此隔離的重複實驗；不同條件之間**唯一允許的差異是正在測試的文字內容**：
  - **A：** 目前完整的指令與 Skills。
  - **B：** 僅保留領域專屬指令。
  - **C：** 僅保留最精簡的根目錄指令（0 個 Skills／額外文件）。
- 稽核實驗逐字紀錄中的資訊洩漏情況，確認哪些檔案實際上曾被開啟，而不只是存在於系統提示詞中。
- 將分支名稱、Commit SHA 與備註移除後，只根據盲測的程式碼差異及建置產物評分；評分應由獨立的評審模型與自動化探測測試共同完成。

### 4. 回報並刪除未通過評估的內容（Report and prune）

回報評分表、哪些文件／Skills 從未被開啟、額外文字在哪些地方造成幫助或傷害，並刪除所有未通過預先登記刪減規則的內容。將反覆出現的失敗模式轉化為測試或 Lint 規則，而不是再新增文字規範。

---

## 第二部分：English Original

Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
