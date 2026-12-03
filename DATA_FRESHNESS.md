# 資料新鮮度週報

**產生時間（UTC）**：2026-12-03 01:14 UTC  
**Coverage 最後更新**：2026-11-06（距今 27 天）

> **⚠️ coverage 已過期 27 天：維護者 Mac 上的 launchd 排程可能沒跑或沒提交；請在 Mac 上跑 `scrapers/freshness_local.sh` 並提交 coverage.json（雲端無法代跑）**

---

## 摘要

| 項目 | 數值 |
|------|------|
| 完賽筆數（網站顯示） | 213,740 |
| 場次版本數 | 320 |
| 收錄賽事 | 224 場 |
| 年份範圍 | 2009–2026 |
| 選手數 | 35,769 |
| 來源數 | 12 |

### 各來源筆數

| 來源 | 筆數 |
|------|------|
| bravelog.tw | 43,423 |
| irunner.biji.co | 42,441 |
| cyclist.org.tw | 36,885 |
| tsu.com.tw | 24,515 |
| taiwanbike.org | 18,204 |
| twbike.org | 15,404 |
| focusline.com.tw | 7,644 |
| atsport.com.tw | 7,385 |
| cycling.org.tw | 4,104 |
| e-better.com.tw | 4,074 |
| sport-result.com | 3,539 |
| criterium.tw | 823 |

---

## 缺漏清單

### 【NOT_INGESTED】已辦、往年有收、今年成績尚未進來（最優先，2 場）

| 賽事 | 日期 | 推測來源 | 備注 |
|------|------|---------|------|
| 96聯賽苗栗站 仙山自行車登山賽 | 2026-10-18 | 96sporter PDF / Bravelog / tsu | 計時 Dynamic Intelligences；2026-11-06 查 sport-result.com 尚未公布；積分排名已出但無完賽時間；成績上線後重跑 sport-result 爬蟲 |
| 115年全國自由車揪你123公路挑戰賽 | 2026-11-01 | cycling.org.tw / tsu | Dynamic Intelligences 計時；sport-result.com 2026-11-06 尚未公布 |

---

### 【HELD_UNCHECKED + 無 status】已辦、成績尚未查到（12 場）

| 賽事 | 年份 | 推測來源 | 備注 |
|------|------|---------|------|
| TWB台灣自行車協會 彰化騎福 | 2026 | — | twbike.org、score.focusline、網路搜尋均查無（2026-11-06）；行事曆未載日期 |
| TIS崇越盃武嶺自行車挑戰賽（六月場次） | 2026 | bravelog.tw | 伊貝特成績站僅保留 sn 6903 後場次（約 2026-08~），全掃 6450–7120 未見，推定下架；若主辦補 PDF 可收 |
| TIS石門環湖羅馬公路佛陀KOM自行車經典賽 | 2026 | bravelog.tw | 同上，伊貝特 sn 6450–7120 未見 |
| 台灣登山大滿貫（雪巴）陽明山站 | 2026 | bravelog.tw | 同上 |
| 台灣登山大滿貫（雪巴）太平山站 | 2026 | bravelog.tw | 日期未確認；伊貝特成績站 2026-08~ 後場次裡也沒有，可能下架或今年未辦 |
| 台灣登山大滿貫（雪巴）大雪山站 | 2026 | bravelog.tw | 同上 |
| LIVDAY 冬之湯旅 | 2026 | bravelog.tw | 伊貝特 sn 6450–7120 未見，推定下架 |
| LIVDAY 初夏大山 | 2026 | bravelog.tw | 同上 |
| 蘭陽百K | 2026 | — | 2023/2025 由 focusline 計時已收；2026 focusline 無此場，尚未查到是否舉辦 |
| Ciao! Wilier 2000 x Thermaltake Bicycle | 2026 | bravelog.tw | 伊貝特 sn 6450–7120 未見，推定下架 |
| 瘋系列環台賽 | 2026 | bravelog.tw | 同上 |
| 左營單車 挑戰百里快樂行 | 2026 | bravelog.tw | 同上 |

