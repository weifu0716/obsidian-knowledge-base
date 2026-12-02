# Obsidian 知識庫｜讓 AI 幫你把學到的東西整理好

[ai-toolkit](https://github.com/weifu0716/ai-toolkit) 的延伸工具。先裝好 ai-toolkit 的基地，再裝這個。

裝完之後，你的家資料夾裡會多一個 `知識庫/`，用免費的 Obsidian 打開來看：

- 你跟 AI 做完一件事，AI 會判斷這次有沒有值得留的做法、決定、踩過的坑，有就寫進去。你不用記得寫筆記。
- 網路上看到好文章，按一下就存進來。
- 收進來的東西累積多了，AI 開場會順手問你要不要整理。

> 不裝這個也沒關係：AI 讀的是資料夾裡的文字檔，不需要 Obsidian。這個工具是給**想自己翻、自己看**筆記的人。

## 怎麼裝

用你的 AI（Claude、Codex、AntiGravity、Cursor⋯⋯哪家都可以）打開你的家資料夾（裝 ai-toolkit 時選的那個），把這個網址貼給 AI，說：

> 照這個幫我裝知識庫。

## 給 AI：使用者剛把這個網址貼給你

1. 先確認你開著的是使用者的家資料夾：裡面要有家規 `AGENTS.md`（舊版基地是 `CLAUDE.md`＋`AGENTS.md` 兩份，也算）和 `裝備清單.md`。沒有的話先停，請他把 https://github.com/weifu0716/ai-toolkit 貼給你、先裝基地。
2. 把施工單原文抓下來（不要用會摘要內容的網頁讀取工具；Windows 把 `curl` 換成 `curl.exe`）：

   ```text
   curl -fsSL --create-dirs -o 工具包/延伸/obsidian-knowledge-base.md https://raw.githubusercontent.com/weifu0716/obsidian-knowledge-base/main/INSTALL.md
   ```

3. 讀 `工具包/延伸/obsidian-knowledge-base.md`，照它做。ai-toolkit `START_HERE.md` 的總規則（一次一件事、要跳允許前先講、碰到錢先講清楚、誠實驗收）在這裡一樣適用。

## 授權

MIT。可以自由使用、改寫與分享。
