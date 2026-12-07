# 資料新鮮度週報

> 產生時間：2026-12-07 01:13 UTC
> coverage.json 更新時間：2026-11-06

**⚠️ coverage 已過期 31 天：維護者 Mac 上的 launchd 排程可能沒跑或沒提交；請在 Mac 上跑 `scrapers/freshness_local.sh` 並提交 coverage.json（雲端無法代跑）**

---

## 摘要

| 項目 | 數值 |
|---|---|
| 完賽筆數（網站顯示） | 213,740 |
| 場次（race editions） | 320 |
| 年份範圍 | 2009–2026 |
| 運動員 | 35,769 |

### 各來源筆數（coverage 審計，合計 208,441）

| 來源 | 筆數 |
|---|---|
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

| 賽事 | 日期 | 預期來源 | 備注 |
|---|---|---|---|
| 96聯賽苗栗站 仙山自行車登山賽 | 2026-10-18 | sport-result.com | 成績 2026-11-06 尚未公布；計時 Dynamic Intelligences，出現後重跑 sport-result 爬蟲 |
| 115年全國自由車揪你123公路挑戰賽 | 2026-11-01 | sport-result.com | Dynamic Intelligences 計時；2026-11-06 尚未公布 |

---

### 【HELD_UNCHECKED】已辦、成績尚未查到（優先，12 場）

| 賽事 | 年份 | 預期來源 | 備注 |
|---|---|---|---|
| TWB台灣自行車協會 彰化騎福 | 2026 | twbike.org / score.focusline | 行事曆無日期；twbike.org 和 score.focusline 均查不到（2026-11-06） |
| TIS崇越盃武嶺自行車挑戰賽（六月場次） | 2026 | bravelog.tw (e-better) | 伊貝特成績站 2026-08 以前場次已下架；若主辦另有 PDF 可補 |
| TIS石門環湖羅馬公路佛陀KOM自行車經典賽 | 2026 | bravelog.tw (e-better) | 同上 |
| 台灣登山大滿貫（雪巴）陽明山站 | 2026 | bravelog.tw (e-better) | 同上 |
| 台灣登山大滿貫（雪巴）太平山站 | 2026 | bravelog.tw (e-better) | 日期未確認；同上 |
| 台灣登山大滿貫（雪巴）大雪山站 | 2026 | bravelog.tw (e-better) | 日期未確認；同上 |
| LIVDAY 冬之湯旅 | 2026 | bravelog.tw (e-better) | 同上 |
| LIVDAY 初夏大山 | 2026 | bravelog.tw (e-better) | 同上 |
| 蘭陽百K | 2026 | focusline.com.tw | 2023/2025 由 focusline 計時已收錄；2026 年尚未查到場次 |
| Ciao! Wilier 2000 x Thermaltake Bicycle | 2026 | bravelog.tw (e-better) | 伊貝特成績頁推定已下架 |
| 瘋系列環台賽 | 2026 | bravelog.tw (e-better) | 同上 |
| 左營單車 挑戰百里快樂行 | 2026 | bravelog.tw (e-better) | 同上 |

---

### 【BLOCKED】有成績、平台尚不支援（6 場）

| 賽事 | 年份 | 平台 | 是否值得開爬蟲 |
|---|---|---|---|
| TBA 第16屆雙主場輪霸西濱挑戰 | 2026 | bao-ming.com | 有機器人驗證，難度高；2012–2015 舊成績是 taiwanbike.org XLS/OneDrive |
| 台中春季繞圈賽 | 2026 | events.criterium.tw | 主站 criterium.tw 已恢復，但 events 子域 Cloudflare 525；已有 criterium 爬蟲，恢復後可重跑 |
| TCU三發國王盃中寮KOM單車挑戰賽 | 2026 | events.criterium.tw | 同上（TCU 2026 成績改放此站） |
| 春季TCU台中城市繞圈賽 | 2026 | events.criterium.tw | 同上 |
| 全國公路錦標賽暨選拔賽（二）成績總表 | 2022 | cycling.org.tw PDF | 只有每組前 8 名摘要，無逐人成績；等協會補完整成績冊 |
| 全國自由車公路菁英排名賽 | 2016 | cycling.org.tw PDF | 同上（每組前幾名摘要） |

---

### 【NOT_HELD 日期已過、該重新查】（5 場）

