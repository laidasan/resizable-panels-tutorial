# 從零打造 Resizable Panels

## 前言

越來越多產品在頁面中嵌入 AI Agent 面板，常見的做法是「兩欄式 Panel」——左側是主要內容，右側是 Agent 對話視窗，中間可以拖曳調整寬度。

這篇文章從零開始，一步步拆解 resizable panel 的實作邏輯。不依賴任何前端框架，純用 HTML + JavaScript 完成，讓你理解的是 DOM 層的核心機制，而非特定框架的封裝方式。

為了聚焦在「怎麼讓 panel 可以拖曳調整大小」這件事，本篇採用以下前提簡化範圍：

- **一組兩欄 Panel**：頁面上只有左右兩個 panel，不處理三欄以上的情境
- **百分比單位**：panel 寬度以 `%` 表示，不涉及 `px`、`rem` 等單位的換算
- **沒有獨立的 Separator 元件**：拖曳的觸發區域是兩個 panel 的交界處，不額外渲染一個可見的分隔線元件

這些簡化讓我們能專注在 resize 的核心邏輯上。後續的章節會逐步加入「px 單位支援」等進階主題，將簡化的部分補回來。

---

## 第 1 章：兩欄式版面 CSS 方案

在動手寫拖曳邏輯之前，先把靜態的兩欄版面搭好。

### HTML 結構

```html
<div class="container">
  <div class="panel panel-left">Left</div>
  <div class="panel panel-right">Right</div>
</div>
```

一個外層容器包兩個 panel，結構就這樣。

### 用 Flexbox 控制寬度

```css
.container {
  display: flex;
  width: 100%;
  height: 100vh;
}

.panel {
  flex-grow: 0;
  flex-shrink: 0;
  overflow: auto;
}

.panel-left {
  flex-basis: 50%;
}

.panel-right {
  flex-basis: 50%;
}
```

這裡的關鍵是 `flex-basis` + `flex-grow: 0` + `flex-shrink: 0` 這個組合。

### 為什麼不直接用 `width`？

`width` 和 `flex-basis` 在 flex 容器裡都能設定元素的初始寬度，但行為有一個重要差異：

- **`width`** 是元素自身的屬性，不參與 flex 的空間分配計算。當兩個 panel 的 `width` 加總超過容器寬度時，flex 會透過 `flex-shrink` 自動壓縮它們，導致實際寬度和你設定的值不一致。
- **`flex-basis`** 是 flex 空間分配的起點。搭配 `flex-grow: 0` 和 `flex-shrink: 0`，等於告訴瀏覽器：「這個元素就是這麼寬，不要自動伸縮。」

換句話說，`flex-basis` + `flex-grow: 0` + `flex-shrink: 0` 讓你對寬度有**完全的控制權**。後面拖曳時我們會用 JavaScript 動態改變 `flex-basis` 的值，如果瀏覽器還會偷偷伸縮，resize 的結果就會和計算值對不上。

把 `flex-basis` 改成 `30%` 和 `70%`，兩個 panel 應該精確呈現 3:7 的比例，不多不少。這就是後續拖曳邏輯能正確運作的基礎——**CSS 忠實反映我們設定的百分比**。

---

## 第 2 章：怎麼做「resizable」

有了靜態的兩欄版面，接下來要讓它「可以拖曳調整寬度」。

### 2-1. 骨架流程總覽

Resize 的互動本質是一次完整的拖曳操作，可以拆成三個階段：

```mermaid
flowchart LR
    A["開始拖曳<br/>pointerdown"] --> B["拖曳過程<br/>pointermove"]
    B --> C["結束拖曳<br/>pointerup"]
```

每個階段各自負責不同的事：

| 階段 | 要做的事 |
|------|---------|
| **開始拖曳** | 判斷是否點在可拖曳區域、記住起始狀態、設定拖曳期間的樣式 |
| **拖曳過程** | 根據滑鼠位移計算新的 panel 寬度、套用約束、更新畫面 |
| **結束拖曳** | 清除拖曳狀態、還原樣式 |

整個 resize 的複雜度集中在**拖曳過程**——怎麼把滑鼠移動的 px 轉換成 panel 的 % 寬度、怎麼確保不超出 min/max 約束。開始和結束相對單純，主要是狀態的設定與清除。

### 2-2. 透過 Pointer Event 實作

三個階段分別對應三個 Pointer Event：

