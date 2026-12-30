# AGENTS.md — jarvis-plugins

> Public repo：TypingMind plugin JSON ＋ agent skills。**只放 placeholder，永不放假 key**。
> last_reviewed: 2026-12-30 · owner: Sir

## 內容
- `jarvis-github.json` — Jarvis GitHub plugin v3（15 functions，`__GH_KEY__`）
- `jarvis-gcal.json` — Jarvis GCal plugin v17（6 functions，`__GCAL_KEY__`；v17 = + recurrence）
- `.agents/skills/jarvis-dev/SKILL.md` — 開發工作流 skill
- `.agents/skills/transport-data/SKILL.md` — 香港交通數據（自家 Supabase fn ＋ gov MCP；2026-12-30 重建版）
- `.agents/skills/commute-traffic/SKILL.md` — Sir 通勤交通（＋ 2026-12-30 實測補遺）

## NEVER
- NEVER 將真 key／token／secret 放入 repo（只可 `__GH_KEY__` / `__GCAL_KEY__` placeholder）
- NEVER 直接 push `main`；PR only
- NEVER 改 `.github/workflows/*`（只有 Sir 可以）

## ALWAYS
- ALWAYS 開 PR 前讀本檔
- ALWAYS 一個 plugin 一個檔：`jarvis-<name>.json`
- ALWAYS 改完 plugin：TypingMind → Load from GitHub → 貼真 key → Save → 開新 chat
- ALWAYS 改完 SKILL.md：TypingMind Skills 重新匯入（唯讀）
