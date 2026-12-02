# AGENTS.md · iTime 跨设备 AI 协作记忆

> 本文档随 Git 同步，供多设备 AI 编码助手快速建立上下文。修改任务时请**精准按需读取**，无需遍历全仓业务源码；视觉令牌与卡片细则详见根目录 [DESIGN.md](./DESIGN.md)，产品边界详见 [PRODUCT.md](./PRODUCT.md)。

---

## 1. 技术栈与工程约束

- **前端**：Vue 3 (`<script setup>`) + Vite 8，**零第三方 UI 组件库 / 图标库依赖**，纯原生 CSS 变量令牌 + `<dialog>` / Popover / SVG 图表。
- **后端**：Python 3.12 (`uv` 管理) + FastAPI + Pydantic v2 + SQLAlchemy 2 + SQLite（账号配置库 + 按自然年分库）。
- **核心业务红线**：
  - 保留既有角色路由权限（`admin` / `user`）、API 契约与统计口径。
  - **统计口径**：管理员账号不计入统计；**年假**计入实际工时与饱和度，**不计入**项目投入工时与有效代码行；首页总览与年度 XLSX 导出共用同一套后端统计结果。

---

## 2. 核心目录结构

```text
itaskweb-python/
├── AGENTS.md                 # AI 跨设备上下文与文件地图（本文件）
├── DESIGN.md                 # 视觉设计系统、CSS 令牌与 macOS 悬浮卡片规范
├── PRODUCT.md                # 产品定位、用户角色与业务不变量
├── README.md                 # 运行、测试与 EXE 打包说明
├── pyproject.toml / uv.lock  # Python 依赖锁（uv）
├── build_all.py / itime.spec # Windows 双 EXE（启动/关闭服务）打包脚本
├── backend/                  # FastAPI 后端与测试
│   ├── run.py                # 后端启动入口（默认端口 8010）
│   ├── seed_mock.py          # 模拟员工与工时数据生成脚本
│   ├── app/                  # 业务模块（auth.py 认证会话、business.py 工时/统计/导出等）
│   └── tests/                # Python 单元测试（unittest）
└── frontend/                 # Vue 3 + Vite 前端工作台
    ├── index.html
    ├── package.json          # scripts: dev / build / preview
    ├── src/                  # 前端源码与静态插画资源（见下方文件地图）
    └── tests/                # 前端纯逻辑测试（routes / table / toast）
```

---

## 3. 前端与样式文件地图（按需精准读取指南）

| 文件路径 | 职责说明 | 样式/定位提示 |
| --- | --- | --- |
| `frontend/src/main.js` | 应用挂载入口，全局唯一引入 `./style.css` | 仅 5 行，通常无需修改 |
| `frontend/src/style.css` | **全局设计令牌 (`:root`)**、基础重置、表单控件、登录森林动画、左侧导航栏 `.sidebar`、顶栏 `.workspace-header`、账户/个人表单卡片及全局响应式 | `:root` 位于 L4–L87（悬浮卡片令牌位于 L60–L75）；工作台壳层、页头与表单卡片位于 L906–L1082 |
| `frontend/src/App.vue` | 登录页、工作台左右分栏壳层、页头横幅配图切换、账户改密表单、版本更新弹窗 | 含 `<style scoped>` 登录反馈与弹窗微调 |
| `frontend/src/BusinessView.vue` | 核心业务视图：**首页总览（含顶部 5 张年度指标卡 `.overview-totals` + 右侧吸顶目录/洞察 `.aside-card`）**、工时记录、用户管理、通用设置、年度导出弹窗 | 总览模板位于 L515–L580；总览与 5 张卡片样式位于 `<style scoped>` L950–L1014 |
| `frontend/src/StatChart.vue` | 首页总览图表卡片（`.chart-section`）：SVG 折线图（含 80%/100% 阈值虚线与悬浮 Tooltip）与 CSS Subgrid 水平柱状图 | 独立 `<style scoped>`（约 L108–L144） |
| `frontend/src/ThemeDialog.vue` | 基于原生 `<dialog>` 的通用弹窗容器 | 弹窗圆角、遮罩与动效 |
| `frontend/src/ThemeSelect.vue` | 自定义主题下拉选择器 | 配合工作台筛选栏、分页、月份选择 |
| `frontend/src/ThemeDatePicker.vue` | 自定义主题日期选择器 | 工时新增/编辑日期选择 |
| `frontend/src/PartialDateFilter.vue` | 年/月/日可逐级留空的区间筛选控件 | 工时记录起止日期筛选 |
| `frontend/src/RecordColumnFilter.vue` | 表头漏斗筛选器（枚举多选排除、数值区间、排序切换） | 表格列头弹出层排版 |
| `frontend/src/RecordHistoryField.vue` | 项目/描述/备注历史输入联想下拉框 | 工时编辑弹窗内使用 |
| `frontend/src/ToastHost.vue` / `toast.js` | 全局轻提示队列与宿主组件 | 操作反馈通知 |
| `frontend/src/routes.js` | 角色路由表与路径解析（`/overview`, `/records`, `/users`, `/profile`, `/settings`, `/account`） | 纯 JS 路由裁剪 |
| `frontend/src/table.js` / `api.js` | 表格分页/筛选校验纯函数、`fetch` 请求封装 | 对应 `frontend/tests/*.test.js` |

---

## 4. 主题色变量体系速览

完整规范见 [DESIGN.md](./DESIGN.md)，核心 `:root` 变量位于 `frontend/src/style.css`：

