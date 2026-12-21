# 野球拳

復古遊戲盒子第 7 款。剪刀石頭布猜拳對戰：打巴掌（上班族大叔）／彈額頭
（雙馬尾女學生）兩模式，5 戰 3 勝，電腦出拳純隨機，力道條暴擊區、
防禦抓時機、平手加倍；打擊音效是小葉親錄的 papa，猜拳喊聲日語
「じゃんけんぽん！」兩角色各一聲。

- 正式版：https://miluku0804.github.io/Yakyu-Ken/（portal repo subpath）
- 雲端排行榜兩模式同一張榜（game id: yakyu）：贏下整場才登錄，
  分數 = 三局剩餘生命總和（最高 300），同分比整場時間短者優先，
  紀錄名字／模式／分數／時間／日期
- 入口圖標定案 B 大叔腫臉，180px PNG 由排行榜 Worker 供應 /yakyu-icon-180.png
- 圖片與音效內嵌 base64 於 index.html（GitHub 只能推文字檔）
- cache: yakyu-v1；改 index.html 時同步 bump sw.js
- 來源：試玩版 Muse Space ye-qiu-quan-shi-wan-ban 匯出後以
  workspace/yakyu-ken-site/build.py 轉正式版（雲端榜、返回盒子、
  manifest/sw/圖標），規格見 workspace/yakyu-ken-preview/SPEC-v2.md
