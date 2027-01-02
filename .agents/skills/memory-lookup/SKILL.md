---
name: memory-lookup
description: Jarvis 內部記憶檢索（Deep 檢索）流程 — lookup／trace／overview 三路、近 72h intake 兜底、mem_search_logged → mem_related 兩步、mem_touch 記真引用、supersedes／relation 紀律。要搵返記憶／追決策鏈／關係題（涉及邊個）／「我講過／之前點決定」時 load。
---

# 記憶檢索（Memory Lookup）

> 2027-01-02 建（v1）。規則住 指令 §7（Fast／Standard／Deep）＋ `config.memory_search` ＋ patterns（Deep 檢索路由 `36c21b66`／relation 規範 `bf43e21e`／Temporal supersedes `ae210a4f`／Tag 歸一 `6bec0b75`／規則防漏 `a9cc98e9`）。本檔只寫步驟次序。⏳ Review by 2027-06-23

## 幾時用
- **Deep 檢索**：task／decision／狀態／敏感／對外。「搵返之前點決定」「邊個決定咗」「…同邊個有關／涉及邊隻」「我講過／之前講過」「呢個 term 係咩」「追因果」
- Fast（常識／翻譯／計算）同 Standard（Context 靜態＋mem_search 1 次）唔 load 本 skill。

## 0. 前設
- load 咗本 skill ＝ 已決定行 Deep；全部經 execute_sql；報狀態前必 re-query。

## 1. 三路路由（先揀）
- **lookup（單點）**：mem_search 1 次 → 命中讀 summary → 要準確值 → 讀 typed table（`objects.ref_table`＋`ref_id`）→ `mem_related(id)` 帶 1-hop 關聯。
- **trace（追因果／決策鏈）**：`mem_expand(id, 2)` 2-hop，優先 filter relation IN (`decided_by`, `supersedes`, `part_of`, `involves`)；答「點解／邊個決定／之後點」。
- **overview（全局）**：唔行 graph；按 type／project 撈 titles＋summary；有 project summary 先讀佢（人手 community summary，取代自動摘要）。
- logical transclusion：撈到 task／decision → inline 展開佢連住嘅 rule／term 正文（mem_related 結果），唔使逐條再查。

## 2. 必跟步驟（順序）
1. **近 72h intake 兜底**：`select * from public.fn_recent_intake_logged(3,15);`（近況／決定／尋日／「我講過」／「點跟」類，先睇呢度，唔靠關鍵字）
2. **mem_search_logged**（唔用裸 `mem_search`）：`select * from public.mem_search_logged(p_q, p_limit);`（p_limit 預設 8）。關鍵字先短＋字面（case-insensitive substring）；搵唔到先縮短／換字；**唔准靠常識補洞**。
3. **關係題兩步**：mem_search 搵 source object → `select * from public.mem_related(source_id);` 拎鄰居（唔可以單靠 mem_search）。
4. **要準確值**：讀 object body／typed table；**唔抄** config／typed table 數值入 memory 頁（duplicate source of truth）。
5. **引用完 → mem_touch**：真係引用咗邊條先 `select mem_touch(array['<id1>','<id2>']);` → `use_count`＝真引用。（`hit_count` 只係被搜到，唔等於有用。）

## 3. 寫入／過時
- 新 durable → **typed-first**（typed table 先）→ `mem_upsert_object(...)`。
- 過時 rule／decision → `select mem_archive(舊_id, 新_id);`（auto archived＋`superseded_by`＋`supersedes` link；mem_search 只撈 `status='active'` → 舊自動退場）。
- 寫 link 前查 `relation_vocab`；`relates_to` 係兜底，優先 `involves`／`part_of`／`decided_by`／`owner`／`supersedes`。
- tag：lowercase＋trim＋canonical（pattern `6bec0b75`）。

## 4. 護欄
- 回覆涉及事實／數字 → 帶 source id（object／table row／intake id）；查唔到＝講「查唔到」，唔估。
- 規則以 typed table 為準；唔好用 objects 空殼鏡像代替（例 fitness_sop 舊鏡像）。
- 時間一律 HKT。
- 收尾：intake（capture_rules）＋ 重大寫入記 audit_log。

## 5. 維護／量度（cron，HKT）
- `mem_weekly_eval`＝`mem_run_eval()`（週一 12:00）＋ `mem-eval-guard`＝`fn_eval_guard()`（週一 12:15，top1 < 90% 出 ops_signals）
- `mem_monthly_maintenance`（每月 1 日 13:00：orphan／stale／ref 斷裂＋link_candidates 報告）
- `mem_sync_typed`（每月 2 日 15:00）＋ `mem-sync-decisions`＝`fn_sync_decisions()`（每日 15:30）
- `token-df-refresh`（每日 12:20）
- `query_log` retention 90 日；`mem_search_idf` 未切換（繼續用 `mem_search_logged`）。

## 相關
- config：`memory_search`／`capture_rules`／`link_candidate_policy`
- table：`objects`／`links`／`relation_vocab`／`eval_queries`／`query_log`／`mem_ops_todo`
- pattern：`36c21b66` Deep 路由、`bf43e21e` relation、`ae210a4f` supersedes、`6bec0b75` Tag、`a9cc98e9` 規則防漏
