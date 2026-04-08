# CLAUDE.md — For All Tomorrows

> 每次執行時請先讀這份文件，了解專案狀態和當前任務再開始工作。

---

## 專案簡介

**For All Tomorrows / 一堆土 · The Mound**
一個文學性、意識流風格的英文 visual novel，改編自同名短篇散文。

- **主角**：第一人稱「我」（narrator）
- **昭夜（Zhaoye）**：只有主角看得見的表妹，本該出生卻夭折的存在
- **風格**：literary / stream-of-consciousness，非傳統 VN 美學
- **技術棧**：純 HTML + CSS + Vanilla JS（單一檔案，無框架，無 build step）

---

## 檔案結構

```
for-all-tomorrows/
├── index.html        ← 遊戲主體，所有邏輯與樣式都在這裡
├── CLAUDE.md         ← 本文件，每次執行都要讀
└── README.md         ← （待建立）給 GitHub 的說明文件
```

---

## 目前完成的內容

### Chapter I — 一堆土 The Mound
- [x] 打字機逐字顯示對話
- [x] 三種敘事者樣式：`narrator` / `zhaoye` / `thought`
- [x] 玩家選擇（去拿鏟子 or 算了），兩個選項都推進故事
- [x] 進度點顯示（4 章）

### Chapter II — The Funeral · Rain on Glass
- [x] Canvas 雨滴小遊戲
- [x] 水滴會移動、合併、變大
- [x] 玩家點選一滴跟隨，根據結果（贏/輸）昭夜說不同的話

### Chapter III — She Appears
- [x] 昭夜第一次真正登場
- [x] 玩家選擇面對她的方式，影響她的回應

### Chapter IV — Tell Me a Story
- [x] 五個故事可任意順序選讀：
  - About a name
  - About a bagel
  - About a cat
  - About a dog-shaped feeling in the heart
  - About rain
- [x] 讀完全部五個才解鎖結局
- [x] 讀過的故事標記為灰色（done）

### Ending
- [x] 基礎結局畫面

---

## 待辦事項（按優先度）

### 高優先
- [ ] `README.md` — 建立 GitHub 用的專案說明
- [ ] 昭夜的選擇分支要有更多差異，目前兩條路線在 node 8 之後合流，可以考慮延伸獨立結局
- [ ] 五個故事目前沒有玩家互動，考慮在每個故事末尾加一個回應選項

### 中優先
- [ ] 音效層：雨聲背景（Chapter II）、鍵盤打字聲（typewriter 效果）
- [ ] 存檔功能：用 `localStorage` 記錄讀過哪些故事、做了哪些選擇
- [ ] Mobile 響應式優化：目前在手機上字體和 canvas 比例需要調整

### 低優先 / 未來擴展
- [ ] Chapter V（目前規劃中，內容未定）
- [ ] 昭夜立繪或剪影（SVG 風格，配合整體美學）
- [ ] 章節選擇畫面（可以重讀特定章節）
- [ ] 多語言版本（中文 UI）

---

## 設計原則（改動時請遵守）

1. **字體**：`EB Garamond`（正文）+ `DM Mono`（系統提示、內心獨白、UI label）
2. **顏色系統**：
   - `--ink: #1c1812`（主文字）
   - `--paper: #f2ede3`（背景）
   - `--muted: #9a8f7f`（淡出文字、UI）
   - `--zhaoye: #5a4a8a`（昭夜的台詞，偏紫）
   - `--zhaoye-border: #9a8fca`（昭夜台詞的左邊框）
3. **對話節點格式**：`{speaker, text, next, choices?}`，speaker 只有三種值：`narrator` / `zhaoye` / `thought`
4. **不使用任何外部框架**，保持單一 HTML 檔案，方便部署到 GitHub Pages
5. **不加過度的動畫**，這是文學作品，克制比花俏重要

---

## 部署方式

GitHub Pages（免費靜態託管）：

```bash
# 初次設定
git init
git add .
git commit -m "init: For All Tomorrows playable demo"
git remote add origin https://github.com/<username>/for-all-tomorrows.git
git push -u origin main

# GitHub repo 設定 → Pages → Source: main branch / root
# 網址會是 https://<username>.github.io/for-all-tomorrows/
```

---

## 散文原文參考

原始台本存放於 `For_All_Tomorrows.docx`（作者本人提供）。
改動對話內容時，請保持原文的語感：

- 敘事者：冷靜、帶點距離感、偶爾自嘲
- 昭夜：輕描淡寫的存在感，說的話往往比看起來更重
- 內心獨白（thought）：用 `//` 開頭，DM Mono 字體，像程式碼注解一樣的自我審視

---

*Last updated: project init*