---

### 【BLOCKED】成績存在但平台暫不支援（6 場）

| 賽事 | 年份 | 平台 | 值得開爬蟲？ |
|------|------|------|------------|
| TBA 第16屆雙主場輪霸西濱挑戰 | 2026 | bao-ming.com（機器人驗證） | 視流量決定；繞過驗證較複雜，建議低優先 |
| 台中春季繞圈賽 | 2026 | events.criterium.tw（Cloudflare 525；主站已恢復） | 是——criterium.tw 主站已恢復，events 子域若也恢復，直接重跑 criterium 爬蟲 |
| TCU三發國王盃中寮KOM單車挑戰賽 | 2026 | events.criterium.tw（Cloudflare 525） | 同上 |
| 春季TCU台中城市繞圈賽 | 2026 | events.criterium.tw（Cloudflare 525） | 同上 |
| 全國公路錦標賽暨選拔賽（二）成績總表 | 2022 | cycling.org.tw PDF（每組前 8 名，格式難解析） | 等協會補上完整成績冊再收 |
| 全國自由車公路菁英排名賽 | 2016 | cycling.org.tw PDF（每組前幾名） | 同上 |

---

### 【NOT_HELD 日期已過、該重新查】（4 場）

以下項目在 coverage.json 中標記為 NOT_HELD，但 `date` 欄位已早於今日（2026-12-03），應重新查驗是否已辦、成績是否公布。

| 賽事 | 原記錄日期 | 備注 |
|------|-----------|------|
| 96聯賽台東站 全國自由車公路錦標選拔賽 | 2026-10-31（行事曆） | 96sporter.com 官網顯示改期為 **2026-12-19**（報名至 11/9）；辦完後查 sport-result.com |
| 環騎5COOL 188K挑戰 | 2026-11-07 | 新出現於 RACE ON；辦完查驗（Bravelog / cyclist / tsu） |
| 2026TBA四極620自行車認證 | 2026-11-13 | 往年成績在 taiwanbike.org（已有爬蟲），辦完重爬 |
| TBA 北高360/四極620/雙塔520 認證 | 2026-11-13 | 往年成績在 taiwanbike.org（已有爬蟲），辦完重爬 |

---

<details>
<summary>其餘項目（NOT_HELD 未到期 / NO_RANKING / NO_EDITION / EXCLUDED）</summary>

#### NOT_HELD（日期未到或無確認日期，共 14 場）

| 賽事 | 預計日期 | 推測來源 | 備注 |
|------|---------|---------|------|
| TBA中華民國自行車協會 TBA 四極點620-超級認證 | 2026-11-13 起（note） | taiwanbike.org | 辦完重爬 taiwanbike.org |
| 騎士協會聯賽 S7 花蓮太平洋盃 | 2026-12-04~05（note） | cyclist.org.tw | 辦完應有 cyclist.org.tw PDF 成績 |
| 115年全國自由車公路錦標賽暨選拔賽 | 往年 11 月下旬 | cycling.org.tw | 2026-11-05 下載區無此場，辦完後查 |
| TWB 北高/雙塔/西三塔認證 | 往年 11 月中 | twbike.org / score.focusline | 2026-11-05 focusline 尚未列出 2026 場次 |
| 戀戀197 | 2026-12-06 | bravelog.tw | 辦完查驗 |
| 鯉魚潭山光水色100K限時挑戰賽 | 2026-12-12 | Bravelog / cyclist / tsu | 辦完查驗 |
| 石門羅馬百K自行車挑戰賽 | 2026-12-20 | — | 辦完查驗 |
| 經典新玉門關 x EDWONDER 公路自行車聯名賽 | 往年 11–12 月 | irunner.biji.co | 辦完後查驗 |
| 美利達盃單車嘉年華 | 往年 11–12 月 | irunner.biji.co | 辦完後查驗 |
| 輪躍台南單車嘉年華 | 往年 11–12 月 | irunner.biji.co | 辦完後查驗 |
| 秋季TCU台中城市繞圈賽 | 往年 11–12 月 | tsu.com.tw | 辦完後查驗 |
| 台中冬季繞圈賽 | 往年 11–12 月 | criterium.tw | 辦完後查驗 |
| 頂成ZIPP盃 府城Gravel Criterium | 往年 11–12 月 | tsu.com.tw | 辦完後查驗 |
| 2027瘋系列超級騎士挑戰賽 | 2027-01-01~02 | Bravelog / cyclist / tsu | 2027 場次，辦完查驗 |

