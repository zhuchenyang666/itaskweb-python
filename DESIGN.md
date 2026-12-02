---
name: iTime
description: 清爽鼠尾草绿与浅色 macOS 悬浮层级的研发工时与年度饱和度工作台
colors:
  canvas: "#f3f5ec"
  surface: "#ffffff"
  surface-subtle: "#fafbf5"
  ink: "#1c3126"
  ink-secondary: "#3d5648"
  muted: "#5c6f62"
  faint: "#6f8174"
  sage: "#3f6a52"
  sage-dark: "#2c5139"
  sage-light: "#57866a"
  sage-50: "#f1f5ea"
  sage-100: "#e5eddc"
  sage-200: "#d4e1c8"
  sage-300: "#bdd0ae"
  action: "#4f9452"
  action-dark: "#3c7d40"
  action-light: "#65ad68"
  action-50: "#eef8ef"
  action-100: "#d9f0dc"
  action-200: "#b5deb9"
  line: "#e1e7d8"
  line-strong: "#ccd7c2"
  warn: "#8a6218"
  warn-soft: "#fdf6e4"
  danger: "#b23c2c"
  danger-soft: "#fdeeea"
typography:
  headline:
    fontFamily: "\"Microsoft YaHei UI\", \"Microsoft YaHei\", \"PingFang SC\", \"Hiragino Sans GB\", \"Segoe UI\", sans-serif"
    fontSize: "28px"
    fontWeight: 700
    lineHeight: 1.35
  title:
    fontFamily: "\"Microsoft YaHei UI\", \"Microsoft YaHei\", \"PingFang SC\", \"Hiragino Sans GB\", \"Segoe UI\", sans-serif"
    fontSize: "15.5px"
    fontWeight: 700
    lineHeight: 1.35
  body:
    fontFamily: "\"Microsoft YaHei UI\", \"Microsoft YaHei\", \"PingFang SC\", \"Hiragino Sans GB\", \"Segoe UI\", sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "\"Microsoft YaHei UI\", \"Microsoft YaHei\", \"PingFang SC\", \"Hiragino Sans GB\", \"Segoe UI\", sans-serif"
    fontSize: "12.5px"
    fontWeight: 600
    lineHeight: 1.4
rounded:
  xs: "6px"
  sm: "8px"
  md: "10px"
  lg: "14px"
  card: "18px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "10px"
  md: "16px"
  lg: "20px"
  xl: "26px"
components:
  button-primary:
    backgroundColor: "{colors.action}"
    textColor: "{colors.surface}"
    rounded: "{rounded.sm}"
    height: "38px"
    padding: "0 16px"
  button-primary-hover:
    backgroundColor: "{colors.action-dark}"
  macos-floating-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "18px 20px"
---

# Design System: iTime

## Overview

**Creative North Star: "晨光鼠尾草桌面（Sunlit Sage Desk）"**

iTime 是面向日常高频填报与年度管理查阅的桌面级 Web 工作台。整体视觉以温润不刺眼的暖米白鼠尾草画布（`#f3f5ec`）模拟自然纸面与桌面底色，搭配沉稳的深鼠尾草绿导航骨架与清透柔和的浅色 macOS 悬浮卡片容器，让高密度的工时数字、趋势折线与饱和度状态在长时间阅读下依然清爽、层次分明。

**核心特征：**
- **同色相自然融合**：文字、描边、弥散阴影均从深森林墨绿（`#1c3126` / `rgb(24 46 34)`）提取色相，杜绝生硬冷黑或纯灰造成的脏感。
- **浅色 macOS 悬浮质感**：大圆角容器（`18px`）+ `1px` 极细半透明描边 + 顶部内高光 + 三层渐进弥散阴影。
- **数字对位优先**：所有统计卡片、表格、图表旁注统一启用 `font-variant-numeric: tabular-nums`，确保多位数与小数点纵向严谨对齐。

## Colors

所有基础颜色令牌定义于 `frontend/src/style.css` 的 `:root`：

