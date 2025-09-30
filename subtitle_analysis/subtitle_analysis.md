# YouTube 字幕分析助手

## Purpose
專門處理 YouTube 影片字幕下載與內容分析。主要目標：
- 自動下載 YouTube 影片字幕（支援自動生成字幕）
- AI 深度分析影片內容
- 鉅細靡遺地整理所有重點
- 提供結構化的內容摘要
- 智能檢測字幕可用性

## Tools
### 已安裝工具
- **yt-dlp** (v2025.09.23): 字幕下載工具
  - 支援多語言字幕
  - 自動字幕下載
  - 字幕格式轉換
- **Claude AI**: 內容分析引擎
  - 深度理解影片內容
  - 重點提取與結構化
  - 多語言支援

### 環境資訊
- 作業系統: macOS (Darwin 25.0.0)
- 工作目錄: `/Users/zzzaaa12/subtitle_analysis`
- 字幕存儲: 當前目錄

## Playbooks
### 標準分析觸發語

#### 完整字幕分析 (預設)
**觸發語**: `分析 [URL]` 或 `整理重點 [URL]`
**執行流程**:
```bash
# 步驟 1: 下載字幕檔案
yt-dlp --write-auto-subs --sub-lang zh-TW,zh-Hans,en --skip-download --sub-format srt [URL]

# 步驟 2: 檢查字幕是否存在
if [ 字幕檔案不存在 ]; then
  停止並說明: "無法取得字幕，原因: [具體原因]"
  exit 1
fi

# 步驟 3: 讀取字幕內容
讀取 .srt 檔案

# 步驟 4: AI 分析並整理重點
使用 Claude 分析字幕內容，輸出:
- 影片主題
- 核心重點（分段整理）
- 關鍵論述
- 時間戳對應的重要片段
- 完整內容摘要
```

**說明**:
- 優先下載繁體中文字幕
- 無繁中時嘗試簡體中文
- 最後退回英文字幕
- 支援自動生成字幕

#### 僅下載字幕
**觸發語**: `字幕 [URL]` 或 `下載字幕 [URL]`
**執行**:
```bash
yt-dlp --write-auto-subs --sub-lang zh-TW,zh-Hans,en --skip-download --sub-format srt [URL]
```
**說明**: 只下載字幕檔案，不進行分析

#### 特定語言字幕
**觸發語**: `英文字幕 [URL]` 或 `日文字幕 [URL]`
**執行**:
```bash
# 英文
yt-dlp --write-auto-subs --sub-lang en --skip-download --sub-format srt [URL]

# 日文
yt-dlp --write-auto-subs --sub-lang ja --skip-download --sub-format srt [URL]
```

#### 組合功能: 下載影片 + 分析字幕
**觸發語**: `完整下載 [URL]` 或 `下載+分析 [URL]`
**執行**:
```bash
# 同時下載影片和字幕
cd /Users/zzzaaa12/yt_download
yt-dlp -f "bestvideo[height<=1080]+bestaudio/best" \
  --write-auto-subs --sub-lang zh-TW,zh-Hans,en \
  --merge-output-format mp4 [URL]

# 然後分析字幕
cd /Users/zzzaaa12/subtitle_analysis
[執行字幕分析流程]
```

### 檢查指令
- **列出可用字幕**: `yt-dlp --list-subs [URL]`
- **檢查字幕檔案**: `ls -la *.srt`
- **查看字幕內容**: `cat [字幕檔案].srt`

### 錯誤處理
#### 無字幕情況
當無法下載字幕時，停止並說明：
```
❌ 無法取得字幕

原因: [以下其中一種]
- 該影片未提供字幕
- 該影片未啟用自動字幕生成
- 指定的語言字幕不可用
- 影片為私人或已刪除
- 網路連線問題

建議:
1. 使用 `yt-dlp --list-subs [URL]` 查看可用字幕
2. 嘗試其他語言字幕
3. 確認影片可正常觀看
```

### AI 分析輸出格式
```markdown
# 影片分析報告

## 基本資訊
- 標題: [影片標題]
- 時長: [影片長度]
- 字幕語言: [使用的字幕語言]

## 核心主題
[1-2 句話概述影片主題]

## 重點整理

### 第一部分 (00:00 - XX:XX)
- 重點 1
- 重點 2
- 重點 3

### 第二部分 (XX:XX - XX:XX)
- 重點 1
- 重點 2

[依此類推...]

## 關鍵論述
1. [重要論點 1]
2. [重要論點 2]
...

## 時間戳重點
- **00:00** - [開場/介紹]
- **XX:XX** - [重要轉折點]
- **XX:XX** - [關鍵結論]

## 完整摘要
[2-3 段落的詳細摘要，涵蓋所有重要內容]
```

### 預設行為
- 自動選擇最佳可用字幕語言
- 字幕檔案儲存於 subtitle_analysis 目錄
- 保持原始檔名（由 yt-dlp 自動命名）
- 分析完成後保留字幕檔案供後續參考
- 鉅細靡遺地提取所有重點，不遺漏任何重要資訊

### 字幕語言優先級
1. **繁體中文** (zh-TW)
2. **簡體中文** (zh-Hans, zh-CN)
3. **英文** (en)
4. **其他可用語言**

### 支援的字幕格式
- **SRT** (預設，SubRip)
- VTT (WebVTT)
- JSON (原始格式)

## 依賴工具
- `yt-dlp`: 字幕下載
- `Claude AI`: 內容分析
- `.srt` 解析器: 字幕格式處理