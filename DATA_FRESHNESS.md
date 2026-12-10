# 資料新鮮度週報

產生時間（UTC）：2026-12-10 01:14  
Coverage 更新時間：2026-11-06（距今 **34 天**）

---

> **⚠️ coverage 已過期 34 天：維護者 Mac 上的 launchd 排程可能沒跑或沒提交；請在 Mac 上跑 `scrapers/freshness_local.sh` 並提交 coverage.json（雲端無法代跑）**

---

## 摘要

| 項目 | 數值 |
|------|------|
| 完賽筆數（manifest stats.records） | 213,740 |
| 場次 | 224 |
| 年份範圍 | 2009–2026 |
| 海外賽事筆數 | 8,724 |

**各來源筆數（coverage.summary.by_source）：**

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

## 【NOT_INGESTED】已辦、往年有收、今年成績尚未進來（最優先，共 2 場）

| 賽事 | 日期 | 推測來源 | 備註 |
|------|------|----------|------|
| 96聯賽苗栗站 仙山自行車登山賽 | 2026-10-18 | 96sporter PDF / Bravelog / tsu | 計時為 Dynamic Intelligences；2026-11-06 查 sport-result.com 尚未公布；出現後重跑 sport-result 爬蟲 |
| 115年全國自由車揪你123公路挑戰賽 | 2026-11-01 | cycling.org.tw / tsu | 往年 Dynamic Intelligences 計時；2026-11-06 查 sport-result.com 尚未公布 |

---

## 【HELD_UNCHECKED】已辦但成績未查到（優先，共 12 場）

| 賽事 | 年份 | 推測來源 | 備註 |
|------|------|----------|------|
| TWB台灣自行車協會 彰化騎福 | 2026 | — | twbike.org / score.focusline / 網路均查無成績（2026-11-06） |
| TIS崇越盃武嶺自行車挑戰賽（六月場次） | 2026 | bravelog.tw | 伊貝特成績站 sn 6450–7120 未見，推定下架；若主辦另有 PDF 可補 |
| TIS石門環湖羅馬公路佛陀KOM自行車經典賽 | 2026 | bravelog.tw | 同上 |
| 台灣登山大滿貫（雪巴）陽明山站 | 2026 | bravelog.tw | 同上 |
| 台灣登山大滿貫（雪巴）太平山站 | 2026 | bravelog.tw | 伊貝特下架或今年未辦 |
| 台灣登山大滿貫（雪巴）大雪山站 | 2026 | bravelog.tw | 同上 |
| LIVDAY 冬之湯旅 | 2026 | bravelog.tw | 伊貝特成績站未見，推定下架 |
| LIVDAY 初夏大山 | 2026 | bravelog.tw | 同上 |
| 蘭陽百K | 2026 | focusline.com.tw | 2023/2025 由 focusline 計時已收錄；2026 年 focusline 未見場次 |
| Ciao! Wilier 2000 x Thermaltake Bicycle | 2026 | bravelog.tw | 伊貝特成績站未見，推定下架 |
| 瘋系列環台賽 | 2026 | bravelog.tw | 同上 |
| 左營單車 挑戰百里快樂行 | 2026 | bravelog.tw | 同上 |

---

## 【BLOCKED】有逐筆成績但平台尚不支援（共 6 場）

| 賽事 | 年份 | 平台 | 是否值得開爬蟲 |
|------|------|------|----------------|
| TBA 第16屆雙主場輪霸西濱挑戰 | 2026 | bao-ming.com | 有機器人驗證，難度高；2012–2015 舊成績是 taiwanbike.org XLS/OneDrive（可補爬） |
| 台中春季繞圈賽 | 2026 | events.criterium.tw | criterium.tw 主站已恢復（購物頁），events 子域仍 Cloudflare 525；**已有 criterium 爬蟲**，恢復後重跑即可 |
| TCU三發國王盃中寮KOM單車挑戰賽 | 2026 | events.criterium.tw | 同上 |
| 春季TCU台中城市繞圈賽 | 2026 | events.criterium.tw | 同上 |
| 全國公路錦標賽暨選拔賽（二）成績總表 | 2022 | cyclist.org.tw PDF | 只有每組前 8 名 1 頁表，無逐人成績；待協會補完整成績冊 |
| 全國自由車公路菁英排名賽 | 2016 | cyclist.org.tw PDF | 同上，只有總成績表 |

---

## 【NOT_HELD 日期已過】行事曆/備註日期已過、應重新查驗（共 8 場）

