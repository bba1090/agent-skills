# agent-skills

個人使用的 Agent Skills 集合，連結到 Claude 對話後自動載入。

## 收錄

| Skill | 位置 | 來源 | 版本 | 授權 |
|---|---|---|---|---|
| UI/UX Pro Max | `.claude/skills/ui-ux-pro-max/` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 2.15.0（commit `8dcc92c`，2026-11-30） | MIT（見該資料夾 LICENSE） |
| Impeccable | `.claude/skills/impeccable/` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 4.12.1（commit `e133001`，2026-11-30） | Apache 2.0（見該資料夾 LICENSE、NOTICE.md） |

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

## 更新方式

請 Claude 重新從原始儲存庫下載、做資安檢查後再更新，不直接覆蓋。
