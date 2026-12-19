# Experiment Record for Plate

基于浏览器的孔板实验记录工具，无需安装，打开链接即可使用。

**在线访问 → [Experiment record management for Plate](https://croisento.github.io/Experiment-record-for-Plate/)**

---

## 支持的板型

| 格式 | 规格 |
|------|------|
| 6 孔板 | 2 × 3 |
| 12 孔板 | 3 × 4 |
| 24 孔板 | 4 × 6 |
| 48 孔板 | 6 × 8 |
| 96 孔板 | 8 × 12 |
| 384 孔板 | 16 × 24 |
| Lane 11 | 1 × 11 点胶槽 |
| Lane 15 | 1 × 15 点胶槽 |

---

## 功能

**涂色**
- 单击或拖拽批量涂色
- 右键单击擦除某个孔
- 点击 **erase** 色块切换为橡皮擦模式

**自定义颜色分组**
- 点击 **+ new group** 随意添加颜色分组，数量不限
- 单击色块上的彩色圆点，打开系统调色盘，自由选取任意颜色
- 双击色块名称可重命名
- 悬停色块后点 × 可删除该分组
- 颜色修改后，已涂孔格和图例同步更新

**孔格标注**
- 双击任意孔格可添加文字标签，如 `100nM`、`ctrl`、`blank`
- 工具栏 **label − / +** 或数字输入设置最大字号（8–72px）；文字自动换行、缩小以适应孔内范围，页面和 PNG 导出使用相同排版
- 支持最多 120 个字符；悬停孔内文字查看完整名称
- 双击孔格可设置孔内文字加粗和字体颜色；勾选“自动色”可恢复根据孔填色自动选择文字颜色

**一键外圈 PBS**
- 点击上方工具栏 **外圈命名 PBS**，将当前孔板最外圈全部孔的名称设为 `PBS`，无需预先选择
- 96 孔板为 A 行、H 行、第 1 列和第 12 列，共 36 个孔；其他孔板自动按边界处理
- 会覆盖外圈原名称，保留内圈名称、全部孔填色和文字样式；Lane 不显示此按钮

**批量选区**
- 在 select 模式下逐孔点击，可累计选择不相邻的孔；再次点击已选孔可取消选择
- 从未选孔开始拖拽可追加矩形选区，从已选孔开始拖拽可取消矩形选区；deselect 可清空选择
- 切换到 **select** 模式，拖拽鼠标框选矩形区域
- 点击工具栏 **批量命名** 进入选择模式；拖拽框选，或点击行号 / 列号选择整行 / 整列
- 选中后点击 **批量命名**，输入名称并保存，统一修改所有选中孔；留空保存可清除名称，原有填色保留
- 对选中区域一键修改孔填色；也可统一设置字体颜色、加粗，或恢复自动字体颜色
- “孔填色”与“字体颜色”分别控制孔的背景和孔内文字
- 支持一键全选当前板

**自由文本框**
- 切换到 **text** 模式，点击 **+ add text** 在孔板任意位置放置文本框
- 拖动 ⠿ 手柄移动位置
- 双击进入编辑，支持多行文字，ESC 或点击外部退出
- 每个文本框可单独设置字号（11 / 14 / 18 / 24）及文字颜色
- 点 × 删除

**多板管理**
- 点击 **+** 新建板，每块板可单独设置名称和板型
- 双击标签页重命名，点 × 删除
- 各板数据相互独立

**导出**
- 点击 **export PNG** 导出当前板的高分辨率图片（2× Retina）
- 纯白背景，空白孔为白色，打印清晰无杂色
- 导出内容包含孔内标签、自由文本框和颜色图例

**深色模式**
- 自动跟随系统外观切换

---

## 操作说明

```
单击 / 拖拽          → 涂色
右键单击             → 擦除该孔
双击孔格             → 添加或编辑标签
select 模式拖拽      → 框选多个孔
单击色块圆点         → 打开调色盘改颜色
双击色块名称         → 重命名颜色分组
悬停色块 → ×         → 删除颜色分组
label − / +          → 调整孔内标签字号
text 模式 → + add text → 放置自由文本框
双击标签页           → 重命名该板
```

---

## 本地使用

下载 `index.html`，用浏览器直接打开即可，无需服务器，断网也能用。

---

## 手机安装

用手机浏览器打开网址 → 点击「分享」→「添加到主屏幕」，即可从桌面图标打开。

---

## 文件结构

```
Experiment-record-for-Plate/
├── index.html      # 主程序（单文件，无任何外部依赖）
├── manifest.json   # PWA 配置，用于手机添加到主屏幕
└── README.md
```

---

## 更新记录

### v6 — 不相邻孔的批量选择

- select 模式支持逐孔点选和取消选择，组合不相邻孔后统一命名、填色或修改文字样式
- 拖拽可追加或取消矩形选区，已有选区会保留

### v5 — 孔内文字样式与外圈 PBS 快捷命名（2026-12-08）

- 新增顶部“外圈命名 PBS”按钮，一键命名当前孔板全部边缘孔，保留内圈名称、填色和文字样式

- 双击孔格可单独设置文字加粗和字体颜色，支持恢复自动字体颜色
- select 模式支持批量命名、修改孔填色，以及统一设置字体颜色和加粗
- 字体颜色与孔填色独立设置；修改名称或填色会保留自定义文字样式
- 加粗文字继续自动适应孔内范围，PNG 导出同步保留加粗和字体颜色

### v4 — 批量孔命名与文字自适应（2026-12-08）

- 新增工具栏“批量命名”入口，支持框选、整行、整列和全选后统一命名
- 支持批量清空名称，并保留原有填色
- 孔内文字自动换行、缩小，保持在单孔范围内；页面和 PNG 导出使用相同排版逻辑
- 标签最多支持 120 个字符，最大字号可设为 8–72px，悬停可查看完整名称
- 修复拖拽选区后选中数量及操作栏更新

v3 — 自由调色 & 字号控制

颜色分组完全自定义：随意添加、删除，数量不限
每个颜色分组支持原生调色盘，自由选取任意颜色，不再局限于预设色
新增孔内标签字号控制（8–28px），工具栏 − / + 实时调整
颜色以药丸形标签（chip）展示，名称完整显示，不再截断

v2 — 多板管理、批量选区、自由文本框

支持多板标签页管理，每板独立命名和配置
批量矩形选区，支持一键填色和批量标注
新增自由文本框，可在孔板任意位置拖放（类似 PPT）
导出图片优化：纯白底色，便于打印

v1 — 初始版本

孔板涂色与预设颜色
孔格文字标注
支持 96 / 48 / 24 / 12 / 6 孔板及 Lane 11 / 15
单文件，无依赖

### v1 — 初始版本
- 孔板涂色与预设颜色
- 孔格文字标注
- 支持 96 / 48 / 24 / 12 / 6 孔板及 Lane 11 / 15
- 单文件，无依赖

---
# Experiment Record for Plate

A lightweight, browser-based well plate annotation tool for lab use. No installation required — open the link and start labeling.

**Live app →  [Experiment record management for Plate](https://croisento.github.io/Experiment-record-for-Plate/)**

---

## Supported Plate Types

| Format | Layout |
|--------|--------|
| 6-well | 2 × 3 |
| 12-well | 3 × 4 |
| 24-well | 4 × 6 |
| 48-well | 6 × 8 |
| 96-well | 8 × 12 |
| 384-well | 16 × 24 |
| Lane 11 | 1 × 11 dispensing strip |
| Lane 15 | 1 × 15 dispensing strip |

---

## Features

**Painting**
- Click or drag across wells to apply color
- Right-click a well to erase
- Switch to **erase** mode with the dedicated chip button

**Custom color groups**
- Add as many color groups as you need with **+ new group**
- Click the colored dot on any chip to open the system color picker — choose any color freely
- Double-click a chip label to rename it
- Hover over a chip and click × to delete the group
- All painted wells update instantly when a color is changed

**Well labels**
- Double-click any well to add a text label (e.g. `100nM`, `ctrl`, `blank`)
- Set the maximum label font size with **label − / +** or the numeric input (8–72 px). Labels wrap and shrink to fit inside each well, using the same layout on screen and in PNG exports
- Labels support up to 120 characters; hover over the well label to read the full name
- Double-click a well to set bold text and a custom font color; enable automatic color to follow the well fill

**One-click outer-ring PBS labels**
- Click **外圈命名 PBS** in the upper toolbar to name every perimeter well `PBS` on the active plate, without selecting wells first
- On a 96-well plate this covers rows A/H and columns 1/12 (36 wells); other plate formats use their own perimeter
- Replaces existing perimeter names while preserving interior names, fill colors, and text styles; not shown for lanes

**Batch selection**
- In select mode, click individual wells to build a nonadjacent selection; click a selected well again to deselect it
- Drag from an unselected well to add a rectangle, or from a selected well to remove a rectangle; deselect clears the selection
- Switch to **select** mode and drag to select a rectangular region
- Click **批量命名** (batch naming) in the toolbar to enter selection mode; drag a rectangle or click a row/column header to select it
- Click **批量命名** after selecting wells, enter a name and save to rename all selected wells. Save an empty name to clear labels while preserving colors
- Apply a fill color, font color, or bold formatting to all selected wells; restore automatic font colors with 自动色
- Well fill and font color are separate controls
- **Select all** button for full-plate operations

**Free-floating text boxes**
- Switch to **text** mode and click **+ add text** to place a text box anywhere on the plate
- Drag via the ⠿ handle to reposition
- Double-click to edit content; supports multi-line text
- Choose font size (11 / 14 / 18 / 24 px) and text color per text box
- Click × to delete

**Multi-plate management**
- Add multiple plates with the **+** tab button, each with its own name and format
- Double-click a tab to rename; click × to delete
- All plate data is kept independently

**Export**
- Click **export PNG** to download a high-resolution image (2× Retina)
- White background with white empty wells — clean and print-ready
- Includes well labels, floating text boxes, and a color legend

**Dark mode**
- Automatically follows your system appearance

---

## Usage

```
click / drag        → paint wells
right-click         → erase a well
double-click well   → add / edit label
select mode drag    → rectangle-select multiple wells
click chip dot      → change group color (color picker)
double-click chip   → rename color group
hover chip → ×      → delete color group
label − / +         → adjust well label font size
text mode → + add text → place a floating text box
double-click tab    → rename plate
```

---

## Local Use

Download `index.html` and open it directly in any browser — no server or internet connection needed.

---

## Mobile

Open the app URL in your phone browser → tap **Share** → **Add to Home Screen** to install it as a standalone app icon.

---

## File Structure

```
Experiment-record-for-Plate/
├── index.html      # main app (single file, no dependencies)
├── manifest.json   # PWA manifest for mobile install
└── README.md
```

---

## Changelog

### v6 — Nonadjacent Well Selection

- Click wells individually to select or deselect them, then batch-edit names, fills, and text styles
- Drag to add or remove rectangular areas while preserving the rest of the selection

### v5 — Well Label Styles & Outer-Ring PBS Shortcut (2026-12-08)

- Added an upper-toolbar shortcut to name all perimeter wells PBS while preserving interior names, fills, and text styles

- Added per-well bold and font color controls, with an option to restore automatic font colors
- Select mode supports batch naming, well fill changes, font color changes, and bold formatting
- Font color is independent of fill color; renaming and fill changes preserve custom text styles
- Bold labels still fit inside each well, and PNG exports preserve bold formatting and font colors

### v4 — Batch Well Naming & Automatic Label Fitting (2026-12-08)

- Added a visible batch naming entry with rectangular, row, column, and full-plate selection
- Added batch label clearing while preserving fill colors
- Labels wrap and shrink to stay inside individual wells, using shared layout logic on screen and in PNG exports
- Labels support up to 120 characters and a configurable maximum font size of 8–72 px; hover to read the full name
- Fixed selection counts and toolbar updates after dragging a selection

### v3 — Color Picker & Font Size
- Color groups are now fully custom: add, delete, and reorder freely
- Each color group has a native color picker — choose any color with no restrictions
- New label font size control (8–28 px) with − / + buttons
- Color chips replace the old fixed palette, showing full names without truncation

### v2 — Multi-plate, Selection & Text Boxes
- Multi-plate management with named tabs
- Batch rectangular selection with fill and label operations
- Free-floating draggable text boxes (PPT-style)
- Export PNG improved: white background, print-ready output

### v1 — Initial Release
- Well plate painting with preset colors
- Well text labels
- 96 / 48 / 24 / 12 / 6-well plates and Lane 11 / 15 support
- Single-file app, no dependencies