| 階段 | 事件 |
|------|------|
| 開始拖曳 | `pointerdown` |
| 拖曳過程 | `pointermove` |
| 結束拖曳 | `pointerup` |

Pointer Event 是瀏覽器提供的統一輸入抽象——一份 code 同時處理滑鼠、觸控、觸控筆，不需要分別寫 `mouse*` 和 `touch*` 兩套邏輯。關於 Pointer Event 的完整介紹，可以參考 [MDN 文件](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)。

這三個事件都綁在 `document` 上，而不是綁在 panel 邊界上。原因會在 2-3 詳細說明，這裡先記住這個做法。

#### 2-2-1. 開始拖曳（pointerdown）

使用者按下滑鼠的瞬間，我們要做三件事：

1. **判斷是否點在可拖曳區域**——滑鼠座標是否落在兩個 panel 的交界處附近
2. **記住起始狀態**——拖曳起始座標和當前的 layout
3. **設定拖曳期間的樣式**——防止拖曳過程中出現非預期的視覺行為

```mermaid
flowchart TD
    A["pointerdown 觸發"] --> B{"點擊位置在<br/>panel 交界處？"}
    B -- 否 --> C["不處理"]
    B -- 是 --> D["記住起始座標<br/>startX = event.clientX"]
    D --> E["記住當前 layout<br/>startLayout = { left: 50, right: 50 }"]
    E --> F["設定全域 cursor<br/>document.body.style.cursor = 'col-resize'"]
    F --> G["禁止文字選取<br/>document.body.style.userSelect = 'none'"]
    G --> H["標記拖曳狀態<br/>isDragging = true"]
```

**關於樣式設定：**

- **`cursor: col-resize`**：拖曳過程中，滑鼠可能移到 panel 內容區域，如果只在交界處設定 cursor，一移開就會變回箭頭。設在 `document.body` 上，整個拖曳期間游標都會維持 resize 的樣式。
- **`user-select: none`**：按住滑鼠拖動時，瀏覽器預設會選取經過的文字。拖曳 resize 時這不是我們要的行為，所以暫時禁止。

#### 2-2-2. 拖曳過程（pointermove）

拖曳過程是整個 resize 的核心。每當滑鼠移動，我們要做的事可以用一句話概括：**把滑鼠移動的 px，換算成 panel 寬度的 %，套用約束後更新畫面。**

```mermaid
sequenceDiagram
    participant User as 使用者
    participant Doc as document
    participant Calc as 換算邏輯
    participant DOM as 畫面更新

    User->>Doc: pointermove（滑鼠移動）
    Doc->>Calc: 傳入 event.clientX
    Note over Calc: 1. deltaPx = clientX - startX
    Note over Calc: 2. deltaPct = deltaPx / 可用寬度 × 100
    Note over Calc: 3. newLeft = startLayout.left + deltaPct
    Note over Calc: 4. clamp（雙向約束）
    Calc->>DOM: 更新 flex-basis
```

以下逐步拆解。

**第一步：算出 px 位移**

```
deltaPx = event.clientX - startX
```

這裡的 `startX` 是 pointerdown 時記住的起始座標。每一幀的 delta 都是「當前座標 - 起始座標」，而**不是**「當前座標 - 上一幀座標」。

為什麼？如果用「相對上一幀」的累加方式，每一幀的微小浮點誤差會逐幀疊加。拖曳久了，panel 寬度會慢慢漂移。用「相對起始點」，每一幀都是獨立計算，不會有累積誤差。

**第二步：px → % 換算**

```
deltaPct = (deltaPx / availableWidth) * 100
```

滑鼠移動的單位是 px，但我們的 layout 模型是 %。這一步把 px 世界的位移翻譯成 % 世界的變化量。

這裡的分母 `availableWidth` 是**可用寬度**，不是容器的 `offsetWidth`。可用寬度 = 所有 panel 的寬度加總，不包含 panel 之間的 gap 或 border。

為什麼要區分？假設容器 1000px，兩個 panel 之間有 4px 的 gap，panel 實際可用空間是 996px：

| 分母 | deltaPx = 100 時 | deltaPct |
|------|-----------------|----------|
| 容器寬度 1000px | 100 / 1000 × 100 | 10% |
| 可用寬度 996px | 100 / 996 × 100 | 10.04% |

用容器寬度算出的 10% 對應 panel 的 99.6px，但滑鼠實際移了 100px——差了 0.4px。單次不明顯，但這是系統性偏差，每一幀都會偏，而且 gap 越大偏越多。用可用寬度當分母才能精確對應。

