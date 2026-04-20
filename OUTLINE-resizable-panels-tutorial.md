# Resizable Panels 教學文件大綱

## 前言

在 AI 日漸盛行的當下，越來越多產品以「兩欄式 Panel」的方式嵌入 Agent 面板。此篇分享如何從零建立 resizable-panel，以及過程中需要注意的地方。

本篇以「兩欄式 Panel」為講解目標，採用以下前提簡化範圍：
- 頁面只有一組兩欄式 Panel
- 只支援百分比單位的寬度
- 沒有 Separator 元件

後續再接著「一個頁面有多組 Panel」、「單位換算」等進階主題。

---

## 第 1 章：兩欄式版面 CSS 方案

- 使用 `flex` 排版達成兩欄配置
- 強調 `flexBasis` + `flexGrow: 0` + `flexShrink: 0` 組合是精確控制寬度的關鍵（為什麼不直接用 `width`）
- 面向已熟悉 flex 排版的前端工程師，不展開介紹 flex 基礎

---

## 第 2 章：怎麼做「resizable」

### 2-1. 骨架流程總覽

- 介紹 resizable-panel 的三階段骨架：「開始拖曳 → 拖曳過程 → 結束拖曳」
- 簡述各節點要做的事（以「拖曳過程」為例：取得 event 位置 → 計算欄位寬度 → 更新 style）
- 繪製骨架流程 **flowchart**（mermaid 語法）

### 2-2. 透過 Pointer Event 實作

- 點出使用 Pointer Event 來實作，不展開介紹 Pointer Event 本身，附上 MDN 文件連結讓讀者自行了解
- 簡述各節點對應的事件（pointerdown / pointermove / pointerup）
- Key Point：事件綁在 `document` 上而非 panel 邊界上（原因留到 2-3 詳述）

#### 2-2-1. 開始拖曳（pointerdown）

- 詳細介紹這個階段要做的事
- Key Points：
  - 記住起始座標與當前 layout
  - 設定 `document.body.style.cursor = "col-resize"`（讓游標在整個拖曳期間保持 resize 樣式，即使移出 panel 邊界）
  - 設定 `document.body.style.userSelect = "none"`（防止拖曳過程中意外選取文字）
- 呈現方式：**步驟列表** + **flowchart**

#### 2-2-2. 拖曳過程（pointermove）

- 詳細介紹這個階段要做的事
- Key Points：
  - px → % 換算公式（拖曳 delta 的換算，非單位轉換功能）
  - Delta 是「相對起始點」而非「相對上一幀」——避免浮點數累積誤差
  - 分母是「可用寬度」而非「容器寬度」（可用寬度 = 所有 panel 寬度加總，不含 gap / border 等非 panel 空間）
  - clamp 要同時考慮左右 panel 的 min/max，最後要反推確保雙向約束都滿足
- 呈現方式：**SequenceDiagram**（mermaid 語法）

#### 2-2-3. 結束拖曳（pointerup）

- 詳細介紹這個階段要做的事
- Key Points：
  - 清除拖曳狀態
  - 還原 `document.body.style.cursor`（移除全域 cursor 覆蓋）
  - 還原 `document.body.style.userSelect`（恢復正常文字選取）
- 呈現方式：**步驟列表** + **flowchart**

### 2-3. 為什麼事件綁在 document 上

- 詳細說明綁在 panel 邊界上的問題：游標移出元素範圍時收不到事件，拖曳中斷
- 對比兩種策略：元素綁定 vs document 綁定
- 說明 pointerdown / pointerup 使用 capture phase 的原因

### 2-4. 完整 Demo

- 純 HTML + JS 實作
- Demo 使用額外一份 HTML 檔案呈現
- JS 部分以註解說明各段在做什麼

---

## 第 3 章：需要注意的 Key Points

定位：第 2 章完成後，讀者實際操作會發現的問題與補充處理。由簡到繁疊加知識，不在第 2 章一次塞入所有細節。

補充內容（暫定）：
- Layout 總和 = 100% 的不變式（為什麼要驗證、浮點誤差的容忍範圍）
- Hover 狀態需要用 JS 處理（不能純靠 CSS :hover）
- `touch-action` CSS 設定（防止觸控裝置上瀏覽器搶走手勢，導致 pointercancel）
- iframe 攔截事件的問題與解法
- 其他實作時容易踩到的坑

---

## 第 4 章：新增「px」單位的支援

說明為什麼最終都使用百分比作為內部單位，以及如何支援使用者以 px 定義約束。

### 4-1. 單位轉換骨架流程

- 介紹轉換路徑：px → %（`px / 可用寬度 * 100`）
- 繪製 **flowchart** 說明

### 4-2. 改造 resizable-panel 骨架流程

#### 4-2-1. 改造「開始拖曳」

- 繪製加入單位轉換後的 **SequenceDiagram**
- 說明需要注意的 Key Points

#### 4-2-2. 改造「拖曳過程」

- 繪製加入單位轉換後的 **SequenceDiagram**
- 說明需要注意的 Key Points（容器 resize 時 px 對應的 % 會變，需要 ResizeObserver 重算）

#### 4-2-3. 改造「結束拖曳」

- 繪製加入單位轉換後的 **SequenceDiagram**
- 說明需要注意的 Key Points

### 4-3. 完整 Demo

- 純 HTML + JS 實作（含 px 單位支援）
- Demo 使用額外一份 HTML 檔案呈現
- JS 部分以註解說明各段在做什麼
