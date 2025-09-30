# AI Agent 功能目錄

## Purpose
多功能 AI 助手，整合多種自動化工具。每個功能模組獨立運作，可根據需求選擇使用。

## 可用功能

### 1. YouTube 下載助手
**文檔**: [yt_download/yt_download.md](yt_download/yt_download.md)

**主要功能**:
- 快速下載 YouTube 影片（預設 1080p）
- 支援多種畫質選擇（360p ~ 4K）
- 音訊提取（MP3）
- 批量下載

**快速觸發**:
- 直接貼 YouTube 網址 → 下載 1080p 影片
- `720p [URL]` → 下載 720p 影片
- `只要音訊 [URL]` → 提取 MP3 音訊

---

### 2. 字幕分析助手
**文檔**: [subtitle_analysis/subtitle_analysis.md](subtitle_analysis/subtitle_analysis.md)

**主要功能**:
- 下載 YouTube 字幕
- AI 整理影片重點
- 鉅細靡遺的內容分析
- 自動檢測字幕可用性

**快速觸發**:
- `分析 [URL]` → 下載字幕並整理重點
- `字幕 [URL]` → 僅下載字幕檔案

---

## 環境資訊
- 作業系統: macOS (Darwin 25.0.0)
- 工作目錄: `/Users/zzzaaa12/yt_download`
- Git Repository: `https://github.com/alex-ai-learning/ai-agent-folder.git`

## 使用指南
1. 選擇需要的功能模組
2. 閱讀對應的文檔了解詳細用法
3. 使用觸發語直接執行任務