# AI 智慧型眼鏡

> 2024 年開發中的 AI 眼鏡：插 SIM 卡獨立上網、影像辨識、手勢控制。
> 目標是取代手機。

[![Public](https://img.shields.io/badge/狀態-開發中-yellow)](#)
[![License](https://img.shields.io/badge/授權-未定-lightgrey)](#)

## 摘要

本紀錄說明 2024 年開發中的 AI 智慧型眼鏡：插 SIM 卡獨立上網、影像辨識、手勢控制，目標是取代手機。2024-03-16 拍攝 49 秒展示影片；影像辨識每秒 2–3 張，還在優化中；螢幕遮擋、分光稜鏡採購與遠端控制等問題尚未解決。

## 關鍵字

AI 智慧型眼鏡；SIM 卡獨立上網；影像辨識；手勢控制；穿戴裝置

## 背景

本計畫的目標是做出一副想取代手機的 AI 智慧型眼鏡，具備獨立上網與打電話、影像辨識、手勢控制三項能力。本計畫與第一代人形人工智能是同一條線：視覺辨識、邊緣運算、穿戴裝置。詳細的建造紀錄在 [notes/ai-smart-glasses.md](notes/ai-smart-glasses.md)。

## 展示影片



https://github.com/user-attachments/assets/17323130-840a-4e91-bd17-4621005d58fb


49 秒展示影片（2024-03-16），檔案在 [videos/ai-smart-glasses-2024-03.mp4](videos/ai-smart-glasses-2024-03.mp4)。

## 這個計畫在做什麼

一副想取代手機的 AI 智慧型眼鏡：

- **獨立上網、打電話**：插 SIM 卡，不用連 WiFi 就能上網和打電話
- **看得懂東西**：影像辨識每秒 2–3 張，還在優化中
- **用手勢控制**：希望用 VR 開發經驗裡的手勢追蹤來控制眼鏡

詳細的建造紀錄在 [notes/ai-smart-glasses.md](notes/ai-smart-glasses.md)。

## 還沒解決的問題

- 螢幕還在很擋路的階段，適合的分光稜鏡不知道去哪裡買
- 開發中的問題一大堆
- 目前的控制方式依然是遠端控制

## 相關專案

- [ai-research](https://github.com/mcyy23633/ai-research) — AI 進化史、電路與數位邏輯、第一代人形人工智能的筆記
- 第一代人形人工智能（ai-research 的 [notes/humanoid-gen1.md](https://github.com/mcyy23633/ai-research/blob/main/notes/humanoid-gen1.md)）和這副眼鏡是同一條線：視覺辨識、邊緣運算、穿戴裝置

原始貼文：[Facebook 2024-03-16](https://facebook.com/100000305632002/posts/pfbid0aXpsLFU7hmaJT7ZQw42oWmwo9LU5YoWAanG8pAmGQmnfR1BBkeLWTBVnGMDWkGQVl/)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["目標：取代手機"] --> B["獨立上網、打電話"]
    A --> C["影像辨識"]
    A --> D["手勢控制"]
    B --> B1["插 SIM 卡"]
    B --> B2["不用連 WiFi 就能上網和打電話"]
    C --> C1["每秒辨識 2–3 張"]
    C --> C2["辨識速度還在優化中"]
    D --> D1["借用 VR 開發經驗"]
    D --> D2["用手勢追蹤控制眼鏡"]
    B --> E["2024-03-16 拍攝 49 秒展示影片"]
    C --> E
    D --> E
    E --> F["未解決的問題"]
    F --> F1["螢幕很擋路"]
    F --> F2["適合的分光稜鏡不知去哪裡買"]
    F --> F3["目前仍用遠端控制"]
    F --> G["與第一代人形 AI 同一條線"]
    G --> G1["視覺辨識"]
    G --> G2["邊緣運算"]
    G --> G3["穿戴裝置"]
```

```mermaid
mindmap
  root((AI 智慧型眼鏡))
    目標
      取代手機
    獨立上網
      插 SIM 卡
      不用連 WiFi
      可以打電話
    影像辨識
      每秒 2 到 3 張
      還在優化中
    手勢控制
      VR 開發經驗
      手勢追蹤
    展示
      49 秒展示影片
      2024-03-16
    未解決的問題
      螢幕很擋路
      分光稜鏡不知去哪裡買
      目前用遠端控制
    與人形 AI 的關係
      視覺辨識
      邊緣運算
      穿戴裝置
```

```mermaid
timeline
    title AI 智慧型眼鏡開發時間表
    section 2024 年 3 月
    2024-03 : 開始開發 AI 智慧型眼鏡
    2024-03-16 : 拍攝 49 秒展示影片
    2024-03-16 : 在 Facebook 發布原始貼文
    section 2026 年
    2026 : 人形 AI 延續同一方向
```

## 結果

49 秒展示影片已於 2024-03-16 拍攝，檔案在 [videos/ai-smart-glasses-2024-03.mp4](videos/ai-smart-glasses-2024-03.mp4)。影像辨識每秒 2–3 張，還在優化中。尚未解決的問題有三項：螢幕還在很擋路的階段、適合的分光稜鏡不知道去哪裡買、目前的控制方式依然是遠端控制。

## 小結

本計畫以取代手機為目標，提出插 SIM 卡獨立上網、影像辨識、手勢控制三項能力，並以 49 秒展示影片記錄 2024-03-16 的開發進度；螢幕、分光稜鏡與控制方式仍待解決，與第一代人形人工智能屬同一條發展路線。

## 參考資料

- 原始貼文：[Facebook 2024-03-16](https://facebook.com/100000305632002/posts/pfbid0aXpsLFU7hmaJT7ZQw42oWmwo9LU5YoWAanG8pAmGQmnfR1BBkeLWTBVnGMDWkGQVl/)
- 展示影片檔案：[videos/ai-smart-glasses-2024-03.mp4](videos/ai-smart-glasses-2024-03.mp4)
- 詳細建造紀錄：[notes/ai-smart-glasses.md](notes/ai-smart-glasses.md)
- 相關專案：[ai-research](https://github.com/mcyy23633/ai-research)；第一代人形人工智能（[notes/humanoid-gen1.md](https://github.com/mcyy23633/ai-research/blob/main/notes/humanoid-gen1.md)）

## 原文出處

原始貼文：[Facebook 2024-03-16](https://facebook.com/100000305632002/posts/pfbid0aXpsLFU7hmaJT7ZQw42oWmwo9LU5YoWAanG8pAmGQmnfR1BBkeLWTBVnGMDWkGQVl/)
