# English Coach — 個人英文互動學習站

專門存放互動式英文新聞精讀、單字字根拆解、口說發音練習與隨堂測驗網頁，透過 **GitHub Pages** 提供 HTTPS 網址，方便在手機與電腦隨時複習。

## 線上網址

- 首頁總覽：https://niin0204-debug.github.io/english-coach/

## 專案結構

```text
english-coach/
├── index.html                                  # 課程總覽首頁（手機可加入主畫面）
└── lessons/
    └── 2026-12-08-bbc-taiwan-election.html     # BBC 新聞互動發音與精讀教練
```

## 新增課程方式

1. 將新的互動式學習 HTML 檔案放進 `lessons/` 資料夾。
2. 在 `index.html` 的 `LESSONS` 陣列中新增一筆課程資料。
3. 執行 `git add . && git commit -m "Add new lesson" && git push`，GitHub Pages 即會自動更新。
