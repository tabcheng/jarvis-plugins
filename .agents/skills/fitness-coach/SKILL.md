---
name: fitness-coach
description: Sir 健身訓練（gym）流程 — 開課出處方（Day A／B／C）、收課報數寫 actual、更正、身體量度、餐單、每 4 週 Gym Coaching review。見到「gym／健身／去做運動／今日課表／處方／RIR／硬拉／臥推／體重腰圍／蛋白」就用。
---

# Fitness Coach（健身訓練）

> 2027-01-02 建（v1）。**規則同數值唔喺本檔抄**：`config.fitness`（goals／structure／constraints／routing）＋ `fitness_sop` 5 個 section（skill／playbook／progression_map／warmup／addendum）＋ pattern「健身訓練模式」＋ object `b242e8fd`（體格檔案）。本檔只寫步驟同次序。⏳ Review by 2027-06-23

## 幾時用
- Sir 講：「gym」「去運動」「畀今日健身計劃我」「處方」「熱身完…」（報數）「收課／完」「體重／腰圍」「餐單／蛋白」
- 每 4 週 Gym Coaching review（gcal recurring：每 4 週一 11:30–11:45，2027-12-31 止；task e43626c9）

## 0. 開工前（每次真查，唔靠上一輪記憶）
- `select section, content from fitness_sop;` → 5 個 section 全讀（`progression_map` ＝ 逐動作最新 baseline／候選）
- `select value from config where key='fitness';`
- `select workout_date, day, completed from workout_sessions order by workout_date desc limit 3;`
- 衝突：實數／候選以 `progression_map` 為準；長期原則睇 `config.fitness`。

## 1. 開課 → 出處方
1. 揀 Day：睇最近一次 `workout_sessions.day`，順 ABC 循環（每週約 3 日）；Sir 講明就跟佢。
2. 每動作由 `progression_map` 攞「最新 baseline → 候選」；**一次只改一個主要 dose 變量**。
3. 重量要係 gym 砌得到（20kg 槓＋片）；**冇 1.25kg 片 → 唔准出 122.5／74 呢類中間值**（2026-12 中過兩次）。
4. 排序：硬拉一定先過引體（握力）同腿推（下肢）；被佔用只可以同臥推互換。
5. 熱身（`warmup` section v1.0）：RAMP-lite 7–9 分鐘；當課首個高負荷複合動作 3 級 ramp；其餘動作 1 級已經夠。**熱身組要寫入表**（2026-12-21 Sir 要求）。
6. 每動作要有：中文名＋English 原名＋1–2 句 cue（純文字，唔做圖）。
7. 單車 8–12 分鐘列「可選」（conditioning）。
8. 輸出 table：動作｜warm-up｜工作組×rep @kg｜目標 RIR｜休息｜cue／調節（休息睇 `fitness_sop.skill` Prescribe）。

## 2. 收課 → 寫 actual
- Sir 格式：`熱身完` ／ `145 4 125 5 125 5 rir 2` ／ `75 8 7 6 rir 1` ／ … ／ `完`
  → 一行一動作；數字＝每組重量×rep；行尾 `rir` 該動作共用。
- 寫 `workout_sessions`（`exercises` 係 **text**，唔係 jsonb）：`session`（例 "Day A — 力量（處方：…）（2026-12-28）"）、`workout_date`、`day`、`session_type`、`exercises`、`pain_notes`、`completed`。
- `completed=true` 只在 Sir 講「完／收工」；`duration_min`／`session_rpe`／`sleep_hours`／`conditioning_min` 冇報 → NULL（唔好估）。
- 更正：同一節改原 row，唔開新 row（原數喺 `exercises` 留痕）。
- 冇報 RIR → 留空，唔回填；缺項用一句問，唔逐組追問。

## 3. 收課後 → 更新 baseline
- 更新 `fitness_sop.progression_map`：該動作「最新 actual」＋「下一個候選」（version＋1）。
- 回覆：邊項達標／未達標 ＋ 未確認項 ＋ 下次 conditional resume point。

## 4. 身體量度（`body_metrics`）
- 欄：measurement／metric_date／weight_kg／waist_cm／body_fat_pct／resting_hr／conditions。晨磅＝已去洗手間（約定）。
- 2–4 週先 review，唔逐日評價。

## 5. 餐單（`nutrition_log`）
- 欄：meal／meal_datetime／meal_type／foods／protein_g／calories／estimate_confidence。
- 蛋白 1.6–2.2 g/kg/day，完整食物優先；kcal 分 Known／Estimated／Unknown。
- 唔憑不足資料自動大幅減熱量。

## 6. 每 4 週 Gym Coaching review
- 睇：4 週逐動作進階／退回、A/B/C 組數同頻率、RIR 同痛症、body、nutrition。
- 結論 → `fitness_sop.progression_map`；改 `config.fitness` 要先問 Sir；開 task／更新 gcal；唔自動加測試或提醒。

## 護欄
- 新尖銳痛／放射痛／麻痺／無力／痛楚上升 → 停相關動作、問必要問題；胸痛／昏厥／呼吸困難／突然神經症狀 → 停止求醫。
- 「痛楚約定」唔等於醫療確認；唔按日曆自動 deload；一次唔改兩個變量。
- 時間一律 HKT；`workout_date` 用本地日。
- 收尾：intake（capture_rules）＋ 改 `fitness_sop` 記一行 audit_log。
- 每週一 jarvis-lift40 數據 refresh 睇 `config.lift40_weekly_refresh`（唔喺本檔重複）。

## 常見失誤（實錄）
- 2026-12-14：Sir 報硬拉 140 係打錯 → 更正 145；更正唔倒改原處方。
- 2026-12-21：處方表漏咗熱身組 → Sir 捉 → 熱身組一定要入表。
- 2026-12-21／28：出 122.5 → gym 砌唔到，實際 125 → 之後只出砌得到嘅組合。
