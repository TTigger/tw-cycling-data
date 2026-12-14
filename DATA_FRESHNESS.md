# 資料新鮮度週報

> **產生時間（UTC）**：2026-12-14 01:13 UTC
> **coverage.json 更新時間**：2026-11-06 05:20 UTC（git commit）

**⚠️ coverage 已過期 38 天：維護者 Mac 上的 launchd 排程可能沒跑或沒提交；請在 Mac 上跑 `scrapers/freshness_local.sh` 並提交 coverage.json（雲端無法代跑）**

---

## 摘要

| 項目 | 數值 |
|------|------|
| 完賽筆數（網站顯示，manifest stats.records） | 213,740 |
| 場次（coverage） | 221 場 |
| 年份範圍 | 2009–2026 |

### 來源分佈（依 coverage.json by_source）

| 來源 | 筆數 |
|------|-----:|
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
| **合計（coverage.summary.rows）** | **208,441** |

> 注：manifest.stats.records（213,740）為網站顯示的完賽筆數，含 coverage 更新後新收錄的部分；coverage.summary.rows（208,441）為 coverage 盤點時的基準數。

---

## 【NOT_INGESTED】已辦、往年有收、今年成績尚未進來 ⚡最優先

| 賽事 | 日期 | 推測來源 | 備註 |
|------|------|---------|------|
| 96聯賽苗栗站 仙山自行車登山賽 | 2026-10-18 | 96sporter PDF / Bravelog / tsu（96系列） | 計時 Dynamic Intelligences；2026-11-06 查 sport-result.com 尚未公布；待成績上線後重跑 sport-result 爬蟲 |
| 115年全國自由車揪你123公路挑戰賽 | 2026-11-01 | cycling.org.tw / tsu | 往年 Dynamic Intelligences 計時，成績應在 sport-result.com；2026-11-06 尚未公布 |

---

## 【HELD_UNCHECKED + 無 status】已辦、成績尚未查到

| 賽事 | 年份 | 推測來源 | 備註 |
|------|------|---------|------|
| TWB台灣自行車協會 彰化騎福 | 2026 | twbike.org / score.focusline | 行事曆無日期；twbike.org、score.focusline 及網路搜尋均查無成績（2026-11-06） |
| TIS崇越盃武嶺自行車挑戰賽（六月場次） | 2026 | bravelog.tw（伊貝特） | 伊貝特成績站僅保留 2026-08 以後場次（sn 6903+），此場推定已下架；主辦如公告 PDF 可補 |
| TIS石門環湖羅馬公路佛陀KOM自行車經典賽 | 2026 | bravelog.tw（伊貝特） | 同上 |
| 台灣登山大滿貫（雪巴）陽明山站 | 2026 | bravelog.tw（伊貝特） | 同上 |
| 台灣登山大滿貫（雪巴）太平洋山站 | 2026 | bravelog.tw（伊貝特） | 日期未確認；伊貝特成績站無此場，可能已下架或今年未辦 |
| 台灣登山大滿貫（雪巴）大雪山站 | 2026 | bravelog.tw（伊貝特） | 同上 |
| LIVDAY 冬之湯旅 | 2026 | bravelog.tw（伊貝特） | 伊貝特成績站已下架 |
| LIVDAY 初夏大山 | 2026 | bravelog.tw（伊貝特） | 同上 |
| 蘭陽百K | 2026 | focusline.com.tw / eventpal | 2023/2025 年 focusline 有收；2026 年 focusline 無此場，是否舉辦待查 |
| Ciao! Wilier 2000 x Thermaltake Bicycle | 2026 | bravelog.tw（伊貝特） | 伊貝特成績站已下架 |
| 瘋系列環台賽 | 2026 | bravelog.tw（伊貝特） | 同上 |
| 左營單車 挑戰百里快樂行 | 2026 | bravelog.tw（伊貝特） | 同上 |

---

## 【BLOCKED】有逐筆成績，但在本站還不支援的平台

| 賽事 | 年份 | 平台 | 開爬蟲建議 |
|------|------|------|-----------|
| TBA 第16屆雙主場輪霸西濱挑戰 | 2026 | bao-ming.com | 有機器人驗證，不繞過；2012–2015 舊成績為 taiwanbike.org xls / OneDrive 連結，有存量但需人工確認 |
| 台中春季繞圈賽 | 2026 | events.criterium.tw | Cloudflare 525（2026-11-06）；主站 criterium.tw 已恢復，建議恢復後重跑 criterium 爬蟲（有存量值得開） |
| TCU三發國王盃中寮KOM單車挑戰賽 | 2026 | events.criterium.tw | 同上，TCU 2026 年成績已改放此站 |
| 春季TCU台中城市繞圈賽 | 2026 | events.criterium.tw | 同上 |
| 全國公路錦標賽暨選拔賽(二)成績總表 | 2022 | cycling.org.tw PDF | 每組僅前 8 名，格式無法可靠逐人解析；等協會補完整成績冊 |
| 全國自由車公路菁英排名賽 | 2016 | cycling.org.tw PDF | 只有 1 頁總成績表，同上 |

---

## 【NOT_HELD 日期已過、該重新查】

以下項目在上次盤點（2026-11-06）時標記為「未辦」，但日期已過，應重新確認成績是否公布：

