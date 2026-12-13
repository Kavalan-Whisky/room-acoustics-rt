# 房間聲學 RT60｜影像源法脈衝響應 Room Acoustics

單檔 `index.html`，無外部相依（無 CDN），zh-Hant 介面，手機優先。

## 功能
- 可調房間長寬高、牆面/地板/天花板吸音係數 α、聲源與聆聽位置、影像源階數；5 種預設（客廳、磁磚浴室、教室、小型音樂廳、錄音室）。
- Sabine 與 Eyring RT60、平均吸音、臨界距離、直達聲延遲。
- 影像源法（image-source method）計算早期反射：到達時間、路徑、階數、相對 dB，echogram 柱狀圖與表格。
- 混合式脈衝響應 IR：早期影像源尖峰 + 指數衰減隨機噪聲晚期尾巴（−60 dB @ RT60），立體聲；Schroeder 能量衰減曲線並由斜率估計 RT60。
- 2D 俯視平面圖與聲線鏡面反射視覺化。
- WebAudio ConvolverNode 試聽：合成撥弦琶音 / 拍手 / 人聲母音，乾聲 vs 房間版（wet 比例可調），也可單聽 IR。不需麥克風、不上傳資料。

## 簡化與限制
鞋盒房間、寬頻單一吸音係數、聲源/聆聽高度固定；未模擬頻率相依吸音、空氣吸收、繞射、散射與房間模態。教學用途，不可取代專業聲學量測或設計。

## 測試
`window.__app` 暴露核心函式（sabineRT60、eyringRT60、imageSources、generateIR、energyDecayCurve、rayPaths2D 等），jsdom 測試驗證公式與衰減行為。
