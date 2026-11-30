# agent-skills

個人使用的 Agent Skills 集合，連結到 Claude 對話後自動載入。

## 收錄

| Skill | 位置 | 來源 | 版本 | 授權 |
|---|---|---|---|---|
| UI/UX Pro Max | `.claude/skills/ui-ux-pro-max/` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 2.15.0（commit `8dcc92c`，2026-11-30） | MIT（見該資料夾 LICENSE） |

## UI/UX Pro Max 精簡說明

- 只保留執行需要的檔案：`SKILL.md`、`scripts/`（5 支 Python）、`data/`（CSV／JSON）、`references/`。
- 移除：`scripts/tests/`（開發測試）、`scripts/validate_data.py`（資料維護工具）。
- 未修改任何原始檔內容。
- 腳本只用 Python 內建函式庫，不連網路。

## 更新方式

請 Claude 重新從原始儲存庫下載、做資安檢查後再更新，不直接覆蓋。
