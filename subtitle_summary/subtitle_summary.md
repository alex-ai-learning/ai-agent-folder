# YouTube 字幕摘要助手

## Purpose
使用 Gemini AI 自動分析 YouTube 影片字幕，提取重點並生成結構化摘要報告。主要目標：
- 自動下載 YouTube 影片字幕
- 使用 Gemini CLI 進行 AI 內容分析
- 提取影片核心重點與細部說明
- 生成結構化文字報告（.txt 格式）
- 支援快速摘要與深度分析兩種模式

## Tools
### 已安裝工具
- **yt-dlp**: 字幕下載工具
  - 支援多語言字幕
  - 自動字幕下載
  - 字幕格式轉換
- **Gemini CLI**: AI 內容分析引擎
  - 智能理解影片內容
  - 重點提取與結構化
  - 繁體中文支援

### 環境資訊
- 作業系統: Windows
- 工作目錄: `C:\projects\ai-agent-folder`
- 字幕存儲: 當前目錄
- 分析結果: 當前目錄（.txt 格式）

## Playbooks
### 標準分析觸發語

#### 快速摘要模式（預設）
**觸發語**: `摘要 [URL]`
**執行流程**:
```bash
# 步驟 1: 下載字幕檔案
python -m yt_dlp --write-auto-subs --sub-lang zh-TW,zh-Hans,en --skip-download --sub-format srt [URL]

# 步驟 2: 找到最新的字幕檔案
找到當前目錄中最新的 .srt 檔案

# 步驟 3: 組合提示詞與字幕內容
cat subtitle_summary/prompts/summary_prompt.txt > temp_prompt.txt
cat [字幕檔案].srt >> temp_prompt.txt

# 步驟 4: 呼叫 Gemini CLI 進行分析
gemini temp_prompt.txt > [影片標題]_summary.txt

# 步驟 5: 清理暫存檔
rm temp_prompt.txt

# 步驟 6: 告知用戶結果
輸出: "✅ 摘要完成: [影片標題]_summary.txt"
```

**說明**:
- 優先下載繁體中文字幕
- 無繁中時嘗試簡體中文
- 最後退回英文字幕
- 輸出包含：核心主題、5-10個關鍵重點、結論

#### 深度分析模式
**觸發語**: `分析 [URL]`
**執行流程**:
```bash
# 步驟 1: 下載字幕檔案
python -m yt_dlp --write-auto-subs --sub-lang zh-TW,zh-Hans,en --skip-download --sub-format srt [URL]

# 步驟 2: 找到最新的字幕檔案
找到當前目錄中最新的 .srt 檔案

# 步驟 3: 組合提示詞與字幕內容
cat subtitle_summary/prompts/detailed_prompt.txt > temp_prompt.txt
cat [字幕檔案].srt >> temp_prompt.txt

# 步驟 4: 呼叫 Gemini CLI 進行分析
gemini temp_prompt.txt > [影片標題]_analysis.txt

# 步驟 5: 清理暫存檔
rm temp_prompt.txt

# 步驟 6: 告知用戶結果
輸出: "✅ 深度分析完成: [影片標題]_analysis.txt"
```

**說明**:
- 使用深度分析提示詞
- 輸出包含：核心主題、8-15個重點（含詳細說明）、內容架構、關鍵見解、完整摘要
- 每個重點包含 3-5 句話的細部說明

#### 僅下載字幕（不分析）
**觸發語**: `字幕 [URL]`
**執行**:
```bash
python -m yt_dlp --write-auto-subs --sub-lang zh-TW,zh-Hans,en --skip-download --sub-format srt [URL]
```
**說明**: 只下載字幕檔案，不進行 AI 分析

### 檢查指令
- **列出可用字幕**: `python -m yt_dlp --list-subs [URL]`
- **檢查字幕檔案**: `ls -la *.srt` 或 Windows: `dir *.srt`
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
1. 使用 `python -m yt_dlp --list-subs [URL]` 查看可用字幕
2. 嘗試其他語言字幕
3. 確認影片可正常觀看
```

#### Gemini CLI 錯誤
如果 Gemini CLI 執行失敗：
```
❌ Gemini 分析失敗

