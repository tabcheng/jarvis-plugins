---
name: invest-decision
description: 學費池投資決策流程（3 道 filter、盲估鎖定、一頁判斷、decision memo、落單前 checklist）。任何「學費池／投資候選／decision memo」討論用；閾值同規則條文住 Supabase object e5a9ca7d（protocol），本檔只寫步驟。
---

# 學費池：投資決策流程

> 2027-01-02 建（v1）。規則條文／數值一律以 Supabase object `e5a9ca7d`（protocol，現行 v3.1）為準，本檔只寫「點做」嘅步驟同閘門。⏳ Review by 2027-06-23

## 幾時用
- 講「學費池」、「投資候選」、「decision memo」、「3 道 filter」、screen／擴池。

## 0. 開工前
1. 讀 protocol object（`select body from objects where id = 'e5a9ca7d-...'`）→ 確認現行版本同參數（v3.1：implied g 用 `implied_g_fade`）。
2. 候選池＝screen 出嘅名單，**每季首日凍結**（唔好中途加股溝淡）。
3. 記低用邊日價（`sp500_price.as_of`）。

## 1. 數據（typed-first）
- `financials`：ocf／capex／sbc／revenue／cash／debt_lt／short_debt／operating_income／dep_amort／equity／shares_diluted。
- 補數：SEC `data.sec.gov` companyfacts／companyconcept，經 `extensions.http_get`；先 `http_set_curlopt` 設 timeout＋User-Agent。
- ⚠️ **冇 tag ≠ 0**：debt／cash 缺 → 記 NULL ＋ UNVERIFIED；唔准靜默補 0。
- ⚠️ **proxy**：operating_income 由「稅前＋利息」計 → note 寫明 proxy；受影響名單 → PAPER_ONLY。
- ⚠️ 統一 lease／NCI 口徑；r 要按槓桿分檔（未改前要 flag）。

## 2. 3 道 filter（順序）
1. **a) Stop Rules**（見 protocol）：FCF−SBC 3 年均值／ND÷EBITDA／SBC÷營收／增發／負權益；另 MOAT_IMPAIRED（3 年累計減值 > 權益 10% → 禁自動過關）。
2. **b) exclusion**：implied g 絕對閾值（protocol）＋ 池內最高 1/3。
3. **c) 安全邊際**：implied g ≤ 自估 g × 0.75；自估 g ＝ `fn_invest_anchor(ticker)`。

計法：`implied_g_fade(mult, r, tg, 5, 10, lo, hi)`；mult ＝ 市值 ÷ 3 年中位 FCF−SBC；r／tg 見 protocol。

## 3. 盲估鎖定
- 未睇 implied g 之前先寫 `invest_forecast`（est_g_low/mid/high、prob_mid、falsify_rule、rationale、locked_at）。

## 4. 產出
- 一頁判斷 → `mem_upsert_object`（note）＋ `mem_touch`。
- decision memo → object type `decision`（filter 表、風險旗、要 Sir 拍板位）。
- 拍板 → `decisions` 表（question／context／options／recommendation／decision）。
- 落單前 checklist：證偽線寫死、停手線、事前機率、冷靜期、來回成本。
- 收尾：task 狀態 ＋ `audit_log` ＋ intake。

## 護欄
- 改 Stop Rule／模型口徑 → 凍結實盤 7 日。
- 只補「準備過關股」＝紅旗 → 對稱查被踢走名單嘅離群值。
- 未經 10-K 對帳嘅數，一律標「推斷」。
- 閾值／參數唔喺本 skill 抄，pointer 去 protocol／config（避免 drift）。