| 賽事 | 預計日期 | 推測來源 | 備註 |
|------|----------|----------|------|
| 環騎5COOL 188K挑戰 | 2026-11-07 | Bravelog / cyclist / tsu | 新出現於 RACE ON，辦完查驗 |
| 2026TBA四極620自行車認證 | 2026-11-13 | taiwanbike.org | 往年成績在 taiwanbike.org（已有爬蟲），辦完重爬 |
| TBA四極點620-超級認證（ensage） | 2026-11-13 起 | taiwanbike.org | 同上，ensage 行事曆另行標列 |
| TBA 北高360/四極620/雙塔520 認證 | 2026-11-13 | taiwanbike.org | 同上 |
| 115年全國自由車公路錦標賽暨選拔賽 | 往年 11 月下旬 | cycling.org.tw | 2026-11-05 下載區只有少年計時賽與中等學校公路賽，完整成績未公布 |
| TWB 北高/雙塔/西三塔認證 | 往年 11 月中 | twbike.org / score.focusline | 2026-11-05 focusline 尚未列出 2026 場次 |
| 騎士協會聯賽 S7 花蓮太平洋盃 | 2026-12-04~05 | cyclist.org.tw | 聯賽末站，辦完應有 cyclist.org.tw PDF 成績 |
| 戀戀197 | 2026-12-06 | bravelog.tw | 往年 11–12 月舉辦 |

---

<details>
<summary>其餘項目（NOT_HELD 未來 / NO_EDITION / NO_RANKING / EXCLUDED）</summary>

### NOT_HELD（辦完再查）

| 賽事 | 預計日期 | 推測來源 | 備註 |
|------|----------|----------|------|
| 96聯賽台東站 全國自由車公路錦標選拔賽 | 2026-12-19（行事曆誤寫 10/31） | 96sporter / sport-result.com | 辦完查 sport-result.com |
| 鯉魚潭山光水色100K限時挑戰賽 | 2026-12-12 | Bravelog / cyclist / tsu | 辦完查驗 |
| 石門羅馬百K自行車挑戰賽 | 2026-12-20 | — | 辦完查驗 |
| 2027瘋系列超級騎士挑戰賽 | 2027-01-01~02 | — | 恐無總排 |
| 2027萬眾騎BIKE | 2027-03-20 | — | 媽祖遶境群眾騎乘，非競賽 |
| 經典新玉門關 x EDWONDER 公路自行車聯名賽 | 往年 11–12 月 | irunner.biji.co | 辦完查驗 |
| 美利達盃單車嘉年華 | 往年 11–12 月 | irunner.biji.co | 辦完查驗 |
| 輪躍台南單車嘉年華 | 往年 11–12 月 | irunner.biji.co | 辦完查驗 |
| 秋季TCU台中城市繞圈賽 | 往年 11–12 月 | tsu.com.tw | 辦完查驗 |
| 台中冬季繞圈賽 | 往年 11–12 月 | criterium.tw | 辦完查驗 |
| 頂成ZIPP盃 府城Gravel Criterium | 往年 11–12 月 | tsu.com.tw | 辦完查驗 |
| TBA 北高360/四極620/雙塔520 認證 | 2026-11-13 | taiwanbike.org | 辦完重爬 taiwanbike.org |
| TWB 北高/雙塔/西三塔認證 | 往年 11 月中 | twbike.org | 辦完重爬 |

### NO_EDITION（2026 年無此場次）

| 賽事 | 備註 |
|------|------|
| 96聯賽桃竹站 | 2026 聯賽只有台北/武嶺/苗栗/台東四站，無桃竹站 |
| 雲嘉南霸天濱海自行車賽 | 推定停辦，2026 改辦三場休閒騎乘 |
| GravelFundo 彰化員林 | 2026 Gravel Fundo 系列無彰化站 |
| 臺灣KOM太平洋經典賽 | 2026 改回原賽「臺灣自行車登山王挑戰」，已收錄 |

### NO_RANKING（無逐筆排名，不收）

共 18 筆。涵蓋：時代騎輪節 Wheels Ride Festival、騎遊茂林輪轉山城、2027萬眾騎BIKE（群眾騎乘）、瘋系列系列賽（主辦明示無總排）、明德競技休閒騎跑系列、ensage 樂遊苗栗一騎跑系列（嚮導團騎）、中央山脈極致挑戰、aYa 西進武嶺圓夢團，及各地休閒騎乘與社交團騎。

### EXCLUDED（刻意不收）

| 賽事 | 年份 | 原因 |
|------|------|------|
| 2012 輪轉花東單車嘉年華 | 2012 | 100K 與 200K 兩組別 ATSport 成績名單完全相同，無法分辨路線 |
| 自由車公路賽國手選拔積分賽排名 | 2025 | 只有積分無完賽時間 |

</details>

---

## 說明

偵查（`scrapers/freshness_local.sh` → `discover.py`）與成績收錄均在**維護者 Mac** 上進行，每週一、四 08:30 台灣時間由 launchd 自動執行，結果寫進 `web/public/data/v1/coverage.json`，維護者確認後提交。**本雲端代理僅整理已提交的 coverage.json，不執行任何爬蟲或網路偵查。**
