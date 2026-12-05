# agent-skills

個人使用的 Agent Skills 集合，連結到 Claude 對話後自動載入。

## 收錄

| Skill | 位置 | 來源 | 版本 | 授權 |
|---|---|---|---|---|
| UI/UX Pro Max | `.claude/skills/ui-ux-pro-max/` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 2.15.0（commit `8dcc92c`，2026-11-30） | MIT（見該資料夾 LICENSE） |
| Impeccable | `.claude/skills/impeccable/` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 4.12.1（commit `e133001`，2026-11-30） | Apache 2.0（見該資料夾 LICENSE、NOTICE.md） |
| Emil Kowalski Skills（9 個） | `.claude/skills/emil-design-eng/`、`gestures/`、`mobile-native/`、`review-animations/`、`choreograph/`、`pick-ui-library/`、`ask-emil/`、`animate/`、`improve-animations/` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | 前 5 個：commit `cdc447a`（2026-11-29）；後 4 個：commit `f2a50de`（2026-12-02）；2026-12-05 比對前 5 個與 `f2a50de` 內容相同 | MIT（見 `.claude/skills/LICENSE-emil-skills`） |

| Reveal.js Presentation | `.agents/skills/reveal-presentation/`、`.claude/skills/reveal-presentation/` | 自訂技能；[Reveal.js 官方框架](https://github.com/hakimel/reveal.js) | 1.1（2026-12-04） | Reveal.js 框架為 MIT；本技能未轉載框架程式碼（範本以 CDN＋SRI 載入） |

## UI/UX Pro Max 精簡說明

- 只保留執行需要的檔案：`SKILL.md`、`scripts/`（5 支 Python）、`data/`（CSV／JSON）、`references/`。
- 移除：`scripts/tests/`（開發測試）、`scripts/validate_data.py`（資料維護工具）。
- 未修改任何原始檔內容。
- 腳本只用 Python 內建函式庫，不連網路。

## Impeccable 說明

- 完整保留官方技能資料夾：`SKILL.md`、`reference/`（51 份參考文件）、`scripts/`（含 `data/font-index.json` 字型索引）。
- 另附原儲存庫的 `LICENSE`、`NOTICE.md`（Apache 2.0 要求轉載時保留）。
- 未修改任何原始檔內容。
- 常用指令：`/impeccable init`（建立設計基準）、`shape`（先規劃）、`audit`／`critique`（審查）、`polish`／`distill`（收尾、簡化）。
- 資安檢查（2026-12-01）：
  - `scripts/impeccable` 啟動器會從 `github.com/pbakaus/impeccable/releases` 下載輔助程式，並以 `scripts/engine-checksums.txt` 的 SHA-256 核對，不符就不執行。下載失敗時技能會改為直接讀文件，核心功能仍可用。
  - `scripts/live-browser*.js` 只連本機 localhost，且有 token 驗證。
  - 未發現把資料往外傳送的程式碼。

## Emil Kowalski Skills 說明

- 原套件目前共 20 個 skill（2026-12-02 新增 `fix-layout-shift`），收錄 9 個動效／介面相關的：
  - `emil-design-eng`：主技能，介面細節與動畫決策
  - `gestures`：拖曳、滑動、抽屜等手勢
  - `mobile-native`：讓網頁在手機上更像原生 App
  - `review-animations`：依 `STANDARDS.md` 審查動畫
  - `choreograph`：多元素依序進場的編排（另兩個 skill 會引用它）
  - `pick-ui-library`：依需求挑選前端套件（2026-12-05 加入）
  - `ask-emil`：導覽技能，判斷該用哪個 Emil 技能（2026-12-05 加入）
  - `animate`：從零做一個動畫，依序決定要不要動、曲線、時間、中斷與離場（含 `RECIPES.md`，2026-12-05 加入）
  - `improve-animations`：盤點整個專案的動畫，產出改善計畫（含 `AUDIT.md`、`PLAN-TEMPLATE.md`，2026-12-05 加入）
- 未修改任何原始檔內容。
- 全部是 Markdown 文件，沒有可執行程式。
- 資安檢查（2026-12-05，新增 4 個）：只有說明文件與參考連結，沒有下載指令、腳本或把資料往外傳送的內容。
- 注意：
  - `gestures`、`pick-ui-library` 預設建議用 React 套件（如 Base UI Drawer）。單一 HTML 檔的專案使用時，請交代「不用套件、自己寫」。
  - `ask-emil` 會提到原套件全部 20 個技能，可能推薦本儲存庫未收錄的（如 `animate-expo`、`find-animation-opportunities`、`fix-layout-shift`），這些需另外加入才能用。
  - `animate` 也會引用未收錄的 `animate-expo`（React Native）、`find-animation-opportunities`。
  - `improve-animations` 不改原始碼，只會在專案中建立 `plans/`（若已存在則用 `animation-plans/`）資料夾放改善計畫。
- 未收錄：`fix-layout-shift` 附有在瀏覽器執行的測試腳本（`scripts/shifts.cjs`），性質與其他純文件技能不同，暫不加入。

## 更新方式

請 Claude 重新從原始儲存庫下載、做資安檢查後再更新，不直接覆蓋。

## Reveal.js Presentation 說明

- 自訂 Markdown 技能，適用於企業簡報、互動教材、制度宣導、數據報告及操作教學。
- Codex：使用 `$reveal-presentation`；將 `.agents/skills/reveal-presentation/` 保留於專案根目錄下的技能目錄，或安裝至 `~/.agents/skills/`。
- Claude Code：使用 `/reveal-presentation`；專案技能位於 `.claude/skills/reveal-presentation/`，個人技能可安裝至 `~/.claude/skills/`。
- GitHub 儲存庫本身是技能來源，不保證所有對話或專案自動載入；須將技能目錄同步至相應執行環境。
- 兩個 SKILL.md 應保持同步。此技能包含文字規範與一份單檔 HTML 起始範本（`assets/template.html`），不包含執行腳本、外部下載程序、企業內部資訊或 Reveal.js 套件；實際使用時查證並鎖定官方套件版本，依授權與資安規範使用。
- v1.1（2026-12-04）新增：
  - `assets/template.html` 起始範本（Reveal.js 6.0.2，通用示範內容，圖片位置留空框）
  - Reveal.js 6.x 檔案路徑、SRI 雜湊自行計算與驗證方式、中文字型設定
  - postMessage 只在講者畫面預覽框開啟的加固寫法與驗收方式
  - 講者畫面與 claude.ai 私人網頁的部署限制
