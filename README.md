# C++ 讀書助教 C格瑪 🦉（期末專案）

只根據課程講義回答的讀書助教，有「問問助教」（RAG）和「練習題」（RAG + Reflection 自我檢查）兩個功能。

- 網站：https://e24144189-arch.github.io/cpp-tutor/
- 程式一（建立知識庫）：[Colab](https://colab.research.google.com/drive/1sH1Y2Oe3QFKvJA3F3en7L-j85fdRQcuz?usp=sharing)｜備份：notebooks/RAG01_build_knowledge_base.ipynb
- 程式二（問答與練習題）：[Colab](https://colab.research.google.com/drive/14BSWkYx2YCVwBPt8f6e0DHK2zBNZC8YJ?usp=sharing)｜備份：notebooks/RAG02_cpp_tutor.ipynb

## 如何執行（不需要上傳任何檔案）
1. 從網站的「在 Colab 開啟」按鈕打開程式（或在 Colab 選「檔案 → 開啟筆記本 → GitHub」貼上本 repo 網址）。
2. 「執行階段 → 變更執行階段類型」選 **T4 GPU**。
3. 「執行階段 → 全部執行」。講義與知識庫會自動從本 repo 的 `data/` 下載。
4. 程式二執行到「讀取 Groq 金鑰」時，如果 Colab 密鑰裡沒有 `Groq`，會跳出輸入框，請貼上自己的 [Groq API 金鑰](https://console.groq.com/keys)。
5. 最後一格會產生 Gradio 介面，可以直接操作。

> 只想執行程式二的話，不需要先跑程式一：`data/rag-data.zip` 就是程式一建好的知識庫。

## 檔案結構
```
index.html            專案網站
notebooks/            程式一、程式二
data/cpp_notes_txt.zip  講義重點 TXT（程式一的輸入）
data/rag-data.zip       向量知識庫（程式一的輸出、程式二的輸入）
images/               Demo 截圖
```

## 知識庫資料
講義重點依成大電機「程式設計」課程講義 Lecture 1～10 用自己的話整理，共 48 篇 TXT，非講義原文；講義原檔不公開。
