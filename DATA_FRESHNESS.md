# 資料新鮮度週報

**產生時間（UTC）**：2026-11-30 01:14 UTC
**coverage.json 更新時間**：2026-11-06 05:20 UTC（距今 **24 天**）

---

## ⚠️ coverage 已過期 24 天

維護者 Mac 上的 launchd 排程可能沒跑或沒提交；請在 Mac 上跑 `scrapers/freshness_local.sh` 並提交 `coverage.json`（雲端無法代跑）。

---

## 摘要

| 項目 | 數值 |
|------|------|
| **完賽筆數**（manifest stats.records） | **213,740** |
| **場次**（manifest） | 224 |
| **年份範圍** | 2009–2026 |
| **非完賽紀錄**（不計入總數） | 2,250 |

### 各來源筆數（coverage.summary.by_source）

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

### ⚡ NOT_INGESTED（已辦、往年有收、今年成績沒進來）— 2 場

| 賽事 | 日期 | 備註 |
|------|------|------|
| 96聯賽苗栗站 仙山自行車登山賽 | 2026-10-18 | 計時為 Dynamic Intelligences；2026-11-06 查 sport-result.com 尚未公布；待重跑 sport-result 爬蟲 |
| 115年全國自由車揪你123公路挑戰賽 | 2026-11-01 | 往年 Dynamic Intelligences 計時；2026-11-06 查 sport-result.com 尚未公布 |

---

### ⚠️ HELD_UNCHECKED（已辦、成績未公布或找不到）— 12 場

| 賽事 | 來源 | 備註 |
|------|------|------|
| TWB台灣自行車協會 彰化騎福 | ensage2026 | twbike.org、score.focusline 和網路搜尋都查不到成績（2026-11-06） |
| TIS崇越盃武嶺自行車挑戰賽（六月場次） | known_races | 伊貝特計時；e-better 成績站 2026-08 以前場次已下架，推定成績頁不存在，若有 PDF 可補 |
| TIS石門環湖羅馬公路佛陀KOM自行車經典賽 | known_races | 同上（伊貝特，成績頁已下架） |
| 台灣登山大滿貫自行車系列賽（雪巴）陽明山站 | known_races | 同上（伊貝特，成績頁已下架） |
| 台灣登山大滿貫自行車系列賽（雪巴）太平山站 | known_races | 同上（伊貝特，成績頁已下架，或 2026 未辦） |
| 台灣登山大滿貫自行車系列賽（雪巴）大雪山站 | known_races | 同上（伊貝特，成績頁已下架，或 2026 未辦） |
| LIVDAY 冬之湯旅 | known_races | 伊貝特計時，成績頁已下架 |
| LIVDAY 初夏大山 | known_races | 伊貝特計時，成績頁已下架 |
| 蘭陽百K | known_races | 2023/2025 由 focusline 計時；2026 focusline 無此場，尚未確認是否舉辦 |
| Ciao! Wilier 2000 x Thermaltake Bicycle | known_races | 伊貝特計時，成績頁已下架 |
| 瘋系列環台賽 | known_races | 伊貝特計時，成績頁已下架 |
| 左營單車 挑戰百里快樂行 | known_races | 伊貝特計時，成績頁已下架 |

---

### 🔒 BLOCKED（有成績但平台不支援）— 6 場

| 賽事 | 平台 | 是否值得開爬蟲 |
|------|------|---------------|
| TBA中華民國自行車協會 第16屆雙主場輪霸西濱挑戰 | bao-ming.com（機器人驗證） | 有逐筆成績，但需繞過驗證，難度高；2012–2015 舊成績是 taiwanbike.org xls |
| 台中春季繞圈賽 | criterium.tw（Cloudflare 525） | 爬蟲已存在（criterium.tw 已有 823 筆）；待 events.criterium.tw 恢復後重跑 |
| TCU三發國王盃中寮KOM單車挑戰賽 | events.criterium.tw（Cloudflare 525） | 同上；TCU 2026 成績已移至 events.criterium.tw |
| 春季TCU台中城市繞圈賽 | events.criterium.tw（Cloudflare 525） | 同上 |
| 全國公路錦標賽暨選拔賽(二)-成績總表（2022） | cycling.org.tw 1頁 PDF | 僅各組前8名總表，無逐人成績，待協會補上完整成績冊 |
| 全國自由車公路菁英排名賽（2016） | cycling.org.tw 1頁 PDF | 同上（僅前幾名總表） |

---

### 📅 NOT_HELD 日期已過、該重新查 — 7 場

今日（2026-11-30）以下 NOT_HELD 項目的預計日期已過，應在維護者 Mac 上重新查驗：

