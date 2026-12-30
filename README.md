# Visual Value

**繁體中文** · [English](README.en.md) · [Bahasa Indonesia](README.id.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

一套給品牌顧問、設計師和行銷團隊使用的開源 Codex Skills。從客戶提供的素材整理品牌規範，規劃系列內容，並可透過 Canva MCP 製作與檢查設計。

[下載 ZIP](https://github.com/Josh404DR/visual-value/archive/refs/heads/main.zip) · [參與開發](CONTRIBUTING.md) · [提問與建議](https://github.com/Josh404DR/visual-value/issues)

## 從參考圖延伸設計

- **Reference Match** — 貼近參考風格，預設 1 張，比較時 2 張
- **Creative Exploration** — 探索 8 種風格，每款獨立出圖
- **Campaign Series** — 延伸選定風格，預設 6 張，常見為 6–12 張

> $visual-value 第一張是商品，第二張參考它的逆光。做 8 款 IG 貼文，用繁中回覆，圖上用印尼文。

> 結合第 3 款的光線和第 7 款的字體，做 4 張限動。

**可以問客戶**

這次想讓誰看到？希望他們看完做什麼？請提供商品照、參考圖和喜歡的細節，並註明平台、尺寸、張數、文案語言、必用素材與禁用元素。

## 第一次使用

下載 ZIP 並解壓縮，或執行以下指令。

```sh
git clone https://github.com/Josh404DR/visual-value.git
cd visual-value
```

附上商品照，說「幫我想」就會優先出圖。缺少關鍵資料才會提問。需要可編輯檔時再連接 Canva。

在 Codex 開啟包含 AGENTS.md 的專案根目錄。直接貼上以下需求，不需客戶資料或 Canva 帳號。

> $visual-value 用 examples/print-club.md 的虛構品牌，規劃三張圖卡。列出每張的標題、構圖、拍攝清單及缺少的資料，先不要製圖。

若沒有看到 Skill，請確認解壓後有保留隱藏的 .agents 目錄，重新開啟專案，或請 Codex 直接讀取下方的 SKILL.md。

## 接一個新品牌

> $visual-value 建立客戶 oak-room，產業是室內設計。客群是小宅屋主，想傳達動線流暢。請建立品牌檔案，標出還需要我提供哪些資料。

把可用照片放在 `clients/oak-room/assets/`，參考作品放在 `clients/oak-room/references/`。接著可以這樣要求：

> $visual-value 分析 oak-room 的參考作品，把觀察和已確認的規範分開。提出兩個視覺方向，說明各自的取捨。

> $poster-brief 依 oak-room 已確認的規範規劃六則貼文，將批次表存到 clients/oak-room/campaigns/spring/production.csv。

| Skill | 用途 |
|---|---|
| [visual-production](.agents/skills/visual-production/SKILL.md) | 商品照直接出圖，預設兩張不同構圖的 4:5 宣傳圖（需圖片工具） |
| [visual-value](.agents/skills/visual-value/SKILL.md) | 品牌分析、客戶導入、視覺策略與修改紀錄 |
| [poster-brief](.agents/skills/poster-brief/SKILL.md) | 文案、構圖、內容系列與批次表 |
| [canva-delivery](.agents/skills/canva-delivery/SKILL.md) | Canva 設計製作、預覽、驗收與匯出 |

[產業指南](industries/) 涵蓋餐飲、空間設計、美妝與軟體，其他領域可先使用通用指南。[模板](templates/) 可依專案增添欄位。

## 選用 Canva

在 Codex 的 MCP 設定連接 Canva（https://mcp.canva.com/mcp），完成登入並確認能讀取目標設計。功能取決於可用工具及帳號權限。

> $canva-delivery 依 oak-room 的 spring 批次表，先確認指定模板與照片可用。只做第一張的副本，給我預覽，等我確認再繼續。

## 資料與授權

clients/ 和 outputs/ 預設由 Git 忽略。這不提供加密、備份或使用者權限隔離。依客戶授權選擇可交給 AI 或外部工具處理的素材，提交前檢查 git diff --cached。公開討論只用虛構或已授權的範例。

本專案採 [MIT 授權](LICENSE)。