**第三步：算出新的 panel 寬度**

```
newLeft = startLayout.left + deltaPct
```

注意這裡用的是 `startLayout.left`（拖曳開始時的 layout），不是上一幀的 layout。原因同第一步——避免累積誤差。

**第四步：套用約束（clamp）**

這一步容易漏掉的是**雙向約束**。兩個 panel 共享 100% 的空間，clamp 左側時也要確保右側不會被壓到違反約束：

```
newLeft  = clamp(newLeft, minLeft, maxLeft)
newRight = 100 - newLeft
newRight = clamp(newRight, minRight, maxRight)
newLeft  = 100 - newRight    // ← 這一步容易漏
```

最後一行的反推是關鍵。舉個例子：

```
minLeft = 20%, maxLeft = 80%
minRight = 30%, maxRight = 70%

使用者把 left 拖到 75%：
  newLeft  = clamp(75, 20, 80) = 75     ✓ 左側通過
  newRight = 100 - 75 = 25              ✗ 違反 minRight = 30
  newRight = clamp(25, 30, 70) = 30     ✓ 右側修正
  newLeft  = 100 - 30 = 70              ← 最終 left 是 70，不是 75
```

如果只 clamp 左側而不反向檢查右側，右 panel 會被壓到低於 minSize。

**第五步：更新畫面**

約束檢查通過後，把新的百分比寫入 DOM：

```js
panelLeft.style.flexBasis = newLeft + "%";
panelRight.style.flexBasis = newRight + "%";
```

#### 2-2-3. 結束拖曳（pointerup）

使用者放開滑鼠，拖曳結束。這個階段做的事是 pointerdown 的逆操作——把拖曳期間設定的狀態和樣式清掉：

```mermaid
flowchart TD
    A["pointerup 觸發"] --> B{"正在拖曳中？"}
    B -- 否 --> C["不處理"]
    B -- 是 --> D["標記拖曳結束<br/>isDragging = false"]
    D --> E["還原游標<br/>document.body.style.cursor = ''"]
    E --> F["還原文字選取<br/>document.body.style.userSelect = ''"]
```

1. **清除拖曳狀態**——`isDragging = false`，讓 pointermove handler 知道不再需要處理位移
2. **還原 `cursor`**——移除全域的 `col-resize`，讓游標恢復正常行為
3. **還原 `user-select`**——恢復正常的文字選取功能

不需要在這裡更新 layout——最後一次 pointermove 已經把 panel 調到正確位置了。

### 2-3. 為什麼事件綁在 document 上

前面提到三個 Pointer Event 都綁在 `document` 上，而不是綁在 panel 邊界。這是拖曳類互動的通用做法，原因是：

**綁在 panel 邊界上會怎樣？**

兩個 panel 的交界處是一條很窄的區域（可能只有幾 px）。使用者按下滑鼠開始拖曳後，滑鼠快速移動很容易超出這個區域：

```
使用者按下交界處 → 開始拖曳
滑鼠快速向右移動 → 游標離開交界處，進入右 panel 的內容區域
→ 如果 pointermove 綁在交界處 → 事件不再觸發 → 拖曳「斷掉」
```

`pointerup` 也是同樣的問題——使用者在交界處以外的地方放開滑鼠，綁在交界處的 handler 收不到「結束」訊號，拖曳狀態會卡住。

**綁在 document 上就沒這個問題。** 不管游標移到頁面上的任何位置，`document` 都能收到事件，拖曳不會中斷。

**兩種策略對比：**

```
// 策略 A：down 綁在交界處，move / up 綁在 document
panelBoundary.addEventListener("pointerdown", onStart)
document.addEventListener("pointermove", onMove)
document.addEventListener("pointerup", onEnd)

// 策略 B：全部綁在 document，用座標判斷點擊位置
document.addEventListener("pointerdown", onStart)
document.addEventListener("pointermove", onMove)
document.addEventListener("pointerup", onEnd)
```

策略 A 的 `pointerdown` 綁在交界處元素上，天然就知道「使用者點的是可拖曳區域」，不需要額外判斷。策略 B 全部綁在 `document`，`pointerdown` 時需要自己用座標比對來判斷點擊位置是否在交界處。

兩種策略都能正常運作。本篇的 Demo 採用策略 B，把事件分派的控制權集中在一個地方。

**補充：capture phase**