| 类别 | 变量名 | 色值 | 用途 |
| --- | --- | --- | --- |
| **画布与表面** | `--canvas` | `#f3f5ec` | 页面全局暖米白底色（带极淡草木暖调） |
| | `--card-bg` | `linear-gradient(180deg, rgb(255 255 255 / .96) 0%, rgb(250 252 247 / .92) 100%)` | 浅色 macOS 悬浮卡片标准珠光白底色 |
| | `--glass-bg` | `linear-gradient(180deg, rgb(255 255 255 / .93) 0%, rgb(247 251 243 / .88) 100%)` | 弹窗、表头筛选、下拉框、日历、Tooltip 浅色液态玻璃底色（配合 `backdrop-filter: blur(16–20px) saturate(1.12–1.14)`） |
| | `--surface` / `--surface-2` | `#ffffff` / `#fafbf5` | 输入框、表格行、次级面板底色 |
| **墨色文字** | `--ink` | `#1c3126` | 主标题、核心指标大数字、正文主色 |
| | `--ink-2` | `#3d5648` | 卡片小标题（`dt`）、表头次级重点文字 |
| | `--muted` / `--faint` | `#5c6f62` / `#6f8174` | 单位、辅助说明、占位提示（保持 ≥4.5:1 对比度） |
| **骨架与品牌** | `--sage-dark` / `--sage` / `--sage-light` | `#2c5139` / `#3f6a52` / `#57866a` | 侧栏、粘性表头、折线主色、键盘焦点环 |
| | `--sage-50` ~ `--sage-300` | `#f1f5ea` ~ `#bdd0ae` | 浅底悬浮态、目录激活态、分割弱线 |
| **主操作色** | `--action` / `--action-dark` | `#4f9452` / `#3c7d40` | 主按钮、表格正向操作标签 |
| **饱和度与语义** | 健康 `ok`（80%–100%） | `#267846` / 文字 `#1f5f38` / 底 `rgb(226 240 230 / .85)` | 年度/月度饱和度健康区间 |
| | 偏低 `low`（<80%） | `--warn: #8a6218` / 点 `#b59842` / 底 `--warn-soft: #fdf6e4` | 饱和度偏低预警、停用操作 |
| | 超负荷 `high`（>100%） | `--danger: #b23c2c` / 点 `#d32f2f` / 底 `--danger-soft: #fdeeea` | 饱和度超负荷预警、删除操作 |

## Typography

- **字体栈**：`--font-sans: "Microsoft YaHei UI", "Microsoft YaHei", "PingFang SC", "Hiragino Sans GB", "Segoe UI", sans-serif`（Windows EXE 与 macOS / Web 均具备清晰原生中文渲染）。
- **字号层级**：
  - 页头标题 `h1`：`clamp(24px, 2.6vw, 30px)`，`font-weight: 700`，`letter-spacing: -0.01em`
  - 总览主视觉卡指标数字：`clamp(24px, 2.4vw, 31px)`，`font-weight: 700`，`letter-spacing: -0.025em`
  - 总览常规指标卡数字：`clamp(21px, 2.2vw, 28px)`，`font-weight: 700`，`letter-spacing: -0.02em`
  - 图表标题 `h2`：`15.5px`，`font-weight: 700`
  - 正文与表格：`14px`；卡片指标名与紧凑控件：`12.5px`–`13px`；辅助说明与胶囊徽章：`11px`–`12px`

## Layout

- **工作台壳层**：桌面端左侧固定深鼠尾草绿导航栏（`.sidebar`）+ 右侧自适应主内容区（`.workspace-content`，内边距 `20px 26px 30px`，模块间距 `16px`）；`≤820px` 窄屏自动切换为顶部粘性横向导航。
- **首页总览网格**：
  - 顶部 5 张年度指标卡（`.overview-totals`）：`grid-template-columns: 1.28fr repeat(4, minmax(0, 1fr))`，间距 `16px`；`≤1120px` 折为双列且主视觉卡跨满首行，`≤520px` 单列堆叠。
  - 主体区（`.overview-body`）：左侧自适应单列图表流 + 右侧 `296px` 粘性目录与年度自动洞察栏。

