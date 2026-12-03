# 環境動態特效與音訊引擎說明

1. **CSS Keyframes 視覺動態特效（定義於 `index.html` `<style>` 區塊）**：
   * `anim-snow-1/2/3` & `anim-wind`：用於「大衣」卡片場景，模擬寒流冷風與飄雪環境，襯托阿伯穿大衣戴帽手套後神情溫暖不受寒的對比效果。
   * `anim-sun`：用於「愛心」卡片場景，模擬溫暖陽光持續旋轉光芒，象徵心情放鬆與規律作息。
   * `anim-drip`：用於「醫生小人」卡片場景，模擬點滴瓶藥液滴落動態。
   * `anim-ecg`：用於舞台左上角即時心電圖脈搏監視器，波形隨心率持續捲動。
   * `anim-toast-up`：用於觸發連攜升級（`Lv.MAX`）時的浮動獎勵提示框。
2. **Tone.js 治癒系背景音樂與自動降噪（`SoundEngine`）**：
   * 採用 `Cmaj7 → Am7 → Fmaj7 → G6` 柔和進行曲，並實作 `duckForVoice(isSpeaking)`：當 Web Speech API 朗讀衛教內容時自動將背景音樂音量調降 10 dB，確保長輩與孩童清晰聽見語音導讀。