綁在 `document` 上時，`addEventListener` 的第三個參數可以傳 `true`，讓 handler 在 capture phase（捕獲階段）執行，而非預設的 bubble phase（冒泡階段）：

```js
document.addEventListener("pointerdown", onStart, true)  // capture phase
document.addEventListener("pointerup", onEnd, true)      // capture phase
```

什麼時候會需要？當頁面上有其他元件在自己的 handler 裡呼叫了 `event.stopPropagation()`，事件冒泡會被中斷，綁在 `document` 上的 handler 就收不到事件。用 capture phase 可以讓你的 handler 在事件往下傳遞的階段就先攔到，不受其他元件的 `stopPropagation` 影響。

在本篇「一組兩欄 panel」的情境下不太會遇到這個問題。但如果你的 panel 裡嵌入了第三方元件，或者頁面上有多組拖曳互動共存，capture phase 能避免事件被意外吃掉導致拖曳中斷。

### 2-4. 完整 Demo

把前面講的內容組合起來，完成一個可運作的 resizable panels。完整程式碼在 [demo-chapter2.html](./demo-chapter2.html)，直接用瀏覽器開啟即可操作。

以下是 JavaScript 部分的重點摘要：

```js
// ---- 設定 ----

const MIN_LEFT = 20;   // 左 panel 最小 20%
const MAX_LEFT = 80;   // 左 panel 最大 80%
const MIN_RIGHT = 20;  // 右 panel 最小 20%
const MAX_RIGHT = 80;  // 右 panel 最大 80%

const HIT_REGION_SIZE = 8;  // 交界處命中判定範圍（px）

// ---- 狀態 ----

let isDragging = false;
let startX = 0;        // 拖曳起始座標
let startLeft = 50;    // 拖曳開始時左 panel 的 %

// ---- 事件處理 ----

function onPointerDown(event) {
  if (event.button !== 0) return;  // 只處理左鍵

  // 判斷點擊位置是否在交界處附近
  const boundaryX = panelLeft.getBoundingClientRect().right;
  if (Math.abs(event.clientX - boundaryX) > HIT_REGION_SIZE) return;

  isDragging = true;
  startX = event.clientX;
  startLeft = parseFloat(panelLeft.style.flexBasis) || 50;

  document.body.style.cursor = "col-resize";
  document.body.style.userSelect = "none";
}

function onPointerMove(event) {
  if (!isDragging) return;

  const availableWidth = panelLeft.offsetWidth + panelRight.offsetWidth;
  const deltaPx = event.clientX - startX;
  const deltaPct = (deltaPx / availableWidth) * 100;

  // 雙向 clamp
  let newLeft = clamp(startLeft + deltaPct, MIN_LEFT, MAX_LEFT);
  let newRight = 100 - newLeft;
  newRight = clamp(newRight, MIN_RIGHT, MAX_RIGHT);
  newLeft = 100 - newRight;

  panelLeft.style.flexBasis = newLeft + "%";
  panelRight.style.flexBasis = newRight + "%";
}

function onPointerUp(event) {
  if (!isDragging) return;

  isDragging = false;
  document.body.style.cursor = "";
  document.body.style.userSelect = "";
}

// ---- 綁定事件到 document ----

document.addEventListener("pointerdown", onPointerDown);
document.addEventListener("pointermove", onPointerMove);
document.addEventListener("pointerup", onPointerUp);
```

你可以試著操作看看：把滑鼠移到兩個 panel 中間的灰色縫隙，按住左鍵拖曳。左右 panel 的寬度會跟著改變，且不會超出 20%–80% 的範圍。

---

## 第 3 章：需要注意的 Key Points

第 2 章完成了基本的 resize 功能。實際使用時，還有幾個容易忽略的問題值得補充處理。

### 3-1. Layout 總和 = 100% 的不變式

兩個 panel 的寬度百分比加總必須等於 100。這在第 2 章的 clamp 邏輯裡已經透過 `newRight = 100 - newLeft` 來維持，但有一個潛在風險：**浮點數運算不精確**。

JavaScript 的浮點運算可能產生像 `49.99999999999999` 或 `50.00000000000001` 這樣的結果。多次計算後，兩個 panel 的加總可能不再精確等於 100。

實務上的處理方式：

- **設定容忍範圍**：驗證總和時允許微小誤差（例如 ±0.1%），不因浮點尾數就判定為非法 layout
- **以其中一側為準**：只計算 `newLeft`，`newRight` 永遠用 `100 - newLeft` 推導，不獨立計算。這樣即使 `newLeft` 有浮點尾數，兩側加總在數學上保證等於 100