- **画布与表面**：`--canvas: #f3f5ec`（暖米白鼠尾草纸感底色）、`--surface: #ffffff`、`--surface-2: #fafbf5`
- **墨色层级**：`--ink: #1c3126`（主文字/深墨绿）、`--ink-2: #3d5648`、`--muted: #5c6f62`、`--faint: #6f8174`
- **品牌鼠尾草绿**：`--sage: #3f6a52`、`--sage-dark: #2c5139`、`--sage-light: #57866a`、`--sage-50` ~ `--sage-300`
- **主操作草木绿**：`--action: #4f9452`、`--action-dark: #3c7d40`、`--action-light: #65ad68`、`--action-50` ~ `--action-200`
- **语义状态色**：
  - 健康（80%–100%）：深翠绿 `#267846` / `#1f5f38`
  - 偏低（<80%）：暖琥珀黄 `--warn: #8a6218` / `--warn-soft: #fdf6e4`
  - 超负荷（>100%）/ 危险：`--danger: #b23c2c` / `--danger-soft: #fdeeea`
- **浅色 macOS 液态悬浮令牌**：`--r-card: 18px`、`--card-bg`、`--glass-bg`、`--card-hairline`、`--card-hairline-hover`、`--card-highlight`、`--shadow-card`、`--shadow-card-hover`、`--shadow-float`、`--shadow-dialog`

---

## 5. 卡片设计规范与演进进度

### 核心视觉特征（清爽浅色 macOS 悬浮卡片）
1. **圆角与内边距裁剪**：统一采用 `--r-card: 18px` 大圆角 + `background-clip: padding-box`，保证半透明极细描边清透不发灰。
2. **1px 极细半透明描边 + 顶边高光**：外描边使用鼠尾草墨色低透明色 `--card-hairline: rgb(44 81 57 / .09)`（悬浮加深至 `.16`），配合内侧顶部高光 `--card-highlight: inset 0 1px 0 rgb(255 255 255 / .9)` 塑造轻量玻璃边缘质感。
3. **多层同色相弥散阴影**：严禁使用纯黑 `rgba(0,0,0,...)` 阴影；统一采用深森林墨绿 `rgb(24 46 34 / ...)` 三层渐进弥散阴影（`--shadow-card` / `--shadow-card-hover`），Hover 轻抬 `translateY(-2px)`。
4. **窗口/代码块装饰圆点约定**：代码块、终端或独立预览窗口类卡片可在左上角搭配 macOS 红黄绿三色圆点装饰；**数据指标卡（如总览 KPI 卡）禁用红黄绿装饰点**，避免与「红=超负荷 / 黄=偏低 / 绿=健康」的饱和度业务语义混淆。

### 演进状态与跨主机交接锚点
- [x] **首页总览顶部 5 张年度指标卡**（`BusinessView.vue` `.overview-totals > div` 及 `.overview-kpi-hero` 三态饱和度主卡）
- [x] **全站页面卡片与表单容器统一**：
  - 总览图表卡与悬浮 Tooltip（`StatChart.vue` `.chart-section` / `.trend-tooltip`）
  - 总览右侧吸顶目录与自动洞察卡（`BusinessView.vue` `.aside-card` / `.insight-item`）
  - 页头横幅、筛选栏、汇总栏、数据表格外框、通用设置卡片（`style.css` `.workspace-header`；`BusinessView.vue` `.filters` / `.overview-filters` / `.summary` / `.table-scroll` / `.settings-form`）
  - 账户改密与个人信息表单卡及说明卡（`style.css` `.password-form` / `.profile-form` / `.form-aside`）
- [x] **全站弹窗与弹出浮层液态玻璃统一**：
  - 全部居中弹窗（新增/编辑工时、添加用户、编辑任务、导出配置/进度、删除确认、版本公告、登录反馈：`ThemeDialog.vue` `.theme-dialog` + `App.vue`，不加红黄绿圆点）
  - 全部小型浮层（`RecordColumnFilter.vue`、`ThemeSelect.vue`、`ThemeDatePicker.vue`、`RecordHistoryField.vue`、`ToastHost.vue`）
- [x] **导航页切换三层联动轻浮现过渡与滚动复位（`v20261202`）**：
  - 侧栏选中态毛玻璃胶囊平滑过渡（`style.css` `.sidebar nav a::before`）
  - 页头横幅稳框换图（`App.vue` 预加载 + 重叠交叉淡入淡出与标题微浮现）
  - 主体内容区统一 `page-fade-rise` 轻浮现淡入（`BusinessView.vue`，含 `#account` 插槽）与 `@after-leave` 自动复位滚动条至顶部；常态不残留 `transform`/`will-change`，保护首页总览右侧 `sticky` 吸顶
- **悬停动效约定**：浏览型卡片（KPI 卡、图表卡、洞察目录卡、表单说明卡）悬停轻抬 `-2px`；表格、筛选栏、表单与弹窗悬停保持静止，防止交互抖动。
- **换机接力约定**：另一台工作主机拉取最新 `main` 后，AI 直接读取根目录 `AGENTS.md` + `DESIGN.md` 即可掌握全站液态悬浮卡片体系，无需重复摸底。

---

## 6. 常用校验命令

```powershell
# 前端单元测试与生产构建校验
node frontend/tests/routes.test.js
node frontend/tests/table.test.js
node frontend/tests/toast.test.js
npm.cmd --prefix frontend run build

# 后端单元测试
uv run --locked --directory backend python -m unittest discover -s tests -v
```
