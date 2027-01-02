# AGENTS.md — jarvis-plugins

> Public repo：TypingMind plugin JSON ＋ agent skills。**只放 placeholder，永不放假 key**。
> last_reviewed: 2027-01-02 · owner: Sir

## 內容
- `jarvis-github.json` — Jarvis GitHub plugin v3（15 functions，`__GH_KEY__`）
- `jarvis-gcal.json` — Jarvis GCal plugin v17（6 functions，`__GCAL_KEY__`；v17 = + recurrence）
- `.agents/skills/jarvis-dev/SKILL.md` — 開發工作流 skill
- `.agents/skills/transport-data/SKILL.md` — 香港交通數據（自家 Supabase fn ＋ gov MCP；**v3 2026-12-31**：補實際參數、MTR／GMB／fav_eta 清單、假期係表、config pointer）
- `.agents/skills/commute-traffic/SKILL.md` — Sir 通勤交通（＋ 2026-12-30 實測補遺）
- `.agents/skills/invest-decision/SKILL.md` — 學費池投資決策流程（**2027-01-02 新增**；3 道 filter／盲估／memo／落單 checklist；數值 pointer 去 protocol object）
- `.agents/skills/brief-me/SKILL.md` — 每日簡報流程（**2027-01-02 新增**；4 樣必查＋輸出格式＋通知紀律）
- `.agents/skills/fitness-coach/SKILL.md` — 健身訓練流程（**2027-01-02 新增，v1.3**；開課處方／收課 actual／body／餐單／4 週 review；規則 pointer 去 `config.fitness` ＋ `fitness_sop`）
- `.agents/skills/memory-lookup/SKILL.md` — Jarvis 內部記憶檢索流程（**2027-01-02 新增**；Deep 檢索 lookup／trace／overview＋近 72h intake＋mem_search_logged→mem_related＋mem_touch）

## NEVER
- NEVER 將真 key／token／secret 放入 repo（只可 `__GH_KEY__` / `__GCAL_KEY__` placeholder）
- NEVER 直接 push `main`；PR only
- NEVER 改 `.github/workflows/*`（只有 Sir 可以）

## ALWAYS
- ALWAYS 開 PR 前讀本檔
- ALWAYS 一個 plugin 一個檔：`jarvis-<name>.json`
- ALWAYS 改完 plugin：TypingMind → Load from GitHub → 貼真 key → Save → 開新 chat
- ALWAYS 改完 SKILL.md：TypingMind → Skills → Add skills → From GitHub URL，貼 **folder URL** `https://github.com/tabcheng/jarvis-plugins/tree/main/.agents/skills/<name>` → Save → 刪走舊版 → 開新 chat（2026-12-31 實測 OK；單一檔案 URL 未驗，zip 只作後備）
