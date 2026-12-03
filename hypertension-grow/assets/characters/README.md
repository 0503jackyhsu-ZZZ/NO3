# 角色向量圖素架構說明（`UncleArt` System）

本專案為確保在 Google Sites 全版面內嵌及跨裝置（桌機／平板／手機）瀏覽時達成 **零延遲、零破圖、高解析度無損縮放**，將組員陳詩妤繪製之角色草圖轉化為純前端內嵌向量元件庫（封裝於 `index.html` 的 `UncleArt` 物件中）：

* `UncleArt.renderHead(mood, hasHat)`：繪製 60 歲長輩特徵（花白頭髮與鬢角、銀框老花眼鏡、慈祥濃眉），支援 `normal`（微笑）、`happy`（開心彎眼）、`dizzy`（暈眩叉叉眼）、`sweat`（冒汗潮紅）、`collapsed`（緊閉雙眼）五種神情。
* `UncleArt.renderStanding({ mood, isWarm, isEnergetic, isWaving })`：繪製立姿 Q 版阿伯，支援一般服裝、紅色冬季保暖大衣＋黃色圍巾毛帽手套（`isWarm: true`）、雙手叉腰充滿活力（`isEnergetic: true`）與親切揮手（`isWaving: true`）。
* `UncleArt.renderCollapsed(hasCoat)`：繪製運動後血壓驟升至 `180/120 mmHg` 急症倒地姿態，搭配旋轉暈眩星星與閃電警示符號。
