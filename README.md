# AI Agent - YouTube 影片處理助手

> 一行指令，自動完成影片下載、字幕分析、AI 摘要

---

## 🚀 快速開始

### 下載影片
```bash
https://www.youtube.com/watch?v=xxx    # 下載 1080p 影片
720p [URL]                             # 下載 720p 影片
只要音訊 [URL]                          # 提取 MP3
```

### 字幕處理
```bash
字幕 [URL]                             # 下載字幕檔案
摘要 [URL]                             # AI 快速摘要（5-10個重點）
分析 [URL]                             # AI 深度分析（含時間軸）
```

---

## 💡 功能概覽

| 功能 | 觸發語 | 產出 | 說明 |
|------|--------|------|------|
| 🎥 **影片下載** | `[URL]` 或 `720p [URL]` | .mp4 | 支援 360p～4K 多種畫質 |
| 🎵 **音訊提取** | `只要音訊 [URL]` | .mp3 | 轉換為 MP3 格式 |
| 📝 **字幕下載** | `字幕 [URL]` | .srt | 自動選擇最佳語言 |
| ⚡ **快速摘要** | `摘要 [URL]` | .txt | 5-10 個核心重點 |
| 📊 **深度分析** | `分析 [URL]` | .txt | 完整內容架構 + 時間軸 |

---

## 📖 詳細功能說明

### 🎥 YouTube 下載助手

**功能特色**：
- **多畫質支援**: 360p、480p、720p、1080p、2K、4K
- **自動合併**: 智能合併影片與音訊串流
- **批量下載**: 支援一次下載多個影片
- **格式轉換**: 自動轉換為 MP4 格式

**使用範例**：
```bash
# 預設下載 1080p
https://www.youtube.com/watch?v=abc123

# 指定畫質
720p https://www.youtube.com/watch?v=abc123
4K https://www.youtube.com/watch?v=abc123

# 提取音訊
只要音訊 https://www.youtube.com/watch?v=abc123
```

**輸出**：
- 影片檔案：`影片標題.mp4`
- 音訊檔案：`影片標題.mp3`

📖 [詳細文檔](yt_download/yt_download.md)

---

### 📝 字幕分析助手

**功能特色**：
- **多語言支援**: 繁體中文 → 簡體中文 → 英文（自動優先級）
- **自動字幕**: 支援 YouTube 自動生成字幕
- **格式支援**: SRT、VTT、JSON

**使用範例**：
```bash
# 下載字幕
字幕 https://www.youtube.com/watch?v=abc123
```

**輸出**：
- 字幕檔案：`影片標題.zh-TW.srt`

📖 [詳細文檔](subtitle_analysis/subtitle_analysis.md)

---

### 📊 字幕摘要助手

**功能特色**：
- **雙模式分析**: 快速摘要 / 深度分析
- **AI 驅動**: 使用 Gemini AI 智能分析
- **結構化輸出**: 清晰的 Markdown 格式
- **時間軸標註**: 自動標記重點時間戳

#### 快速摘要模式

**使用範例**：
```bash
摘要 https://www.youtube.com/watch?v=abc123
```

**輸出內容**：
- ✅ 核心主題（1 句話）
- ✅ 關鍵重點（5-10 個要點）
- ✅ 結論總結

**適用場景**：
- 快速了解影片內容
- 決定是否值得完整觀看
- 製作簡單筆記

#### 深度分析模式

**使用範例**：
```bash
分析 https://www.youtube.com/watch?v=abc123
```

**輸出內容**：
- ✅ 核心主題（2-3 句詳述）
- ✅ 重點整理（8-15 個，含詳細說明）
- ✅ 內容架構（時間軸分段）
- ✅ 關鍵見解（3-5 個深度論點）
- ✅ 完整摘要（3-5 段總結）

**適用場景**：
- 深度學習研究
- 製作完整筆記
- 內容二次創作

**輸出**：
- 快速摘要：`影片標題_summary.txt`
- 深度分析：`影片標題_analysis.txt`