| 賽事 | 預計日期 | 備註 |
|------|----------|------|
| 96聯賽台東站 全國自由車公路錦標選拔賽 | 行事曆 2026-10-31 | 96sporter 官網為 **2026-12-19**（報名至 11/9）；請確認實際辦理日期 |
| 環騎5COOL 188K挑戰 | 2026-11-07 | RACE ON 新出現；辦完後查驗（Bravelog / cyclist / tsu） |
| 2026TBA四極點620自行車認證 | 2026-11-13 | 往年成績在 taiwanbike.org；辦完重爬 |
| TBA中華民國自行車協會 TBA 四極點620-超級認證 | 2026-11-13 起 | 同上（ensage 行事曆） |
| TBA 北高360/四極620/雙塔520 認證 | 2026-11-13 | 往年伊貝特計時 → taiwanbike.org；辦完重爬 |
| 115年全國自由車公路錦標賽暨選拔賽 | 往年 11 月下旬（推定 ~2026-11-22） | 2026-11-06 cycling.org.tw 下載區尚未出現；待補查 |
| TWB 北高/雙塔/西三塔認證 | 往年 11 月中（推定已辦） | 成績在 score.focusline.com.tw；2026-11-06 尚未列出 2026 場次 |

---

<details>
<summary>其餘 NOT_HELD / FOUND / NO_RANKING / NO_EDITION / OTHER_LEAGUE / EXCLUDED（點開）</summary>

### NOT_HELD（尚未辦、辦完再查）

| 賽事 | 預計日期 | 預期來源 |
|------|----------|----------|
| 騎士協會聯賽 S7 花蓮太平洋盃 | 2026-12-04~05 | cyclist.org.tw PDF |
| 鯉魚潭山光水色100K限時挑戰賽 | 2026-12-12 | Bravelog / cyclist / tsu |
| 戀戀197 | 2026-12-06 | bravelog.tw |
| 石門羅馬百K自行車挑戰賽 | 2026-12-20 | （待查） |
| 96聯賽台東站（12/19 官網版） | 2026-12-19 | sport-result.com |
| 經典新玉門關 x EDWONDER | 往年 11–12 月 | irunner.biji.co |
| 美利達盃單車嘉年華 | 往年 11–12 月 | irunner.biji.co |
| 輪躍台南單車嘉年華 | 往年 11–12 月 | irunner.biji.co |
| 秋季TCU台中城市繞圈賽 | 往年 11–12 月 | tsu.com.tw |
| 台中冬季繞圈賽 | 往年 11–12 月 | criterium.tw |
| 頂成ZIPP盃 府城Gravel Criterium | 往年 11–12 月 | tsu.com.tw |
| 2027瘋系列超級騎士挑戰賽 | 2027-01-01~02 | （恐無總排） |
| 2027萬眾騎BIKE | 2027-03-20 | （非競賽） |

### NO_RANKING（無逐筆排名，不收）

| 賽事 |
|------|
| 2026時代騎輪節 Wheels Ride Festival（明示非競賽） |
| 騎遊茂林 輪轉山城自行車活動（休閒騎遊） |
| 屏東來義之心山嵐單車行（休閒團騎） |
| 瘋系列 白毛山巔峰騎跡（無總排 + ATSport） |
| 南投旅遊百K挑戰（休閒） |
| 友誼萬歲〜關子嶺鐵馬行（lohasnet，無排名）×2 |
| 雲林單車遊-梅好騎跡 咖啡探索之旅（2025 停辦） |
| 雙潭騎跡 單車嘉義（免費計時查詢「不排名」） |
| 瘋系列 八卦山傳奇100K（無總排 + ATSport） |
| 瘋系列 谷關雪見硬漢200K（無總排 + ATSport） |
| 明德競技 環湖饗宴 樂遊騎跑（ctrun.com.tw，休閒） |
| Lydia & 欣欣「探索汐鴿」E起騎（社交團騎） |
| 樂遊苗栗一騎跑系列（嚮導團騎）×6 |
| aYa 西進武嶺圓夢團（嚮導團騎） |
| 中央山脈極致挑戰（僅完賽英雄榜） |
| 2027萬眾騎BIKE（群眾騎乘） |

### NO_EDITION（2026 年未辦此站）

| 賽事 | 說明 |
|------|------|
| 96聯賽桃竹站 | 2026 只有 4 站，無桃竹站 |
| 雲嘉南霸天濱海自行車賽 | 推定 2026 停辦（改辦休閒騎乘） |
| GravelFundo 彰化員林 | 2026 無此站 |
| 臺灣KOM太平洋經典賽 | 2026 改回原名「臺灣自行車登山王挑戰」，已收錄 |

### EXCLUDED（刻意不收）

| 賽事 | 原因 |
|------|------|
| 2012 輪轉花東單車嘉年華 | 100K/200K 兩組別成績名單完全相同，無法分辨 |
| 自由車公路賽國手選拔積分賽排名（2025） | 只有積分，無完賽時間 |

</details>

---

## 說明

- 偵查（discover.py、行事曆爬取）與收錄（scrapers/）均在**維護者 Mac** 上進行。
- 雲端自動代理只整理已提交的 `coverage.json`，不執行網路偵查。
- coverage.json 由 Mac 上的 launchd 排程（週一 / 週四 08:30 台灣時間）更新後手動提交。
