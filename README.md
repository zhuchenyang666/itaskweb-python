# iTime 工时管理系统

iTime 是一款面向研发与项目团队的轻量级工时管理与年度工作饱和度分析系统，支持 Web 浏览器访问与 Windows 独立可执行程序（EXE）一键部署。

---

## 技术栈

| 层级 | 技术选型 | 说明 |
| --- | --- | --- |
| **前端框架** | Vue 3 (`<script setup>`) + Vite 8 | 零第三方 UI 组件库依赖，轻量构建 |
| **前端路由与状态** | 原生 History API (`pushState` / `popstate`) + Vue Reactivity | 角色驱动路由裁剪与权限兜底 |
| **前端视觉与图表** | 原生 CSS 变量设计令牌（鼠尾草绿主题）+ 自研 SVG 折线图 / CSS Subgrid 柱状图 | 支持 80%/100% 参考虚线、悬浮 Tooltip、原生 `<dialog>` 与 `popover` |
| **后端框架** | Python 3.12 + FastAPI + Pydantic v2 + Uvicorn | RESTful API、参数校验、同源校验与安全响应头 |
| **数据持久层** | SQLAlchemy 2 + SQLite（账号库 + 按年分库） | 账号与配置集中存储，工时按自然年独立建库，支持 `ATTACH` 跨年原子迁移 |
| **统计与报表** | `chinese-calendar` + `openpyxl` | 结合中国法定节假日计算工作日与饱和度，导出带公式的年度 XLSX 报表 |
| **依赖与打包** | `uv` (`pyproject.toml` / `uv.lock`) + `npm` + PyInstaller | 锁定前后端依赖，支持打包为免运行环境的 Windows 双 EXE |

---

## 核心功能逻辑

### 1. 认证与会话机制
- **登录认证**：采用 `HttpOnly` + `SameSite=Strict` Cookie 会话（`itime_session`），登录校验区分具体失败原因（账号不存在、账号已停用、密码不匹配），前端配套分阶段进度条与反馈动画。
- **会话生命周期**：会话统一在北京时间次日 00:00 自动失效；支持主动退出与修改密码（改密或管理员重置密码后会立即撤销该用户全部历史会话）。
- **角色与路由**：内置管理员（`admin`）和普通员工（`user`）两类角色，前端路由按角色自动过滤并拦截越权访问：
  - 普通员工：`/records`（本人记录）、`/profile`（个人信息）、`/account`（账户管理）
  - 管理员：`/overview`（首页总览）、`/records`（全员记录）、`/users`（用户管理）、`/settings`（通用设置）、`/account`（账户管理）

### 2. 工时记录与多维检索
- **增删改与历史联想**：新增/编辑工时支持自定义主题日历；所属项目、任务描述、备注按填报人历史记录提供实时模糊联想。修改日期跨年份时，后端通过 SQLite `ATTACH DATABASE` 在同一事务中完成原库删除与目标年份库写入。
- **表头漏斗筛选与组合排序**：
  - 日期支持年月日逐级留空的起止区间（留空时跨全部年度库合并查询）。
  - 文本列按表头枚举值及条数精确多选排除；工时与有效代码行支持数值区间筛选；各列条件取交集后再叠加顶部关键词模糊搜索。
  - 默认按日期降序，可排序列支持「升序 / 降序 / 不排序」切换，多列按从左到右优先级归并排序。
- **分页与批量操作**：支持每页 10 / 20 / 30 / 40 / 50 / 100 条及页码跳转；支持当页多选批量删除，部分失败时反馈实际成功数并保留失败项重试。

### 3. 首页总览与年度 XLSX 导出（管理员）
- **统一统计口径**：总览页面与年度 XLSX 导出共用同一套后端统计引擎（`annual_payload` + `calculate_statistics`）。管理员账号不计入统计；年假计入实际工时与饱和度，不计入项目投入工时和有效代码行。
- **总览看板布局**：
  - 顶部单行筛选栏（年份 + 是否包含停用人员）与 5 张年度指标卡（团队年度综合饱和度主视觉卡、实际工时、统计人数、项目数量、有效代码行）。
  - 下方采用「左单列主图 + 右侧吸顶快捷目录与年度自动洞察」双栏排版：涵盖团队月度饱和度折线图（含 80%/100% 参考虚线与悬浮详情）、任务类型工时占比、月度实际工时、项目投入工时、个人年度/月度饱和度、项目有效代码行；右侧自动提炼峰值月份、最高投入项目与人员负荷分布。
  - 无工时记录的年份自动展示空态提示，不误报节假日数据异常。
- **年度报表导出**：导出弹窗独立于页面筛选状态，可自由指定导出年份与是否包含停用人员，生成包含明细与汇总公式的 `worktime-YYYY.xlsx`。

### 4. 用户管理与通用设置（管理员）
- **账号全生命周期**：支持新增员工（默认初始密码 `123456`）、重置密码、停用、重新启用与永久删除。停用会撤销登录态但保留历史工时；永久删除会同步清理该员工在所有年度库中的工时记录，并通过 `user_id_floor` 防止已删 ID 被复用到新账号。
- **工时规则与任务维护**：可配置标准日工时（小时/天）和年度年假总额（天/人/年）；任务类型支持双列检索、排序、编辑（保留历史别名）与批量删除（删除任务会级联清理所有年份中该任务及其历史别名对应的工时记录）。

---

## 本地运行与构建

### 1. 安装依赖

```powershell
uv sync --locked
npm.cmd --prefix frontend ci
```

### 2. 启动开发服务

```powershell
# 终端 1：启动后端（默认监听 8010，首次启动自动初始化数据库，管理员 admin / 123456）
$env:ITIME_ENV = "local"
uv run --locked python backend/run.py

# 终端 2：启动前端（访问 http://127.0.0.1:5173，/api 自动代理至 8010）
npm.cmd --prefix frontend run dev
```

> 可选：首次启动前可执行 `uv run --locked python backend/seed_mock.py` 生成模拟员工与工时数据。

### 3. 运行测试与前端构建

```powershell
uv run --locked --directory backend python -m unittest discover -s tests -v
node frontend/tests/table.test.js
node frontend/tests/toast.test.js
node frontend/tests/routes.test.js
npm.cmd --prefix frontend run build
```

### 4. 打包 Windows EXE

```powershell
npm.cmd --prefix frontend ci
uv run --locked --no-dev --group build python build_all.py
```

构建产物输出至 `release/iTime-日期时间/`，包含 `启动工时服务.exe` 与 `关闭工时服务.exe`，可直接复制到 64 位 Windows 主机运行。
