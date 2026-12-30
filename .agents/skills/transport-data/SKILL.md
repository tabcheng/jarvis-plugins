---
name: transport-data
description: 香港交通數據（免 key，全部 Supabase function）。九巴/龍運・港鐵・綠色專線小巴・運輸署車速事故・地圖 geocode/route；2026-12-30 起加 gov MCP（mcp.hk）分工：站/線/跨營辦商（城巴、NLB）/地址用 MCP，精確班次與 gate 用自家 fn。
---

# 香港交通數據（Jarvis 自家 Supabase）

> 重建版（2026-12-30）：原 skill 只存在 agent 平台，唔在任何 repo；本檔由 Jarvis 按 description ＋ 當日實測重寫。原文如有遺漏，以 Supabase patterns／typed table 為準。

## 分工
- 地址 geocode → `hk_address_search`（ALS 官方）；唔得才 `fn_map_geocode`
- 站／線／跨營辦商（城巴、NLB）→ gov MCP（mcp.hk）
- 精確班次、ETA、gate → 自家 Supabase function

## 3 步查直達路線（2026-12-30 實測）
1. `hk_address_search(q)` 拎目的地 lat/lon
2. `hk_transport_journey`：**一律用 lat/lon + radiusM**（用 `origin: td:stop:xxxx` 交去會 totalMatched=0，試過 4 次）；`includeArrivals=true`、`operator=KMB`（或 CTB）
3. 揀 `arrivalStatus=live` 的組合 → 睇 board／alight 名、distanceM、`arrivals.items[].eta`

## 自家 function（全部回單一 json 欄，欄名＝函數名 → 要 `select *`）
| 用途 | 函數 |
|---|---|
| 九巴實時 ETA（一個站） | `fn_kmb_eta_stop(stop_id, limit)` — limit 用 20，用 5 會漏線 |
| 九巴實時 ETA（一條線） | `fn_kmb_eta_route(route, service_type, limit)` |
| 路線站序 | `fn_kmb_route_stops(route, bound, service_type)` — bound O／I 命名同直覺相反，要對名 |
| 搵線／搵站 | `fn_kmb_find_route(q, limit)`、`fn_kmb_stop(stop_id)` |
| 有冇車行 | `fn_kmb_status(...)` — running_now=false → 講「而家冇車」 |
| 車速／擠塞 | `fn_td_speed(road, limit, source)` — avg_speed < 30 km/h = 擠塞 |
| 事故 | `fn_td_news(true, null, 15)` — 只報 status_cn <> 完結 |
| 車程 | **`fn_kmb_trip_time` 唔可信**（回過負 ride_min）→ 唔好叫，用實測基準估並標「估」 |

其他：港鐵 Next Train／MTR Bus、綠色專線小巴、TD 車速／流量／STN 細節見 patterns「工具/技術」那組。公眾假期用 `hk_public_holidays`；私人放假用 `work_off_days`。

## 座標紀律
- 常用點座標住 typed table／config（`config.sir_commute.home`／`office`、`people.notes`），**唔喺 skill 抄數值**（會 drift）。
- 未有座標就即場 geocode，唔好靠估。

## 護欄
- 時間一律 HKT（UTC+8）
- 班次係實時（KMB 3 班）→ 唔可以答「聽日 10 點」
- 少 call API；唔好輪詢
- OSRM 係 free-flow 估，唔係實時交通
- 報 ETA 前睇 `arrivalStatus`／`freshnessBasis`，未 verified 就唔好當實時
- 車程估算一律標「估」