## Elevation & Depth

浅色 macOS 悬浮层级通过「**外侧 1px 半透明同色相极细描边 + 内侧 1px 顶部白高光 + 三层同色相弥散投影**」协同构建：

```css
/* 默认态：接触微影 + 中距柔托 + 远距空气弥散 + 顶边内高光 */
--card-hairline: rgb(44 81 57 / .09);
--card-highlight: inset 0 1px 0 rgb(255 255 255 / .9);
--shadow-card:
  0 1px 2px rgb(24 46 34 / .04),
  0 6px 16px -4px rgb(24 46 34 / .06),
  0 16px 34px -10px rgb(24 46 34 / .07),
  var(--card-highlight);

/* Hover 悬浮态：仅小/浏览型卡片轻抬 -2px，描边与远距弥散同步柔和增强 */
--card-hairline-hover: rgb(44 81 57 / .16);
--shadow-card-hover:
  0 2px 4px rgb(24 46 34 / .05),
  0 12px 24px -6px rgb(24 46 34 / .09),
  0 22px 44px -12px rgb(24 46 34 / .11),
  inset 0 1px 0 rgb(255 255 255 / .96);

/* 弹出浮层（表头筛选 / 下拉框 / 日历 / 历史联想 / Tooltip / Toast） */
--shadow-float:
  0 2px 6px rgb(24 46 34 / .06),
  0 12px 28px -6px rgb(24 46 34 / .12),
  0 22px 44px -12px rgb(24 46 34 / .12),
  inset 0 1px 0 rgb(255 255 255 / .95);

/* 居中模态弹窗（ThemeDialog：新增/编辑/删除确认/导出/公告） */
--shadow-dialog:
  0 4px 10px rgb(20 42 29 / .08),
  0 20px 44px -10px rgb(20 42 29 / .18),
  0 34px 72px -16px rgb(20 42 29 / .22),
  inset 0 1px 0 rgb(255 255 255 / .96);
```

### 悬停位移边界规范
- **允许悬停轻抬 `-2px`（浏览型卡片）**：首页总览 5 张 KPI 卡、7 张图表卡（`.chart-section`）、右侧吸顶目录/洞察卡（`.aside-card`）、表单说明侧卡（`.form-aside`）。
- **保持静止不位移（交互/输入型容器）**：页头横幅、筛选栏（`.filters` / `.overview-filters`）、汇总工具栏（`.summary`）、数据表格外框（`.table-scroll`）、输入表单卡（`.password-form` / `.profile-form` / `.settings-form`）以及全部居中弹窗（`.theme-dialog`），防止打字或圈选表格时发生视觉抖动。

## Shapes

- **悬浮卡片大圆角**：`--r-card: 18px`（配合 `background-clip: padding-box`，确保半透明 `1px` 描边不被内部背景色染浑）。
- **面板与横幅圆角**：`--r-lg: 14px`（页头横幅、次级说明面板）；`12px`（单行筛选条、表格外框）。
- **内部控件与胶囊**：输入框/按钮 `--r-sm: 8px`；内嵌洞察块 `--r-md: 10px`；状态徽章与页头操作钮 `--r-pill: 999px`。

## Components

### 1. 浅色 macOS 悬浮指标卡（已应用于首页总览 5 张卡片）
- **结构与对齐**：`min-height: 112px`，`padding: 18px 20px`，`justify-content: space-between`，保证 5 张卡片顶部标题行（`dt`）严格处于同一水平视觉扫描线，底部主数字稳重落位。
- **圆点光晕指示器**：标题前 `7px` 圆点附带 `3px` 低透明同色系柔光环（`box-shadow: 0 0 0 3px ...`），提升精致度。
- **饱和度主视觉卡（`.overview-kpi-hero`）**：根据 `data-tone="ok" | "low" | "high"` 自适应切换珠光浅绿、暖阳米黄、柔雾浅红渐变底色，且描边与多层阴影同步染上对应语义色相，避免灰黑阴影破坏浅彩表面清透感。

