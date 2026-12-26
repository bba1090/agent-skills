# agent-skills

個人使用的 Agent Skills 集合，支援 Claude Code 與 Codex；依各技能的目錄與執行環境載入。

## 收錄

| Skill | 位置 | 來源 | 版本 | 授權 |
|---|---|---|---|---|
| UI/UX Pro Max | `.claude/skills/ui-ux-pro-max/` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 2.15.0（commit `8dcc92c`，2026-11-30） | MIT（見該資料夾 LICENSE） |
| Impeccable | `.claude/skills/impeccable/` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 4.13.21（commit `baf94cc`，2026-12-25） | Apache 2.0（見該資料夾 LICENSE、NOTICE.md） |
| Emil Kowalski Skills（12 個） | `.claude/skills/`、`.agents/skills/`（見下方清單） | [emilkowalski/skills](https://github.com/emilkowalski/skills) | 前 5 個：commit `cdc447a`；其餘 7 個：commit `f2a50de`（2026-12-02） | MIT（兩個技能根目錄均附 `LICENSE-emil-skills`） |
| Reveal.js Presentation | `.agents/skills/reveal-presentation/`、`.claude/skills/reveal-presentation/` | 自訂技能；[Reveal.js 官方框架](https://github.com/hakimel/reveal.js) | 1.1（2026-12-04） | Reveal.js 框架為 MIT；本技能未轉載框架程式碼（範本以 CDN＋SRI 載入） |
| DESIGN.md Library | `.claude/skills/design-md-library/`、`.agents/skills/design-md-library/` | 自訂技能＋[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 設計庫 | 1.0；設計庫 commit `dd50aa8`（2026-12-03） | 設計庫 MIT（見 `library/LICENSE-awesome-design-md`） |
| Carl Design（11 個） | `.claude/skills/`、`.agents/skills/`（見下方清單） | [LearnPrompt/carl-design](https://github.com/LearnPrompt/carl-design) | commit `8ff9579`（2026-12-23） | MIT（兩個技能根目錄均附 `LICENSE-carl-design`） |

## DESIGN.md Library 說明

- 收錄上游全部 134 套 DESIGN.md（約 5MB），原檔未修改，放在 `library/`。
- 自訂部分：`SKILL.md`（選風格、讀檔、套用、搭配其他技能、混搭、中文化、可及性、品牌與資安界線）與 `index.md`（134 套中文分類目錄，◆ 標示附 YAML 設計數值的新版格式）。
- 與現有技能的關係：impeccable 開工時會讀專案根目錄的 DESIGN.md，把選定的風格複製過去即可接上；ui-ux-pro-max 補 UX 與可及性規則；reveal-presentation 可把色彩字型轉成主題變數。
- Codex：`$design-md-library`；Claude Code：`/design-md-library`。兩份資料夾內容相同。
- 資安檢查（2026-12-06）：只有 .md 檔與 LICENSE，沒有腳本、下載程序或外傳資料的內容。少數檔案描述原網站上的安裝指令文字（如 ollama、opencode.ai），屬畫面描述，技能已規定不得執行。
- 注意：
  - 只學風格，不使用各品牌的 Logo、名稱、標準字與專屬字型；不做會被誤認為品牌官方的頁面。
  - 檔案中的字型多為品牌專屬或英文字型，技能已規定改用開源字型並調整中文行高、字距、字重。
  - 上游部分檔案的預覽頁已移到 getdesign.md，本庫不含預覽 HTML。

| Enterprise UI Design | `.agents/skills/enterprise-ui-design/`、`.claude/skills/enterprise-ui-design/` | 自訂技能；參考 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 1.0（2026-12-06） | 自訂 Markdown，未轉載上游內容；上游專案標示 MIT |

## UI/UX Pro Max 精簡說明

- 只保留執行需要的檔案：`SKILL.md`、`scripts/`（5 支 Python）、`data/`（CSV／JSON）、`references/`。
- 移除：`scripts/tests/`（開發測試）、`scripts/validate_data.py`（資料維護工具）。
- 未修改任何原始檔內容。
- 腳本只用 Python 內建函式庫，不連網路。

## Impeccable 說明

- 完整保留官方技能資料夾：`SKILL.md`、`reference/`（49 份參考文件）、`scripts/`（含 `data/font-index.json` 字型索引）。
- 另附原儲存庫的 `LICENSE`、`NOTICE.md`（Apache 2.0 要求轉載時保留）。
- 未修改任何原始檔內容。
- 常用指令：`/impeccable init`（建立設計基準）、`shape`（先規劃）、`audit`／`critique`（審查）、`polish`／`distill`（收尾、簡化）。
- 2026-12-26 由 4.12.1 更新至 4.13.21：上游已移除 `foundations` 指令，`reference/foundations.md` 一併刪除。
- 未啟用自動 hook（本儲存庫沒有 hook 設定檔）。
- 資安檢查（2026-12-26，4.13.21）：
  - `scripts/impeccable` 啟動器會從 `github.com/pbakaus/impeccable/releases` 下載輔助程式，並以 `scripts/engine-checksums.txt` 的 SHA-256 核對，不符就不執行。下載失敗時技能會改為直接讀文件，核心功能仍可用。
  - `scripts/live-browser*.js` 只連本機 localhost，且有 token 驗證。
  - 實測：檢查碼相符才執行；故意改錯檢查碼時會拒絕執行。
  - 輔助程式會連 `impeccable.style`：檢查新版，以及產生設計方向時取得題材（送出範圍、隨機代碼、模式、平台等參數）。
  - 使用統計預設不送，須使用者明確同意；要全部關閉可設 `IMPECCABLE_NO_TELEMETRY=1`，要連更新檢查與題材請求都停用可設 `IMPECCABLE_OFFLINE=1`。
  - 限制：依上游原始碼與說明判讀，未反組譯已編譯的輔助程式。

## Emil Kowalski Skills 說明

- 原套件目前共 20 個 skill（2026-12-02 新增 `fix-layout-shift`），收錄 12 個動效／介面相關的：
  - `emil-design-eng`：主技能，介面細節與動畫決策
  - `gestures`：拖曳、滑動、抽屜等手勢
  - `mobile-native`：讓網頁在手機上更像原生 App
  - `review-animations`：依 `STANDARDS.md` 審查動畫
  - `choreograph`：多元素依序進場的編排（另兩個 skill 會引用它）
  - `pick-ui-library`：依需求挑選前端套件（2026-12-05 加入）
  - `ask-emil`：導覽技能，判斷該用哪個 Emil 技能（2026-12-05 加入）
  - `animate`：從零做一個動畫，依序決定要不要動、曲線、時間、中斷與離場（含 `RECIPES.md`，2026-12-05 加入）
  - `improve-animations`：盤點整個專案的動畫，產出改善計畫（含 `AUDIT.md`、`PLAN-TEMPLATE.md`，2026-12-05 加入）
  - `break-ui`：用合成極端資料驗證表單、表格與畫面（含 `CATALOG.md`）
  - `remove-animations`：移除高頻操作及無實際用途的動畫
  - `animation-performance`：檢查掉幀與動畫渲染效能
- 未修改任何原始檔內容；Codex 與 Claude Code 使用相同的 Markdown 與參考文件。
- 全部是 Markdown 文件，沒有可執行程式。
- 資安檢查（2026-12-05，新增 4 個）：只有說明文件與參考連結，沒有下載指令、腳本或把資料往外傳送的內容。
- 注意：
  - `gestures`、`pick-ui-library` 預設建議用 React 套件（如 Base UI Drawer）。單一 HTML 檔的專案使用時，請交代「不用套件、自己寫」。
  - `ask-emil` 會提到原套件全部 20 個技能，可能推薦本儲存庫未收錄的（如 `animate-expo`、`find-animation-opportunities`、`fix-layout-shift`），這些需另外加入才能用。
  - `animate` 也會引用未收錄的 `animate-expo`（React Native）、`find-animation-opportunities`。
  - `improve-animations` 不改原始碼，只會在專案中建立 `plans/`（若已存在則用 `animation-plans/`）資料夾放改善計畫。
- 未收錄：`fix-layout-shift` 附有在瀏覽器執行的測試腳本（`scripts/shifts.cjs`），性質與其他純文件技能不同，暫不加入。

### Codex / Claude Code 調用與企業專案注意事項

- Codex：將所需的完整技能資料夾同步至目標專案根目錄的 `.agents/skills/`，或個人 `~/.agents/skills/`；可明確輸入 `$emil-design-eng`、`$mobile-native`、`$break-ui`、`$improve-animations` 等。
- Claude Code：使用 `.claude/skills/` 內相同技能，如 `/emil-design-eng`、`/mobile-native`。請依實際工具版本確認已載入技能。
- 建議新專案用 `emil-design-eng`，手機介面用 `mobile-native`，既有系統先用 `improve-animations` 或 `review-animations` 審查，最後用 `break-ui` 與 `animation-performance` 驗收；不必每次載入全部技能。
- 技能庫 GitHub 儲存庫只是共用來源，並不會自動安裝到所有專案或本機。同步時保留各資料夾參考文件及 MIT 授權；兩套目錄應保持相同。未收錄的上游技能不要假設已安裝。
- 企業 HR 專案以既有 AGENTS.md、個資保護、資安及業務邏輯為優先；介面優化不得擅改權限、資料庫或業務規則。使用虛構測試資料，不使用真實員工資料；任何修改、外部依賴、連線、部署或測試腳本執行，須符合專案授權與安全規範。
- 本次同步保留既有九項的原始 Git blob，新增三項取自固定上游版本 `f2a50de0df80919bea4a498af1c7d2b38bce5ebf`，均為 Markdown；沒有安裝 npm 套件或執行範例程式。未進行實際瀏覽器／Codex 執行驗證。

## Carl Design 說明

- 影像創作技能合集（原文為簡體中文），上游 11 個技能全部收錄（2026-12-27）：
  - `carl-design`：統一入口，依素材與需求分流；設定為不自動觸發，須以 `/carl-design` 呼叫
  - `ai-film-director`：完整導演方案
  - `cinematic-realism`：寫實影像的人物、表演、鏡頭與聲音
  - `animation-director`：手繪、定格、實驗動畫
  - `kling-anime`：可靈 4.5 Preview 二維手繪短片提示語
  - `film-review`：成片審查
  - `color-logic`：配色分析與調整
  - `video-redub`：影片重配音與聲音設計提示語（Seed Audio 1.5）
  - `voice-acting`：台詞情緒標籤（Seed TTS 3.0）
  - `blender-4k-world`：Blender 4K 三維場景（需 Blender）
  - `hyper3d-asset-workflow`：3D 低模、骨骼綁定與匯出驗收（需 Hyper3D）
- 未修改任何原始檔內容；兩套目錄內容相同。未收錄示範圖片、案例與上游 README。
- 主要產出方案與提示語；實際生成影片、聲音或 3D 模型須另用外部服務，可能收費。
- `carl-design` 會提到 `carl-content-skills`，該套件未收錄。
- 資安檢查（2026-12-27）：
  - 只有 3 支 Python 腳本：`check_blender_env.py`（環境檢查）、`extract_video_context.py`（影片抽幀與擷取音訊）、`validate_tts_tags.py`（標籤驗證）。
  - 只使用 Python 內建函式庫，會呼叫本機程式（如 Blender、ffmpeg、swift）；未發現連網、索取金鑰或外傳資料的程式碼。
  - 限制：為原始碼判讀，未以實際影片或 Blender 測試。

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

## Enterprise UI Design 說明

- Codex：`$enterprise-ui-design`；Claude Code：`/enterprise-ui-design`。依既有同步方式將完整技能資料夾放入相應技能目錄。
- 提供通用 DESIGN.md 範本、六種企業介面模式及上游來源使用限制，與既有 UI/UX Pro Max、Impeccable、Emil 技能協作。保留既有設計、業務規則、權限與資安優先順序。
- 兩套目錄內容相同。新增檔案皆為自訂 Markdown，不含可執行程式、企業內部資料、第三方品牌資產、下載腳本或套件；未直接轉載上游規範，無自動同步或自動外連。
- 上游部分品牌文件需外部服務，實際取用前須確認授權、可取得性及版本。不宣稱所有文件免費，也不聲稱通用範本為正式企業品牌規範。
- 儲存庫只是技能來源，並不代表所有 Codex / Claude Code 專案已自動安裝；實際執行與瀏覽器驗收仍待專案測試。