第 2 章的 Demo 已經採用了第二種做法。

### 3-2. Hover 狀態需要用 JS 處理

使用者的滑鼠靠近交界處時，應該把游標變成 `col-resize`，讓使用者知道「這裡可以拖」。直覺上可能想用 CSS `:hover` 來做，但在本篇的架構下行不通。

原因是：我們沒有一個獨立的 separator 元素可以掛 `:hover`。交界處是兩個 panel 之間的 gap——它是 flex 容器的空白空間，不是一個 DOM 元素，CSS 選取不到它。

做法是在 `pointermove` handler 裡，當**不在拖曳狀態時**，判斷滑鼠是否靠近交界處，動態切換游標樣式：

```js
function onPointerMove(event) {
  if (isDragging) {
    // ... 拖曳邏輯（同第 2 章）
    return;
  }

  // 非拖曳狀態：hover 偵測
  const boundaryX = getBoundaryX();
  const isNearBoundary = Math.abs(event.clientX - boundaryX) <= HIT_REGION_SIZE;
  document.body.style.cursor = isNearBoundary ? "col-resize" : "";
}
```

這讓 `pointermove` 在非拖曳時也有作用——負責 hover 的視覺回饋。

### 3-3. `touch-action` CSS 設定

在觸控裝置上，使用者手指橫滑想拖曳 resize 時，瀏覽器可能把這個手勢當成頁面捲動或「上一頁」導航，導致：

1. 拖曳中途收到 `pointercancel`，拖曳中斷
2. 頁面跟著滑動，而不是 panel 在 resize

解法是在 panel 上設定 `touch-action`，告訴瀏覽器哪個方向的觸控手勢由 JS 接管：

```css
.panel {
  touch-action: pan-y;  /* 水平排列：只允許瀏覽器處理垂直捲動，水平方向交給 JS */
}
```

| 排列方向 | `touch-action` | 效果 |
|---------|---------------|------|
| 水平（左右 panel） | `pan-y` | 垂直捲動交給瀏覽器，水平拖曳交給 JS |
| 垂直（上下 panel） | `pan-x` | 水平捲動交給瀏覽器，垂直拖曳交給 JS |

本篇只做水平排列，所以設 `pan-y` 即可。

### 3-4. iframe 攔截事件

如果 panel 的內容裡嵌入了 `<iframe>`，拖曳時滑鼠移到 iframe 上方，外層的 `document` 會收不到 `pointermove`——事件被 iframe 自己的 document 攔截了。

常見的解法是：拖曳開始時，在 iframe 上方蓋一層透明的覆蓋層，擋住 iframe 接收事件；拖曳結束時移除覆蓋層。

```js
function onPointerDown(event) {
  // ... 原有邏輯

  // 在所有 iframe 上蓋覆蓋層
  document.querySelectorAll("iframe").forEach(iframe => {
    const overlay = document.createElement("div");
    overlay.className = "iframe-overlay";
    overlay.style.cssText = "position:absolute;inset:0;z-index:9999;";
    iframe.parentElement.style.position = "relative";
    iframe.parentElement.appendChild(overlay);
  });
}

function onPointerUp(event) {
  // ... 原有邏輯

  // 移除覆蓋層
  document.querySelectorAll(".iframe-overlay").forEach(el => el.remove());
}
```

如果你的 panel 不會嵌入 iframe，可以跳過這個處理。

---

## 第 4 章：新增「px」單位的支援

前面三章的約束都用 `%` 定義——`MIN_LEFT = 20` 代表 20%。但實務上，設計稿更常用 px 來定義最小寬度：「左側 panel 最窄不能小於 240px」。這一章來處理 px 單位的支援。

### 4-1. 為什麼內部模型仍然用 %

即使使用者用 px 定義約束，layout 的內部模型還是用 `%`。原因是：

- **兩個 panel 的寬度加總必須等於 100%**——這個不變式在 % 的世界裡很容易維持
- **拖曳 delta 的換算（px → %）已經建好了**——新增 px 約束只需要多一層「把 px 約束也轉成 %」

所以整體路徑是：

```mermaid
flowchart LR
    A["使用者定義<br/>minSize = '240px'"] --> B["轉換成 %<br/>240 / 可用寬度 × 100"]
    B --> C["內部模型<br/>minSize = 24.1%"]
    C --> D["拖曳時的 clamp<br/>跟之前一樣用 % 計算"]
```

