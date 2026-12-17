# 互動式簡報產生器｜進階版 v1.0

靈感來自阿昌哥 · 創作：航海王

本作品採用 **創用 CC 姓名標示 4.0 國際授權**（CC BY 4.0）。

## 主要功能

- **拖曳排序投影片**（拖曳卡片即可重新排列）
- **匯入 Markdown**（以 `# 標題` 作為投影片分隔）
- **投影片複製 / 刪除**
- **自動儲存**（關閉瀏覽器後再開會自動還原）
- **儲存 / 載入設定**（JSON 檔）
- **10 種過場動畫** + 可調整速度
- **自訂 CSS 上傳**
- **豐富媒體支援**：
  - 圖片（png / jpg / gif / webp / svg）
  - 影片（mp4 / webm / mov）
  - 音訊（mp3 / wav / ogg / m4a）
  - YouTube 連結（自動轉成嵌入播放）
- **單項自訂動畫**：`[zoom]文字`、`[bounce]https://...mp4` 等

## Markdown 匯入格式範例

```markdown
# 第一頁標題
內容一行
另一行內容
https://example.com/image.png

# 第二頁標題
1 編號項目會變成卡片
[zoom]這段會縮放進入
https://www.youtube.com/watch?v=xxxxx
```

## 部署

下載的單一 HTML 可直接上傳到任何靜態託管平台（Vercel、Netlify、GitHub Pages 等）。
