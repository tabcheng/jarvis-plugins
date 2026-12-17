# jarvis-plugins

TypingMind plugin JSON ＋ agent skills — **source of truth**（public；只放 placeholder，**永不**放真 key）。

## Plugins

| 檔案 | 對應 | placeholder | 對應 Edge Function |
|---|---|---|---|
| `jarvis-github.json` | Jarvis GitHub plugin v3（15 functions）| `__GH_KEY__` | `github` v3（deployment version 4）|
| `jarvis-gcal.json` | Jarvis GCal plugin v17（6 functions，+ recurrence）| `__GCAL_KEY__` | `gcal` v17（deployment version 18）|

## Skills

| 路徑 | skill 名 | 用途 |
|---|---|---|
| `.agents/skills/jarvis-dev/SKILL.md` | `jarvis-dev` | Jarvis 開發／設計工作流 |

匯入：TypingMind → Skills → Import from GitHub → `https://github.com/tabcheng/jarvis-plugins`

## 用法（Plugins：Load from GitHub）

1. TypingMind → Plugins → 揀 plugin → **JSON Editor** → **Load from GitHub**
2. URL：`https://raw.githubusercontent.com/tabcheng/jarvis-plugins/main/jarvis-github.json`
   （或 `jarvis-gcal.json`）
3. Load 完之後，把 placeholder 全數 replace 成真 key（`github_credentials.api_key` / `gcal_credentials.api_key`）→ **Save**

## 更新流程

改 JSON / SKILL.md → PR → merge → TypingMind 重新 Load / 重新匯入 → 開新 chat。

## 注意

- 唔應該有任何 secret；CI secret scan 會擋（待加）
- 相關：`jarvis-ops`（private，edge function 源碼）、`jarvis-upload`（public，upload PWA）
