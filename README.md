# jarvis-plugins

TypingMind plugin JSON ＋ agent skills — **source of truth**（public；只放 placeholder，**永不**放真 key）。

## Plugins

| 檔案 | 對應 | placeholder | 對應 Edge Function |
|---|---|---|---|
| `jarvis-github.json` | Jarvis GitHub plugin v3（15 functions）| `__GH_KEY__` | `github` v3（deployment version 4）|
| `jarvis-gcal.json` | Jarvis GCal plugin v17（6 functions，+ recurrence）| `__GCAL_KEY__` | `gcal` v17（deployment version 18）|
| `plugin.json` | 同 `jarvis-gcal.json`（鏡像；TypingMind GitHub URL import 只讀 root `plugin.json`）| `__GCAL_KEY__` | `gcal` v17 |

## Skills

| 路徑 | skill 名 | 用途 |
|---|---|---|
| `.agents/skills/jarvis-dev/SKILL.md` | `jarvis-dev` | Jarvis 開發／設計工作流 |
| `.agents/skills/transport-data/SKILL.md` | `transport-data` | 香港交通數據（自家 fn ＋ gov MCP） |
| `.agents/skills/commute-traffic/SKILL.md` | `commute-traffic` | Sir 通勤（大埔 ⇄ 尖沙咀） |
| `.agents/skills/invest-decision/SKILL.md` | `invest-decision` | 學費池投資決策流程 |
| `.agents/skills/brief-me/SKILL.md` | `brief-me` | 每日簡報流程 |
| `.agents/skills/fitness-coach/SKILL.md` | `fitness-coach` | 健身訓練流程（處方／收課／body／餐單／4 週 review） |
| `.agents/skills/memory-lookup/SKILL.md` | `memory-lookup` | Jarvis 內部記憶檢索（Deep 檢索） |

匯入：TypingMind → Skills → Add skills → From GitHub URL → 貼 **folder URL** `https://github.com/tabcheng/jarvis-plugins/tree/main/.agents/skills/<name>` → Save → 刪走舊版 → 開新 chat

## 用法（Plugins：Load from GitHub · JSON Editor）

1. TypingMind → Plugins → 揀 plugin → **JSON Editor** → **Load from GitHub**
2. URL：`https://raw.githubusercontent.com/tabcheng/jarvis-plugins/main/jarvis-github.json`
   （或 `jarvis-gcal.json`）
3. Load 完之後，把 placeholder 全數 replace 成真 key（`github_credentials.api_key` / `gcal_credentials.api_key`）→ **Save**

## 用法（Plugins：Import plugins → GitHub URL）

1. TypingMind → Plugins → **Import plugins** → 貼 `https://github.com/tabcheng/jarvis-plugins`
2. TypingMind 讀 repo root 的 **`plugin.json`** → 匯入 Jarvis GCal v17
3. replace `__GCAL_KEY__` → 真 key → Save → **開新 chat**

限制：TypingMind GitHub URL import 只讀 root `plugin.json`，所以 repo URL 對應嘅係 **GCal**；`jarvis-github.json` 繼續用上面 JSON Editor → Load from GitHub 方式。
`plugin.json` 係 `jarvis-gcal.json` 嘅鏡像 → 改動時兩個檔要一齊改。

## 更新流程

改 JSON / SKILL.md → PR → merge → TypingMind 重新 Load / 重新匯入 → 開新 chat。

## 注意

- 唔應該有任何 secret；CI secret scan 會擋（待加）
- 相關：`jarvis-ops`（private，edge function 源碼）、`jarvis-upload`（public，upload PWA）
