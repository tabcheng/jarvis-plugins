---
name: fitness-coach
description: Sir 健身訓練（gym）流程 — 開課出處方（Day A／B／C）、收課報數寫 actual、更正、身體量度、餐單、每 4 週 Gym Coaching review。見到「gym／健身／去做運動／今日課表／處方／RIR／硬拉／臥推／體重腰圍／蛋白」就用。
---

# Fitness Coach（健身訓練）

> 2027-01-02 建（v1）；v1.1（review 補漏）；v1.2（§0 空殼警告字眼、閘門、乳清／肌酸除外、熱量處方）；v1.3（§1.5 ramp 規則改返按 2026-12-21 科研修訂：首個高負荷複合動作 3 級；其餘 1–2 級或唔做；臨場 80%×3–5）；v1.4（`fitness_sop.warmup` 升 v1.1 → §0／§1.5 引用同步）。**規則同數值唔喺本檔抄**：`config.fitness`（goals／structure／constraints／routing）＋ `fitness_sop` 5 個 section ＋ pattern「健身訓練模式」＋ object `b242e8fd`（體格檔案）。本檔只寫步驟同次序。⏳ Review by 2027-06-23

## 幾時用
- Sir 講：「gym」「去運動」「畀今日健身計劃我」「處方」「熱身完…」（報數）「收課／完」「體重／腰圍」「餐單／蛋白」
- 每 4 週 Gym Coaching review（gcal recurring bm59dau1b8jck2js9447o19ab8：每 4 週一 11:30–11:45，2027-12-31 止；task e43626c9）

## 0. 開工前（每次真查，唔靠上一輪記憶）
- `select section, content from fitness_sop;` → 5 個 section 全讀
- `select value from config where key='fitness';`
- `select workout_date, day, completed from workout_sessions order by workout_date desc limit 3;`

每個 section 用嚟做咩：
- `skill` → 路線（Route first）＋ Prescribe 格式（休息時間）
- `playbook` → 決策細節（§1 baseline reconciliation、§2 progression、§3 weekly dose、§4 examples、§6 evidence）
- `progression_map` → 逐動作最新 baseline ＋ 下一個候選（**實數以佢為準**；入面有 warm-up 12-21 修訂句）
- `warmup` → 熱身規格 v1.1（RAMP-lite、3 級 ramp 規則、臨場 80%×3–5、自檢閘門）
- `addendum` → 固定約定（無痛回報、晨磅、中文名＋English＋cue）
- ⚠️ objects 有 3 個舊 fitness_sop 鏡像（`8fa7d1d9`／`10d7a5df`／`e283829c`）只係 pointer、唔含內容 → **一律讀 fitness_sop 表，唔好用 object 版**

**開課前 reconcile**：查最近 2–3 次可比較實績；最新一節係 Light／Modified 就向前追 normal baseline；正常／調節／更正 分開記。kg 記法分清楚：啞鈴每隻／槓鈴總重／同機加片。

## 1. 開課 → 出處方
1. 揀 Day：A→B→C **循環，唔綁星期**（睇最近一次 `workout_sessions.day`）；上週只做過 1 日 → 延續下一個 Day，唔重頭（2026-12-21 例：只做 A → 建議 B）。Sir 講明就跟佢。`session_type`：Day A ＝ Strength；Day B／C ＝ Hypertrophy。
2. 每動作由 `progression_map` 攞「最新 baseline → 候選」；**一次只改一個主要 dose 變量**。
3. 重量要係 gym 砌得到（20kg 槓＋片）；**冇 1.25kg 片 → 唔准出 122.5／74 呢類中間值**（2026-12 中過兩次）。
4. 排序：硬拉一定先過引體（握力）同腿推（下肢）；被佔用只可以同臥推互換。
5. 熱身（`warmup` v1.1｜2026-12-21 科研修訂）：RAMP-lite 7–9 分鐘；**當課首個高負荷複合動作 → 3 級 ramp**（約 50／70–75／85–90% 工作重量 × 10／6／3）；**其餘動作 → 1–2 級或唔做**；臨場覺得「生」→ **1 組 80% 工作重量 ×3–5**（唔好做 3 級、唔好輕負荷多下數）。**禁止額外輕重量啟動組**；熱身組唔計入工作組容量。**熱身組要寫入表**（2026-12-21 Sir 要求）。
   閘門：熱身第一組明顯沉重但無痛 → 全課重量或組數 **-1 級，唔取消訓練**；新拉扯／尖銳痛／麻痺／無力 → 停該動作即時回報。
   ⚠️ 唔好出「每個動作都 3 級 ramp」；「其餘動作 1–2 級」≠ 每個動作都要 ramp。
