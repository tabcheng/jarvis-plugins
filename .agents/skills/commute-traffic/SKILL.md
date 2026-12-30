---
name: commute-traffic
description: 查詢或報告 Sir 通勤（大埔泰德樓 ⇄ 尖沙咀 TransUnion）交通狀況時使用 — 返工/收工、幾點出門口、趕唔趕、巴士/港鐵班次比較。返公司日＝逢星期二、四（紅日唔使返；例外寫 work_off_days）。
---

# 通勤交通（Sir 專用）

## 何時用
- Sir 問「而家點返工」「幾點出門口」「收工點返屋企」「271 幾點有車」「港鐵/巴士邊個快」
- brief 遇到返公司日（config.sir_work_schedule：逢星期二、四返公司 09:00–17:30；紅日唔使返；例外寫 work_off_days）

## 步驟
1. **兩線並排**：返工 call `fn_commute_out_options()`；收工 call `fn_commute_return_options()`（設定住 config.sir_commute）。
   - 九巴 271：上車 大埔中心總站 seq 4（返程 廣東道港威酒店 seq 4, dir I）→ 落車 尖沙咀轉車站-中間道（返程 大埔超級城）
   - MTR：大埔墟 EAL DOWN → 紅磡轉屯馬綫 → 尖東（返程：尖東 TML DOWN → 紅磡轉東鐵 UP）
2. **塞車**：`fn_td_speed('吐露港公路')` / `fn_td_speed('大老山')` / `fn_td_speed('獅子山隧道')`；avg_speed < 30 km/h = 擠塞。
3. **事故**：`fn_td_news(true)` → 只報未完結（status_cn <> '完結'），睇 location_cn / direction_cn / district_cn。
4. **271 實際車程**：`fn_kmb_trip_time('271','1',4,20,'O')`（同一 eta_seq 兩個站 ETA 相減，唔靠 Google）。
5. **九巴塞車訊號**：`select * from ops_signals where kind='kmb_delay' and status='open'`（只在 transport_need 或用家 schedule gate 通過時才會有 signal）。
6. **港鐵行車時間**：`select value from config where key='mtr_journey_time'`；confidence < 0.3 或 samples < 100 → 只講「樣本不足」。
7. **無車**：`fn_kmb_status` 的 running_now=false → 講「而家冇車」。

## 護欄
- 班次係實時（Next Train 只有 4 班、KMB 3 班）→ 唔可以答「明天 10 點」。
- 時間一律 HKT；時間字串唔帶 offset 嘅（MTR、TD）要 `::timestamp at time zone 'Asia/Hong_Kong'`。
- 車程估算：九巴用 fn_kmb_trip_time；港鐵暫時只有統計值（config.mtr_journey_time）；OSRM 係 free-flow 估，唔係實時交通。
- 少 call API；唔好每分鐘輪詢。

## 輸出格式
第一句答「趕唔趕 / 幾點出門口 / 邊個快」，然後列班次（時間｜路線｜幾多分鐘）。

---

## 2026-12-30｜加咗 Data.Gov.Hk MCP（mcp.hk）之後

- **271 以外／要跨營辦商**：用 `hk_transport_journey`（KMB／LWB／CTB／NLB＋即時到站）
- **地址 geocode**：`hk_address_search` 先（官方 ALS），唔得才 `fn_map_geocode`
- **公眾假期紅日**：`hk_public_holidays` 表；私人 WFH／放假寫 `work_off_days`（該日 gate 自動唔開 signal、唔出通勤提示）
- **實測基準（2026-12-30）**：73X 大埔中心總站 13:05 → 昌榮路 13:38（車程 33 分鐘）＋步行 7 分鐘 = 全程約 40 分鐘 → 同類行程預 **50 分鐘**（提早 50 分鐘出門口）
- ⚠️ `fn_kmb_trip_time` 今次配對錯（回 6–10 分鐘）→ 唔可信時照講「估計」

## 2026-12-30 補遺（非 Sir 通勤路線都適用）
- `hk_transport_journey` 一定要用 **lat/lon + radiusM**；用 `td:stop:xxxx` 交去會回 0 條線（實測 4 次）。
- `includeArrivals=true` 一次拎 board／alight ＋ 實時 ETA，唔使另外 call。
- `fn_kmb_eta_stop(stop_id, 20)`：limit 5 會漏線。