可能原因:
- Gemini CLI 未正確安裝
- API 配置問題
- 字幕內容過長

建議:
1. 檢查 Gemini CLI 是否已安裝: gemini --version
2. 確認 API 金鑰已設定
3. 嘗試分析較短的影片
```

### 輸出格式

#### 快速摘要輸出範例
```
核心主題
--------
[1句話描述影片主題]

關鍵重點
--------
1. [重點1]（1-2句話說明）
2. [重點2]（1-2句話說明）
3. [重點3]（1-2句話說明）
...（共5-10個重點）

結論
----
[1段話總結]
```

#### 深度分析輸出範例
```
## 📌 核心主題
[2-3句話描述]

## 🎯 重點整理

### 1. [重點標題]
[3-5句話詳細說明]
[時間戳: XX:XX]

### 2. [重點標題]
[3-5句話詳細說明]
[時間戳: XX:XX]

...（共8-15個重點）

## 📊 內容架構

### 第一段 (00:00 - XX:XX)
核心論述: [簡述]
細部說明: [詳細說明]

### 第二段 (XX:XX - XX:XX)
核心論述: [簡述]
細部說明: [詳細說明]

## 💡 關鍵見解
1. [見解1]
2. [見解2]
3. [見解3]

## 📝 完整摘要
[3-5個段落的詳細總結]
```

### 檔案命名規則
| 模式 | 輸出檔名 |
|------|----------|
| 快速摘要 | `[影片標題]_summary.txt` |
| 深度分析 | `[影片標題]_analysis.txt` |

**範例**:
- 字幕檔: `山寨幣季節來了要如何平衡倉位？.zh-TW.srt`
- 摘要結果: `山寨幣季節來了要如何平衡倉位？_summary.txt`
- 分析結果: `山寨幣季節來了要如何平衡倉位？_analysis.txt`

### 預設行為
- 自動選擇最佳可用字幕語言
- 字幕檔案儲存於當前目錄
- 分析結果儲存於當前目錄（.txt 格式）
- 保留字幕檔案供後續參考
- 保留分析結果檔案

### 字幕語言優先級
1. **繁體中文** (zh-TW)
2. **簡體中文** (zh-Hans, zh-CN)
3. **英文** (en)
4. **其他可用語言**

### 支援的字幕格式
- **SRT** (預設，SubRip)
- VTT (WebVTT)
- JSON (原始格式)

## Windows 特定指令

由於在 Windows 環境下執行，以下是對應的指令：

### 找到最新字幕檔案
```powershell
# PowerShell
$subtitle = Get-ChildItem -Filter "*.srt" | Sort-Object LastWriteTime -Descending | Select-Object -First 1 | Select-Object -ExpandProperty Name
```

或使用簡化方式（在 bash 中）：
```bash
ls -t *.srt | head -n 1
```

### 組合檔案
```bash
# 使用 bash (Git Bash / WSL)
cat subtitle_summary/prompts/summary_prompt.txt [字幕檔].srt > temp_prompt.txt

# 然後執行
gemini temp_prompt.txt > output.txt
```

## 依賴工具
- `yt-dlp`: 字幕下載
- `Gemini CLI`: AI 內容分析
- `.srt` 格式: 字幕檔案格式

## 使用範例

### 範例 1: 快速摘要
```
用戶: 摘要 https://www.youtube.com/watch?v=wqTrsVnkuZM

執行:
1. 下載字幕 → 山寨幣季節來了.zh-TW.srt
2. 組合提示詞 + 字幕
3. Gemini 分析
4. 輸出 → 山寨幣季節來了_summary.txt

結果: ✅ 摘要完成: 山寨幣季節來了_summary.txt
```

### 範例 2: 深度分析
```
用戶: 分析 https://www.youtube.com/watch?v=wqTrsVnkuZM

執行:
1. 下載字幕 → 山寨幣季節來了.zh-TW.srt
2. 組合提示詞 + 字幕
3. Gemini 深度分析
4. 輸出 → 山寨幣季節來了_analysis.txt

結果: ✅ 深度分析完成: 山寨幣季節來了_analysis.txt
```