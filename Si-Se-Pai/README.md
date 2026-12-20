# 四色牌・十胡仔

復古遊戲盒子第 6 款。台灣四色牌（十胡仔）四人對局：玩家對三家電腦，
1／3／5 局模式累計計分結算，雲端排行榜分模式各一張前 10 名
（game ids: sicolor1 / sicolor3 / sicolor5，只記玩家總分，可正可負）。

- 正式版：https://miluku0804.github.io/Si-Se-Pai/（portal repo subpath）
- 入口圖標定案 A 四色扇形牌，180px PNG 由排行榜 Worker 供應 /sicolor-icon-180.png
- 喊聲 MP3 與牌面素材內嵌 base64 於 index.html（GitHub 只能推文字檔）
- cache: sicolor-v1；改 index.html 時同步 bump sw.js
- 來源：試玩版 Muse Space si-se-pai-shi-wan-ban 匯出後以 build.py 轉正式版
  （雲端榜、喊聲內嵌、manifest/sw/圖標），規格見 workspace/sicolor-mockup/SPEC.md