📖 [詳細文檔](subtitle_summary/subtitle_summary.md)

---

## 🔧 環境需求

### 必要工具
- **Python 3.x** - 執行環境
- **yt-dlp** - YouTube 下載工具
  ```bash
  pip install yt-dlp
  ```
- **Gemini CLI** - AI 分析引擎
  ```bash
  npm install -g @anthropic-ai/gemini-cli
  ```

### 系統需求
- 作業系統：Windows / macOS / Linux
- 網路連線：需要存取 YouTube
- 硬碟空間：依影片大小而定

---

## 📂 專案結構

```
ai-agent-folder/
├── yt_download/              # YouTube 下載模組
│   └── yt_download.md       # 下載功能文檔
├── subtitle_analysis/        # 字幕分析模組
│   └── subtitle_analysis.md # 分析功能文檔
├── subtitle_summary/         # 字幕摘要模組
│   ├── subtitle_summary.md  # 摘要功能文檔
│   └── prompts/             # AI 提示詞
│       ├── summary_prompt.txt      # 快速摘要提示詞
│       └── detailed_prompt.txt     # 深度分析提示詞
├── CLAUDE.md                # AI 助手功能索引
├── README.md                # 本文件
└── .gitignore               # Git 忽略規則
```

---

## 💡 使用技巧

### 1. 組合使用
```bash
# 先下載影片，再分析字幕
https://www.youtube.com/watch?v=abc123
分析 https://www.youtube.com/watch?v=abc123
```

### 2. 批量處理
```bash
# 將多個 URL 依序處理
摘要 [URL1]
摘要 [URL2]
摘要 [URL3]
```

### 3. 自訂提示詞
編輯 `subtitle_summary/prompts/` 目錄下的提示詞檔案，調整分析風格。

---

## 📊 效能表現

| 項目 | 傳統方式 | 使用本工具 | 效率提升 |
|------|----------|------------|----------|
| 下載影片 | 5-10 分鐘 | 2-5 分鐘 | 2x |
| 整理重點 | 2-3 小時 | 2-3 分鐘 | **60x** |
| 深度分析 | 3-4 小時 | 3-4 分鐘 | **60x** |

---

## 🎯 實際案例

### 案例 1：學習 YouTube 教學影片
```bash
# 1. 下載影片供離線觀看
https://www.youtube.com/watch?v=xxx

# 2. 快速摘要了解重點
摘要 https://www.youtube.com/watch?v=xxx

# 3. 深度分析製作筆記
分析 https://www.youtube.com/watch?v=xxx
```

**產出**：
- ✅ 離線影片檔案
- ✅ 快速摘要（決定是否深入學習）
- ✅ 完整筆記（學習參考）

### 案例 2：Podcast 音訊提取
```bash
# 1. 提取音訊
只要音訊 https://www.youtube.com/watch?v=xxx

# 2. 獲取字幕文本
字幕 https://www.youtube.com/watch?v=xxx

# 3. AI 整理重點
摘要 https://www.youtube.com/watch?v=xxx
```

**產出**：
- ✅ MP3 音訊檔（通勤時收聽）
- ✅ 文字稿（快速查找內容）
- ✅ 重點摘要（快速回顧）

---

## 🤝 貢獻

歡迎提交 Issue 或 Pull Request 來改進專案！

**貢獻方式**：
1. Fork 本專案
2. 建立您的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交變更 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 開啟 Pull Request

---

## 📄 授權

MIT License - 詳見 [LICENSE](LICENSE) 檔案

---

## 🔗 相關連結

- **專案倉庫**: https://github.com/alex-ai-learning/ai-agent-folder
- **問題回報**: https://github.com/alex-ai-learning/ai-agent-folder/issues
- **功能建議**: https://github.com/alex-ai-learning/ai-agent-folder/discussions

---

## 📮 聯絡方式

如有任何問題或建議，歡迎透過 GitHub Issues 與我們聯繫。

---

*最後更新：2024-09-30*