#### NO_RANKING（無逐筆排名，不收，共 17 場）

| 賽事 | 備注 |
|------|------|
| 2026時代騎輪節 Wheels Ride Festival | 明示非競賽，計時僅供參考 |
| 騎遊茂林 輪轉山城自行車活動 | 休閒騎遊，無計時排名 |
| 2027萬眾騎BIKE | 媽祖遶境群眾騎乘，非競賽 |
| 屏東來義之心山嵐單車行 | 休閒團騎，查無成績頁 |
| 瘋系列 白毛山巔峰騎跡 | 完賽獎牌制，無總排 + ATSport |
| 南投旅遊百K挑戰 | 休閒小鎮漫遊，無排名 |
| 友誼萬歲〜關子嶺鐵馬行（biji） | 休閒團騎（lohasnet），無排名 |
| 雲林單車遊-梅好騎跡 咖啡探索之旅 | 休閒團騎；2025 停辦 |
| 友誼萬歲 關子嶺鐵馬行（biji，重複條目） | 同上 |
| 雙潭騎跡 單車嘉義 | 免費計時查詢「不排名」 |
| 瘋系列 八卦山傳奇100K限時挑戰賽 | 主辦明示無總排 + ATSport 計時 |
| 瘋系列 第二屆台灣瘋系列 谷關雪見硬漢200K限時挑戰賽 | 無總排 + ATSport（封鎖平台） |
| 明德競技 環湖饗宴-樂遊騎跑啟航 | 休閒性質，無排名 |
| Lydia & 欣欣「探索汐鴿」E起騎! | 社交團騎，無排名 |
| 中央山脈極致挑戰 | 僅完賽英雄榜/關門時間，無排名 |
| aYa 西進武嶺圓夢團（單日） | 嚮導團騎，非計時賽 |
| 樂遊苗栗一騎跑系列（6 場） | 嚮導團騎/集點健康活動，無排名 |

#### NO_EDITION（本年度無此場次，共 4 場）

| 賽事 | 年份 | 備注 |
|------|------|------|
| 96聯賽桃竹站 | 2026 | 2026 年只有 4 站，無桃竹站 |
| 雲嘉南霸天濱海自行車賽 | 2026 | 改辦休閒騎乘，iRunner 無 2026 場次，推定停辦 |
| GravelFundo 彰化員林 | 2026 | 2026 Gravel Fundo 只有 3 站，無彰化員林 |
| 臺灣KOM太平洋經典賽 | 2026 | 2026 年改回原賽「臺灣自行車登山王挑戰」，已收錄 |

#### EXCLUDED（刻意不收，共 2 場）

| 賽事 | 年份 | 原因 |
|------|------|------|
| 2012 輪轉花東單車嘉年華 | 2012 | 100K / 200K 兩組別回傳完全相同名單，無法分辨組別 |
| 自由車公路賽國手選拔積分賽排名 | 2025 | 僅積分排名，無完賽時間 |

</details>

---

## 說明

偵查（`scrapers/freshness_local.sh` / `discover.py`）與收錄（`scrapers/` 各爬蟲）均需在**維護者 Mac** 上進行；雲端代理因 IP 被賽事行事曆封鎖，無法代跑。請在 Mac 上執行後提交 `coverage.json` 更新至 repo。

本報告由雲端自動代理依 `web/public/data/v1/coverage.json`（2026-11-06）及 `web/public/data/v1/manifest.json` 產生，不含任何即時爬取資料。