| 賽事 | 預定日期 | 推測來源 | 備註 |
|------|---------|---------|------|
| 環騎5COOL 188K挑戰 | 2026-11-07 | Bravelog / cyclist / tsu | 辦完查驗 |
| 2026TBA四極620自行車認證 | 2026-11-13 | taiwanbike.org | 辦完重爬 taiwanbike.org |
| TBA 北高360/四極620/雙塔520 認證 | 2026-11-13 | taiwanbike.org | 往年伊貝特計時，成績在 taiwanbike.org；辦完重爬 |
| 騎士協會聯賽 S7 花蓮太平洋盃 | 2026-12-04~05（備註） | cyclist.org.tw | 辦完應有 cyclist.org.tw PDF |
| 戀戀197 | 2026-12-06 | bravelog.tw | 辦完查驗 |
| 鯉魚潭山光水色100K限時挑戰賽 | 2026-12-12 | Bravelog / cyclist / tsu | 辦完查驗 |

以下無 `date` 欄位但備註顯示往年 11–12 月舉辦，建議確認是否已辦及成績狀況：

- **115年全國自由車公路錦標賽暨選拔賽**（往年 11 月下旬；cycling.org.tw）
- **TWB 北高/雙塔/西三塔認證**（往年 11 月中；score.focusline.com.tw）
- **經典新玉門關 x EDWONDER 公路自行車聯名賽**（往年 11–12 月；irunner.biji.co）
- **美利達盃單車嘉年華**（往年 11–12 月；irunner.biji.co）
- **輪躍台南單車嘉年華**（往年 11–12 月；irunner.biji.co）
- **秋季TCU台中城市繞圈賽**（往年 11–12 月；tsu.com.tw）
- **台中冬季繞圈賽**（往年 11–12 月；criterium.tw）
- **頂成ZIPP盃 府城Gravel Criterium**（往年 11–12 月；tsu.com.tw）

---

<details>
<summary>其餘缺漏（NOT_HELD 未來場次、NO_RANKING、NO_EDITION、EXCLUDED）簡表</summary>

### NOT_HELD（日期未到）

| 賽事 | 預定日期 / 備註 |
|------|--------------|
| 96聯賽台東站 全國自由車公路錦標選拔賽 | 2026-12-19（官網日期，行事曆誤標 10/31）；辦完查 sport-result.com |
| 石門羅馬百K自行車挑戰賽 | 2026-12-20；辦完查驗 |
| TBA中華民國自行車協會 TBA 四極點620-超級認證 | 日期未確認；辦完重爬 taiwanbike.org |
| 2027瘋系列超級騎士挑戰賽 | 2027-01-01~02；瘋系列，恐無總排 |
| 115年全國自由車公路錦標賽暨選拔賽 | 往年 11 月下旬（上次盤點時尚未辦）；辦完查 cycling.org.tw |
| TWB 北高/雙塔/西三塔認證 | 往年 11 月中（上次盤點時尚未辦）；辦完查 score.focusline.com.tw |
| 經典新玉門關 x EDWONDER 公路自行車聯名賽 | 往年 11–12 月（上次盤點時尚未辦）；irunner.biji.co |
| 美利達盃單車嘉年華 | 往年 11–12 月（上次盤點時尚未辦）；irunner.biji.co |
| 輪躍台南單車嘉年華 | 往年 11–12 月（上次盤點時尚未辦）；irunner.biji.co |
| 秋季TCU台中城市繞圈賽 | 往年 11–12 月（上次盤點時尚未辦）；tsu.com.tw |
| 台中冬季繞圈賽 | 往年 11–12 月（上次盤點時尚未辦）；criterium.tw |
| 頂成ZIPP盃 府城Gravel Criterium | 往年 11–12 月（上次盤點時尚未辦）；tsu.com.tw |
| 2027萬眾騎BIKE | 2027-03-20；媽祖遶境群眾騎乘，非競賽 |

### NO_RANKING（無逐筆排名）

行事曆中明示非競賽或無總排的活動（2026 時代騎輪節 Wheels Ride Festival、騎遊茂林 輪轉山城、瘋系列 八卦山傳奇、瘋系列 谷關雪見硬漢200K、明德競技 樂遊騎跑等），以及多場運動筆記嚮導團騎（樂遊苗栗一騎跑系列、aYa 西進武嶺、汐鴿休閒等）和多場 biji2025 休閒活動（來義之心山嵐、白毛山巔峰、南投旅遊百K、友誼萬歲 關子嶺等）。

### NO_EDITION（今年未辦這站）

| 賽事 | 年份 | 備註 |
|------|------|------|
| 96聯賽桃竹站 | 2026 | 2026 年 96 聯賽只有台北/武嶺/苗栗/台東 4 站，無桃竹站 |
| 雲嘉南霸天濱海自行車賽 | 2026 | 推定停辦；iRunner 無 2026 場次 |
| GravelFundo 彰化員林 | 2026 | 2026 年 Gravel Fundo 無彰化員林站 |
| 臺灣KOM太平洋經典賽 | 2026 | 2026 年改回「臺灣自行車登山王挑戰」，已收錄 |

### EXCLUDED（刻意不收）

| 賽事 | 年份 | 原因 |
|------|------|------|
| 2012 輪轉花東單車嘉年華 | 2012 | ATSport 100K / 200K 兩組別回傳完全相同名單，無法分辨 |
| 自由車公路賽國手選拔積分賽排名 | 2025 | 只有積分，無完賽時間 |

</details>

---

> **偵查與收錄均在維護者 Mac 上進行。** 本報告由雲端代理（唯讀）自動彙整已提交的 `web/public/data/v1/coverage.json`，不執行 `scrapers/discover.py`，不抓行事曆或成績，不觸動資料集或 build。真正的偵查由 Mac launchd（週一/週四 08:30 台灣時間）執行 `scrapers/freshness_local.sh` → `discover.py`，結果寫入 `coverage.json` 並由維護者確認後提交。
