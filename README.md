# 地圖圖磚金字塔 Map Tile Pyramid

單一自包含 `index.html`，零外部相依，繁體中文介面，手機優先。不載入任何真實地圖圖磚，僅示範圖磚數學。

## 功能

- Web Mercator（XYZ / slippy map）經緯度 ↔ 圖磚座標換算，含緯度截斷（±85.0511°）與經度換日線處理。
- 圖磚邊界（西北／東南角經緯度）、各縮放層級 z=0～19 的地面解析度（m/px）、圖磚地面邊長與全球圖磚總數表。
- 任意視窗（寬×高像素）覆蓋計算：需要幾欄×幾列、共幾張圖磚，x 跨換日線取模、y 截在世界邊界。
- 經緯度範圍覆蓋計算（含跨換日線範圍）。
- Canvas 圖磚格網視覺化，標示 z/x/y 與中心點在圖磚內的相對位置；台北／高雄／東京／赤道預設。
- `window.__app` 暴露 `latLngToTile / tileToLatLng / tileBounds / resolution / tileCount / coverage / coverageCount / viewportCoverage / latLngToPixel / pixelToLatLng` 等純函式與狀態，供測試使用。

## 免責聲明

非營利教育用途，教學示意，合成/示範資料。本頁僅示範圖磚數學，不載入任何真實地圖圖磚；座標換算為教學用途。
