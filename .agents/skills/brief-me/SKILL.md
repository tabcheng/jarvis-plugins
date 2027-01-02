---
name: brief-me
description: 「brief me／每日簡報」固定流程 — 查 L1 基建水位、到期 task、今日＋7 日 calendar（三個 calendar 全讀）、audit_log 7 日 error；附輸出格式、出席判斷同通知紀律。任何人講「brief me／brief today／今日有咩做」用。
---

# Brief me／每日簡報

> 2027-01-02 建（v1）。規則條文住 預設指令 §14；日曆判斷住 `config.calendar_reading` ＋ pattern「Calendar briefing RSVP 判斷規則」。⏳ Review by 2027-06-23

## 4 樣必查
1. **L1 基建水位**：`ai_radar_sources` last_hash（有冇新源）。
2. **到期／過期 task**：`tasks`（event_date ≤ 今日，或 status 未完成而 event_date 已過）。
3. **今日＋7 日 calendar**：**三個 calendar 全讀**（primary／家庭／Event）；Sir 出席由 creator／RSVP 判斷，唔係 organizer。
4. **`audit_log` 7 日 error**。

## 細節補充（Supabase pattern `2f6e592b`「定期 Brief me」）
- 每次 brief 必跑：audit_log 7 日 error SQL（action ilike error／partial／fail，剔 _fix）。
- filing watch 心跳：`config.invest_filing_watch_state.last_run`，> 35 日無跑要報。
- AI Radar：L1 水位每次查；L3 大圖 168 小時（7 日）才掃。
- 其他例外（例如 CAB 唔再報）睇 pattern 原文。**兩邊衝突以本 skill 為準。**

## 輸出格式
- 時間一律 HKT（UTC+8）。
- 家庭 calendar 每個 event 一行：時間｜事項｜creator｜Sir 出席？(是／未知)。未知 ≠ 出席，唔可以做時間錨點。
- 表格只用於日曆／task 清單。
- 結尾：下一步 ／ 要 Sir 拍板（最多 1 條問題）。

## 護欄
- 報狀態前必 re-query，唔靠上一輪記憶。
- 通知一律經 Telegram（`fn_notify_send`，見 `config.notify_policy`）；靜音 23:00–08:00；同日 ≤3–4 條。
- 公眾假期＝表 `hk_public_holidays`；私人放假＝表 `work_off_days`。
- 非工作日唔主動提公事。
- 唔喺本檔抄數值／規則條文，pointer 去 config／pattern／預設指令。
