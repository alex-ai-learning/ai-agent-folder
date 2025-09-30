# AI Agent - 多功能助手

多功能 AI 助手，整合 YouTube 影片下載與字幕分析等自動化工具。

## 功能特色

### 🎥 YouTube 下載助手
- **快速下載**: 支援 360p～4K 多種畫質
- **音訊提取**: 轉換為 MP3 格式
- **批量處理**: 一次下載多個影片
- **智能選擇**: 自動選擇最佳格式

**快速使用**:
```
直接貼網址           → 下載 1080p 影片
720p [URL]          → 下載 720p 影片
只要音訊 [URL]       → 提取 MP3
```

📖 詳細文檔: [yt_download/yt_download.md](yt_download/yt_download.md)

---

### 📝 字幕分析助手
- **字幕下載**: 自動獲取 YouTube 字幕
- **AI 分析**: 智能整理影片重點
- **深度解析**: 提供鉅細靡遺的內容分析
- **語言支援**: 自動檢測可用字幕

**快速使用**:
```
字幕 [URL]          → 僅下載字幕檔案
```

📖 詳細文檔: [subtitle_analysis/subtitle_analysis.md](subtitle_analysis/subtitle_analysis.md)

---

### 📊 字幕摘要助手
- **AI 摘要**: 使用 Gemini 智能分析
- **重點提取**: 自動整理核心要點
- **深度解析**: 提供細部說明與時間軸
- **雙模式**: 快速摘要 / 深度分析

**快速使用**:
```
摘要 [URL]          → 快速摘要（5-10個重點）
分析 [URL]          → 深度分析報告
```

📖 詳細文檔: [subtitle_summary/subtitle_summary.md](subtitle_summary/subtitle_summary.md)

---

## 專案結構

```
ai-agent-folder/
├── yt_download/              # YouTube 下載模組
│   └── yt_download.md       # 下載功能文檔
├── subtitle_analysis/        # 字幕分析模組
│   └── subtitle_analysis.md # 分析功能文檔
├── subtitle_summary/         # 字幕摘要模組
│   ├── subtitle_summary.md  # 摘要功能文檔
│   └── prompts/             # Gemini 提示詞
│       ├── summary_prompt.txt
│       └── detailed_prompt.txt
├── CLAUDE.md                # 專案指令文檔
└── README.md                # 本文件
```

## 使用指南

1. **選擇功能**: 根據需求選擇下載或分析功能
2. **查閱文檔**: 閱讀對應模組的詳細文檔
3. **執行任務**: 使用觸發語直接執行

## 環境需求

- Python 3.x
- yt-dlp (YouTube 下載)
- Gemini CLI (字幕摘要)

## 貢獻

歡迎提交 Issue 或 Pull Request 來改進專案。

## 授權

MIT License