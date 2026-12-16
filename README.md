# jarvis-plugins

TypingMind plugin JSON — **source of truth**（public；只放 placeholder，**永不**放真 key）。

| 檔案 | 對應 | placeholder | 對應 Edge Function |
|---|---|---|---|
| `jarvis-github.json` | Jarvis GitHub plugin v3（15 functions）| `__GH_KEY__` | `github` v3（deployment version 4）|
| `jarvis-gcal.json` | Jarvis GCal plugin v16（6 functions）| `__GCAL_KEY__` | `gcal` v17 |

## 用法（TypingMind Load from GitHub）

1. TypingMind → Plugins → 揀 plugin → **JSON Editor** → **Load from GitHub**
2. URL：`https://raw.githubusercontent.com/tabcheng/jarvis-plugins/main/jarvis-github.json`
   （或 `jarvis-gcal.json`）
3. Load 完之後，把 placeholder 全數 replace 成真 key（`github_credentials.api_key` / `gcal_credentials.api_key`）→ **Save**

⚠️ Load from GitHub 會用 public 版（placeholder），所以要再貼一次 key。冇辦法避免 —— public repo 唔可以放真 key。

## 更新流程

改 JSON → PR → merge → TypingMind Load from GitHub → 貼 key → Save → 開新 chat。

## 注意

- 呢個 repo 唔應該有任何 secret；CI secret scan 會擋（未設，可後補）
- 相關：`jarvis-ops`（private，edge function 源碼）、`jarvis-upload`（public，upload PWA）