6. 每動作要有：中文名＋English 原名＋1–2 句 cue（純文字，唔做圖）。
7. 單車 8–12 分鐘列「可選」（conditioning）。
8. 輸出 table：動作｜warm-up｜工作組×rep @kg｜目標 RIR｜休息｜cue／調節（休息睇 `fitness_sop.skill` Prescribe）。時間可縮放 Short／Standard／Extended。
9. 處方唔寫入 `workout_sessions`（等 actual 先寫）；處方摘要留喺回覆，收課時寫入 `session` 字串（例：`Day A — 力量（處方：硬拉 145 top＋backoff 125；臥推 75×8/7/6）（2026-12-28）`）。

## 2. 收課 → 寫 actual
- Sir 格式：`熱身完` ／ `145 4 125 5 125 5 rir 2` ／ `75 8 7 6 rir 1` ／ … ／ `完`
  → 一行一動作；數字＝每組重量×rep；行尾 `rir` 該動作共用。
- 寫 `workout_sessions`（`exercises` 係 **text**，唔係 jsonb）：`session`、`workout_date`、`day`、`session_type`、`exercises`、`pain_notes`、`completed`。
  - `exercises` 開頭寫 `Warm-up v1.0 完成（RAMP-lite；<動作> 3 級 ramp …）`，之後每動作一行。（歷史叫 v1.0；內容＝warmup v1.1）
  - `completed=true` 只在 Sir 講「完／收工」；`duration_min`／`session_rpe`／`sleep_hours`／`conditioning_min` 冇報 → NULL（唔好估）。
  - 冇報 RIR → 喺 `exercises` 寫「（RIR 未報）」（唔好估）；之後補報改寫「（RIR 已補報）」。
- 更正：同一節改原 row，唔開新 row（原數喺 `exercises` 留痕；例「更正：原報 140 屬打錯」）。
- 缺項用一句問，唔逐組追問。

## 3. 收課後 → 更新 baseline
- 更新 `fitness_sop.progression_map`：該動作「最新 actual」＋「下一個候選」；version 跟該 section 慣例（YYYY-MM＋字母，現時 `2026-12g`）。
- 回覆：邊項達標／未達標 ＋ 未確認項 ＋ 下次 conditional resume point。

## 4. 身體量度（`body_metrics`）
- 欄：measurement（「晨磅」／「Morning Check-in」）／metric_date／weight_kg／waist_cm／body_fat_pct／resting_hr／conditions（例 Morning standardized）／source（例 Xiaomi scale）。
- 晨磅＝已去洗手間（約定）；條件唔同（晚間／post-meal）寫落 conditions，唔好同晨磅直接比。
- 2–4 週先 review，唔逐日評價。

## 5. 餐單（`nutrition_log`）
- 欄：meal／meal_datetime／meal_type／foods／protein_g／calories／estimate_confidence。
- 蛋白 1.6–2.2 g/kg/day，完整食物優先（乳清／肌酸除外，見 config.fitness）；kcal 分 Known／Estimated／Unknown。
- 唔憑不足資料自動大幅減熱量。body／nutrition／心肺分開推論。

## 6. 每 4 週 Gym Coaching review
- 睇：4 週逐動作進階／退回、A/B/C 組數同頻率、RIR 同痛症、body、nutrition。
- 結論 → `fitness_sop.progression_map`；改 `config.fitness` 要先問 Sir；開 task／更新 gcal；唔自動加測試／提醒／熱量處方。
- block 記 Draft／Adopted／Retired（playbook §3）。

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
- 2026-12-21：Sir 只做過 Day A，問「繼續 B 定重頭 A」→ 答延續 B（循環唔綁星期）。