換算公式跟第 2 章的 delta 換算完全相同：`px / 可用寬度 × 100`。

### 4-2. 改造 resizable-panel 骨架流程

需要改動的地方不多。核心變化是：**約束值從寫死的常數，變成要在特定時機動態計算的值。**

首先，使用者設定改為字串格式，支援 px 和 % 混用：

```js
const constraints = {
  left:  { min: "240px", max: "80%" },
  right: { min: "200px", max: "80%" }
};
```

需要一個解析函式把字串拆成數值和單位，再根據單位決定怎麼轉成 %：

```js
function parseSizeValue(str) {
  const match = str.match(/^([\d.]+)(px|%)$/);
  return { value: parseFloat(match[1]), unit: match[2] };
}

function toPercent(parsed, availableWidth) {
  if (parsed.unit === "%") return parsed.value;
  if (parsed.unit === "px") return (parsed.value / availableWidth) * 100;
}
```

`%` 的值直接用，`px` 的值除以可用寬度再乘 100。跟第 2 章的 delta 換算是同一個公式。

#### 4-2-1. 新增：容器掛載與 resize 時的約束換算

這是加入 px 支援後**真正新增的邏輯**——在拖曳的三個階段之外，多了一個生命週期。

`min: "240px"` 在容器可用寬度 1000px 時等於 24%，但容器縮到 600px 時就變成 40%。px 對應的 % 會隨容器尺寸而變，所以需要用 `ResizeObserver` 監聽變化，即時重算：

```mermaid
sequenceDiagram
    participant Config as 使用者設定
    participant RO as ResizeObserver
    participant Conv as 單位換算
    participant Layout as 當前 Layout

    Note over Config: min = '240px'<br/>max = '80%'

    RO->>Conv: 容器掛載 / 尺寸變化時觸發
    Note over Conv: parseSizeValue('240px')<br/>→ { value: 240, unit: 'px' }
    Note over Conv: toPercent → 240 / 996 × 100<br/>= 24.1%
    Conv->>Conv: 存入 derived（純 % 值）

    Conv->>Layout: 用新約束驗證當前 layout
    Note over Layout: 如果違反約束<br/>→ 自動修正並更新畫面
```

```js
const resizeObserver = new ResizeObserver(() => {
  const availableWidth = getAvailableWidth();

  // 重新解析並換算所有約束
  derived.minLeft  = toPercent(parseSizeValue(constraints.left.min), availableWidth);
  derived.maxLeft  = toPercent(parseSizeValue(constraints.left.max), availableWidth);
  derived.minRight = toPercent(parseSizeValue(constraints.right.min), availableWidth);
  derived.maxRight = toPercent(parseSizeValue(constraints.right.max), availableWidth);

  // 用新約束驗證當前 layout，如果違反就自動修正
  const currentLeft = parseFloat(panelLeft.style.flexBasis) || 50;
  const result = applyConstraints(currentLeft);
  panelLeft.style.flexBasis = result.left + "%";
  panelRight.style.flexBasis = result.right + "%";
});

resizeObserver.observe(container);
```

`ResizeObserver` 在 `observe()` 後會立即觸發一次 callback，所以容器掛載時的初始換算也包含在內，不需要額外處理。

注意 callback 裡不只是重算約束——還要**用新約束驗證當前 layout**。因為容器變小後，原本合法的 layout 可能突然違反約束（例如左 panel 原本 20% = 200px 是合法的，容器縮小後 20% = 120px，低於 240px 的 min）。

#### 4-2-2. 拖曳三階段的變化

約束已經在 4-2-1 換算好並存進 `derived`，拖曳的三個階段幾乎不用改：

- **pointerdown**：不變。起始狀態的記錄跟約束單位無關。
- **pointermove**：核心邏輯不變，唯一的差別是 clamp 用的 min/max 從寫死的常數改為讀取 `derived` 裡的動態值。
- **pointerup**：不變。狀態清除跟約束單位無關。

換句話說，加入 px 支援後，拖曳流程本身的改動量很小——**複雜度集中在 4-2-1 的約束換算和 ResizeObserver，而不是拖曳邏輯裡。**

### 4-3. 完整 Demo

完整程式碼在 [demo-chapter4.html](./demo-chapter4.html)，在第 2 章 Demo 的基礎上加入了 px 單位支援和 ResizeObserver。
