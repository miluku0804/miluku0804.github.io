# 湊一桌

復古遊戲盒子第 8 款。明星三缺一式台灣 16 張麻將（橫式）：玩家對三家電腦，
6 位角色（QQ、哲哲、阿娟、阿榮、美玲姐、福哥）隨機抽 3 位上桌，各有性格、
四種誇張表情、專屬預錄語音與催牌台詞，8-bit 台式 BGM。
4 局快速／8 局標準，底 100／每台 50／起始 5,000，台型全部做齊逐條結算，
有人破產整場提前結算，棄牌下莊不結算不進榜。
雲端排行榜分模式各一張前 10 名（game ids: mahjong4 / mahjong8，只記玩家最終分數，可正可負）。

- 正式版：https://miluku0804.github.io/Cou-Yi-Zhuo/（portal repo subpath）
- 入口圖標定案 C 金字胡牌，180px PNG 由排行榜 Worker 供應 /mahjong-icon-180.png
- 表情圖與 78 句語音內嵌 base64 於 index.html（GitHub 只能推文字檔）
- cache: mahjong-v1；改 index.html 時同步 bump sw.js
- 本機原始碼：workspace/mahjong-site/（game-src.html + part2.js + part3.js + engine.js，build.py 建置）
