# 系統設計說明書（System Design Document, SDD）

## 一、需求與系統模組對照表（F01–F05 ↔ P01–P05）

| 系統模組編號 | 對應需求 | 模組名稱 | 核心技術實作與函式對應 |
| :--- | :--- | :--- | :--- |
| **P01** | F01 | 前情提要狀態機與 Fisher-Yates 洗牌引擎 | `CUTSCENE_FRAMES`（4 幕劇情狀態機）與 `generateShuffledCards()`（原地隨機置換並排除預設通關序列 `WINNING_SEQUENCE`）。 |
| **P02** | F02 | 卡片互動控制器與衛教 Modal 渲染模組 | `openCardModal()`、`confirmCardAction()` 搭配 `CARDS_DATA` 資料陣列與 `renderStageScene()` SVG 動態場景切換器。 |
| **P03** | F03 | 隨機突發情境事件引擎 | `RANDOM_EVENTS`（4 組生活情境題庫）、`checkAndTriggerRandomEvent()` 與 `resolveRandomEvent()`。 |
| **P04** | F04 | 連攜進化演算與三結局收斂判定引擎 | `applyEvolutionAndBP()`（計算 `Lv.0`～`Lv.3` 進化等級、連攜加成 `comboCount` 與血壓變化）及 `evaluateEnding()`。 |
| **P05** | F05 | 跨齡注音轉換、高齡字級與多媒體引擎 | `toKidRuby()`（垂直注音 HTML 生成器）、`setFontScale()`（CSS `data-font-scale` 級距控制）、`SoundEngine`（Tone.js）與 `speakText()`（Web Speech API）。 |

---

## 二、系統資料流與狀態機架構圖

```text
[1. 首頁設定層 (screen-title)]
    選擇使用者模式 (adult 成人衛教版 / kid 小朋友注音版) + 長輩字體級距 (normal / large / xlarge)
           │
           ▼
[2. 前情提要動畫層 (screen-cutscene)]
    4 幕劇情演出：60 歲無症狀男性 ──► 運動後血壓 180/120 mmHg ──► 四大急症徵兆 ──► 體力不支倒地
           │
           ▼
[3. 卡片洗牌引擎 (generateShuffledCards)]
    採用 Fisher-Yates 演算法隨機打亂 6 張照護卡片排列，並確保不等於 WINNING_SEQUENCE
           │
           ▼
[4. 主遊戲互動循環 (screen-game)]
    玩家點擊卡片 ──► 衛教彈跳視窗 + AI 語音朗讀 ──► 確認執行
         ├── 更新 selectedOrder 序列 & 觸發 SVG 舞台角色與環境特效 (renderStageScene)
         ├── 執行臨床順序與連攜進化演算 (applyEvolutionAndBP)：更新 Lv.1~Lv.MAX 與即時血壓/心電圖
         └── 第 2、4 步（兒童模式第 3 步）觸發突發情境考驗 (checkAndTriggerRandomEvent)
           │ (6 張卡片全數執行完畢)
           ▼
[5. 三結局收斂判定引擎 (evaluateEnding)]
    ├── 結局一（完美結局）：首選「醫生小人」急救 + 達標進化等級與穩定血壓 + 零應變失誤
    ├── 結局二（思考結局）：有介入治療但順序或突發狀況應對仍有優化空間（兒童模式溫和引導收斂）
    └── 結局三（悲劇結局）：成人模式下未優先急救且血壓仍處危象或多次應變錯誤，延誤就醫致死
```

---

## 三、核心資料結構（`gameState` 與 `CARDS_DATA` Schema）

### 3.1 全局狀態物件（`gameState`）
* `userMode`: `'adult' | 'kid'`（控制文字難度、注音標註、小幫手橫幅與結局保護機制）
* `fontScale`: `'normal' | 'large' | 'xlarge'`（控制純文字放大比例 `100%` / `+22%` / `+42%`）
* `selectedOrder`: `string[]`（記錄玩家實際點擊的卡片 ID 序列，例如 `['doctor', 'pills', 'bp_monitor', ...]`）
* `levels`: `{ doctor, bp_monitor, low_salt, coat, pills, heart }`（各項目當前進化等級，`0`＝未啟動、`1`＝基礎、`2`＝進階、`3`＝`Lv.MAX`）
* `sysBP` / `diaBP`: 初始值 `180` / `120`（mmHg），隨臨床處置與突發事件即時增減並同步更新儀表板與心電圖心率（`HR = Math.round(sysBP * 0.72)`）。

### 3.2 連攜進化與三結局判定邏輯（`applyEvolutionAndBP` & `evaluateEnding`）
1. **急救前置權重（Stage 1）**：`doctor` 置於第 1 步（`stepIdx === 0`）時直接升至 `Lv.MAX`（等級 3）並大幅降壓（`-28/-18 mmHg`）；若未優先點擊醫生，其他日常保養卡片僅能獲得基礎等級（`Lv.1`），反映「急症期不能只靠吃清淡或穿大衣取代緊急醫療」的臨床原則。
2. **醫藥與監測連攜（Stage 2）**：在醫生急救後依序執行 `pills`（規律服藥）與 `bp_monitor`（早晚量血壓），可觸發連攜加成（`comboCount++`）並雙雙升至 `Lv.MAX`。
3. **生活型態全面進化（Stage 3）**：在醫療穩定後執行 `low_salt`（低鹽飲食）、`coat`（保暖大衣）與壓軸 `heart`（心情放鬆規律作息），可帶動已完成項目一併升至 `Lv.MAX`，達成完美結局。
