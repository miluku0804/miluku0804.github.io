# 華容道

水墨戰場風滑塊益智，復古遊戲盒子的第五款遊戲（正式版源碼，本地製作、尚未發布）。

玩法：拖曳木牌（可連續轉彎，放手算 1 步），把曹操移到下方出口。12 關依序解鎖
（入門／進階／經典挑戰，「橫刀立馬」壓軸，最佳步數 28–81），已通關可重玩，
重玩最新成績取代該關舊成績。提示 +5 步、悔棋步數不退、古箏 BGM「月下竹影」（E3，慢起漸強轉慢、循環）＋木牌音效，
暫停對話窗可回 🏠 返回盒子，進度存 localStorage（`huarong-progress-v1`）。
求解演示（小葉定案）：該關重新開局累計滿 10 次後，「重新」對話窗才出現
「求解演示」；從初始布局自動走完標準最佳解法（可暫停/調速/停止），
不算分、不通關、不進結算，看完或中途停止都回到初始布局重新開局。

結算接雲端排行榜（`game=huarong`）：按「結算」顯示通關數／總步數／總時間
（各已通關關卡最新成績加總）與雲端前十榜，排名通關多 → 步數少 → 時間短；
進榜才輸入名字（共用 `gamebox_player_name`），同名已有更好成績不覆蓋；
結算後繼續玩、可再結算。抓不到榜顯示「排行榜暫時無法載入」，不擋繼續玩／返回盒子。
支援離線快取（`huarong-v3`，排行榜 API 永不快取）；主畫面圖標由排行榜 Worker
服務 `huarong-icon-180.png`（本地副本 `icon-final-180.png` 供對照）。

## 重建

`index.html` 是自包含單檔（背景／毛筆字體／紋理／關卡資料全內嵌），由
`template.html` 組裝：

```sh
python3 build.py   # 需同目錄 levels.json、font-subset.woff2、tex-*.jpg，
                   # 背景圖取 ../huarong-mockup/background-2026-12-17.jpg
```

紋理重產：`python3 make-textures.py`（裁自 `../huarong-mockup/asset-sheet-2026-12-17.jpg`）；
字體子集重產：`python3 make-font.py`（Yuji Boku，需 fontTools）。

## 測試

```sh
node test.js       # 純邏輯：解鎖、結算、雲端榜 mock、拖曳/提示/悔棋迴歸
node test-ui.js    # 無頭 Chrome：402×874 / 402×740 版面、選關鎖定、結算 mock、截圖
```