### 2. 代码块 / 独立窗口类卡片扩展规范（可选变体）
当后续新增展示代码片段（`<pre><code>`）、命令终端或独立预览窗口类卡片时，可在同一套 `--r-card` + `--card-hairline` + `--shadow-card` 容器左上角或顶栏配备柔和化 macOS 三色圆点装饰（`10px` 圆点，间距 `7px`，`aria-hidden="true"`）：
- 关闭红：`#ff6058`（描边 `rgb(214 66 58 / .22)`）
- 最小化黄：`#febc2e`（描边 `rgb(209 148 22 / .22)`）
- 缩放绿：`#28c840`（描边 `rgb(31 164 52 / .22)`）

> 注意：**业务数据指标卡与统计图表卡不使用红黄绿窗口装饰点**，以免与页面内「高于 100% 红色 / 低于 80% 黄色 / 80%–100% 绿色」的饱和度核心图例产生视觉冲突。

## Motion & Transitions

工作台遵循**克制、利落、60fps 纯合成层**动效原则（仅动画 `opacity` 与 `transform`，严格遵守 `@media (prefers-reduced-motion: reduce)`）：

1. **导航页切换（三层联动 · 轻浮现淡入）**：
   - **侧边栏选中态**（`style.css` `.sidebar nav a::before`）：伪元素浅色毛玻璃胶囊以 `opacity` + `scale(.97 → 1)` 平滑过渡（`220ms cubic-bezier(.22, 1, .36, 1)`），默认态预留透明边框避免跳动。
   - **页头静物横幅**（`App.vue` `.workspace-header`）：外框保持静止；背景 2K 静物图预加载后以重叠交叉淡入淡出切换（新图 `260ms` 淡入，旧图延迟 `60ms` 后 `220ms` 淡出，消除中点透底闪烁）；标题与副标题 `out-in` 切换（离场 `80ms`，入场 `translateY(6px) → 0` `180ms`）。
   - **主体业务内容区**（`BusinessView.vue` `.page-fade-rise-*`）：全部顶级页面（含通过 `#account` 插槽纳入的「账户管理」）共用 `<Transition name="page-fade-rise" mode="out-in">`——旧页 `90ms ease-out` 淡出，新页 `190ms cubic-bezier(.22, 1, .36, 1)` 从 `translateY(8px)` 轻柔上浮淡入；仅在活跃过渡期挂载 `will-change`，常态绝不残留 `transform` 以保护首页总览 `.overview-aside` 的 `position: sticky`。
   - **滚动条复位**：在 `<Transition @after-leave>`（旧页刚完全淡出瞬间）执行 `window.scrollTo(0, 0)`，确保新页始终从顶部平稳浮现。
2. **弹窗与按钮微交互**：
   - 模态弹窗（`ThemeDialog.vue`）：`180ms` `translateY(8px) scale(.985)` 淡入淡出。
   - 可点击按钮：常态 `translateY(0)`，悬停轻抬 `translateY(-2px)` 并柔和扩大同色相底部阴影，离开或按下平滑回位（禁用态与纯图标关闭钮除外）。

## Do's and Don'ts

- **Do** 使用带墨绿色相（`rgb(24 46 34 / ...)`）或对应语义色相的多层低透明度负扩散（`spread < 0`）阴影，营造干净空气感。
- **Do** 在 `border: 1px solid` 半透明描边容器上声明 `background-clip: padding-box`，并叠加 `inset 0 1px 0` 白色顶边微高光。
- **Do** 遵守 `@media (prefers-reduced-motion: reduce)`，保持动效克制（Hover 缓动采用 `cubic-bezier(.22, 1, .36, 1)`）。
- **Don't** 套用纯黑 `rgba(0, 0, 0, 0.15)` 阴影或冷蓝灰 `#f5f5f7` / `#e5e7eb` 色值，那会与 `#f3f5ec` 暖米白鼠尾草画布脱节发脏。
- **Don't** 在卡片一侧加粗色条（`border-left: 4px solid`），统一使用全周 `1px` 极细半透明描边、柔和渐变表面与精致状态胶囊表达语义。