| 賽事 | 原記載日期 | 備注 |
|---|---|---|
| 環騎5COOL 188K挑戰 | 2026-11-07 | 辦完查 Bravelog / cyclist / tsu |
| 2026TBA四極620自行車認証 | 2026-11-13 | 往年在 taiwanbike.org；辦完重爬 |
| TBA 北高360/四極620/雙塔520 認証 | 2026-11-13 | 同上 |
| 騎士協會聯賽 S7 花蓮太平洋盃 | 2026-12-04~05 | 聯賽末站，預期有 cyclist.org.tw PDF 成績 |
| 戀戀197 | 2026-12-06 | 預期在 bravelog.tw |

---

<details>
<summary>其餘項目（NOT_HELD 未來場次、NO_RANKING、NO_EDITION、EXCLUDED 等，展開）</summary>

### NOT_HELD（未來場次或無明確日期）

| 賽事 | 日期 / 預估 | 備注 |
|---|---|---|
| 96聯賽台東站 全國自由車公路錦標選拔賽 | 2026-12-19（官網） | 行事曆誤寫 10/31；官網實際 12/19（報名至 11/9） |
| 鯉魚潭山光水色100K限時挑戰賽 | 2026-12-12 | 限時挑戰，辦完查驗 |
| 石門羅馬百K自行車挑戰賽 | 2026-12-20 | 辦完查驗 |
| TBA中華民國自行車協會 TBA 四極點620超級認証 | 2026-11-13 起 | 往年在 taiwanbike.org；辦完重爬 |
| 115年全國自由車公路錦標賽暨選拔賽 | 11月下旬（往年） | cycling.org.tw 下載區；2026-11-06 尚未公布 |
| TWB 北高/雙塔/西三塔認証 | 11月中（往年） | score.focusline.com.tw |
| 經典新玉門關 x EDWONDER 公路自行車聯名賽 | 11–12月（往年） | irunner.biji.co |
| 美利達盃單車嘉年華 | 11–12月（往年） | irunner.biji.co |
| 輪躍台南單車嘉年華 | 11–12月（往年） | irunner.biji.co |
| 秋季TCU台中城市繞圈賽 | 11–12月（往年） | tsu.com.tw |
| 台中冬季繞圈賽 | 11–12月（往年） | criterium.tw |
| 頂成ZIPP盃 府城Gravel Criterium | 11–12月（往年） | tsu.com.tw |
| 2027瘋系列超級騎士挑戰賽 | 2027-01-01~02 | 瘋系列，恐無總排 |
| 2027萬眾騎BIKE | 2027-03-20 | 媽祖遶境群眾騎乘，非競賽 |

### NO_RANKING（無逐筆排名，不收）

2026時代騎輪節 Wheels Ride Festival、騎遊茂林 輪轉山城自行車活動、屏東來義之心山嵐單車行、瘋系列 白毛山巔峰騎跡、南投旅遊百K挑戰、友誼萬歲〜關子嶺鐵馬行、雲林單車遊-梅好騎跡（2025 停辦）、友誼萬歲 關子嶺鐵馬行、雙潭騎跡 單車嘉義、瘋系列 八卦山傳奇100K限時挑戰賽、瘋系列 谷關雪見硬漢200K限時挑戰賽、明德競技 環湖饗宴-樂遊騎跑啟航、Lydia & 欣欣「探索汐鴿」E起騎！、樂遊苗栗一騎跑系列（aYa 完封客十二宮、VJ 綠光海風、aYa 參探苗道、樂享山海、御風泊客、Doris 巨人之手、Tracy 逐浪登炎）、aYa 西進武嶺圓夢團（單日）、中央山脈極致挑戰（22 場合計）

### NO_EDITION（該年無此場次）

| 賽事 | 年份 | 說明 |
|---|---|---|
| 96聯賽桃竹站 | 2026 | 2026 年僅 4 站（台北、武嶺、苗栗、台東），無桃竹站 |
| 雲嘉南霸天濱海自行車賽 | 2026 | 推定停辦，改辦 3 場休閒騎乘 |
| GravelFundo 彰化員林 | 2026 | 2026 年無彰化員林站 |
| 臺灣KOM太平洋經典賽 | 2026 | 改回原賽「臺灣自行車登山王挑戰」（2026-10-31），已收錄 |

### EXCLUDED（刻意不收）

| 賽事 | 年份 | 原因 |
|---|---|---|
| 2012輪轉花東單車嘉年華 | 2012 | ATSport 100K/200K 兩組回傳完全相同名單，無法分辨組別 |
| 自由車公路賽國手選拔積分賽排名 | 2025 | 只有積分、無完賽時間，不收 |

</details>

---

偵查（`scrapers/freshness_local.sh`、`discover.py`）與成績收錄（`build_*.py`、`merge.py`）均在維護者 Mac 上執行；本雲端代理唯讀盤點，僅負責整理週報並開 PR。
