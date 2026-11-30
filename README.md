# iTime 工时管理

iTime 使用 Vue、FastAPI、SQLAlchemy 和 SQLite，支持工时填报、人员管理和年度工作饱和度统计。员工只查看自己的工时记录。管理员可查看全员工时总览、管理账号和任务类型，以及导出年度 XLSX。

## 拉取后本地运行

以下命令在 Windows PowerShell 中执行。请先安装 Git、uv 和 Node.js（20.19+ 的 20.x，或 22.12+），确保 `git`、`uv` 和 `npm.cmd` 可用。uv 会按 `.python-version` 选用 Python 3.12，需要时自动下载。 [uv 安装说明](https://docs.astral.sh/uv/getting-started/installation/)

### 首次克隆

~~~powershell
git clone https://github.com/zhuchenyang666/itaskweb-python.git
cd itaskweb-python
uv sync --locked
npm.cmd --prefix frontend ci
~~~

`uv sync --locked` 按 `uv.lock` 创建或同步根目录的 `.venv`，包含运行和测试依赖。`npm.cmd --prefix frontend ci` 按 `frontend/package-lock.json` 安装前端依赖。已经克隆仓库时，从项目根目录执行最后两条命令即可。

本地默认读取 `backend/resources/config.example.yaml`。需要自定义配置时，将它复制为同目录的 `config.yaml` 后编辑。已有本地配置可继续使用。

### 启动后端和前端

在项目根目录打开第一个 PowerShell 窗口，启动后端。

~~~powershell
$env:ITIME_ENV = "local"
uv run --locked python backend/run.py
~~~

在项目根目录打开第二个 PowerShell 窗口，启动前端。

~~~powershell
npm.cmd --prefix frontend run dev
~~~

浏览器访问 [http://127.0.0.1:5173](http://127.0.0.1:5173)。Vite 会把 `/api` 请求转发到本机 `8010` 端口。如果已有 `backend/resources/config.yaml`，请将 `server.environments.local.port` 改为 `8010`。首次启动会初始化数据库，管理员账号为 `admin`，初始密码为 `123456`。在各自窗口中按 `Ctrl+C` 停止服务。正式使用前请修改管理员初始密码。

### 在 PyCharm 调试后端

`backend/run.py` 启动 FastAPI。开发模式下，`http://127.0.0.1:8010/` 返回后端名称和版本，`/docs` 提供接口文档。工时管理页面由 Vite 在 `5173` 端口提供。 [FastAPI 接口文档](http://127.0.0.1:8010/docs)

1. 用 PyCharm 打开仓库根目录。运行 `uv sync --locked` 后，在项目设置中选择已有的解释器 `.venv\Scripts\python.exe`。
2. 在 `Run → Edit Configurations` 新建 `Python` 配置。`Script path` 选择 `backend/run.py`，`Working directory` 选择仓库根目录，解释器选项目解释器，环境变量添加 `ITIME_ENV=local`。 [PyCharm 配置说明](https://www.jetbrains.com/help/pycharm/run-debug-configuration-python.html)
3. 为了让请求和断点落在同一个进程，在本地 `backend/resources/config.yaml` 中将 `server.environments.local.reload` 改为 `false`。如果还没有这个文件，先复制同目录下的 `config.example.yaml`。
4. 在 `backend/app/auth.py` 或 `backend/app/business.py` 的接口函数里打断点，用 **Debug** 启动配置。可以在 `/docs` 中发送请求，也可以在 PyCharm 的终端中运行 `npm.cmd --prefix frontend run dev`，打开 [工时管理页面](http://127.0.0.1:5173) 并操作页面触发接口。

### 可选的模拟数据

如需体验员工账号和工时记录，可在首次启动后端前，从项目根目录运行以下命令。

~~~powershell
$env:ITIME_ENV = "local"
uv run --locked python backend/seed_mock.py
~~~

模拟员工账号见 `backend/mock/人员账号清单.csv`，初始密码为 `123456`。

### 拉取更新

在项目根目录执行以下命令，再按上面的启动步骤重启服务。

~~~powershell
git pull
uv sync --locked
npm.cmd --prefix frontend ci
~~~

本地配置和 SQLite 数据可继续使用。新增 Python 依赖时使用 `uv add 包名`，并一并提交 `pyproject.toml` 和 `uv.lock`。

## 项目结构

- `backend/app/` 包含 FastAPI 接口、数据库模型和 Excel 导出逻辑。`backend/run.py` 启动本地后端，`backend/tests/` 存放后端测试。
- `frontend/` 是 Vue 和 Vite 前端，`package-lock.json` 锁定前端依赖。
- 根目录的 `pyproject.toml` 声明 Python 依赖，`uv.lock` 锁定解析结果，`.python-version` 指定 Python 3.12。`build_all.py` 和 `itime.spec` 负责打包 Windows EXE。

## 功能

- 登录和返回首页时显示加载动画。会话在北京时间次日零点失效，也可主动退出。
- 根路径 / 是登录入口。工时记录、首页总览、用户管理、通用设置、账户管理、个人信息分别使用 /records、/overview、/users、/settings、/account、/profile。可直接打开、刷新和使用浏览器前进后退，页面仍受账号权限限制。
- 新增和编辑工时支持主题日历。所属项目、任务描述和备注按填报人的历史内容提供候选，输入文字可匹配候选的任意位置。没有匹配项时不展开列表。
- 工时记录和用户管理支持每页 10、20、30、40、50 或 100 条，默认 20 条，可跳转到指定页。
- 工时记录通过表头漏斗逐列筛选。日期为包含两端的起止区间，年月日可逐级留空，两端都留空时查询全部年度数据库。文字列按勾选值精确匹配，工时和有效代码行按数值范围筛选；各列条件同时满足后，再应用上方关键词。
- 工时记录、用户管理和通用设置的文字列表头筛选列出已有值及条数，可全选或逐项勾选；模糊搜索使用表格上方关键词。日期使用起止日期，工时和有效代码行使用起止数值范围。
- 工时记录默认仅按日期升序，其他列不参与排序。可排序列在表头筛选弹层中用“升序／降序／不排序”单选项切换。参与排序的列按表格从左到右确定优先级。新增、编辑、删除和切换导航页后保留筛选，序号按结果从 1 连续编号。
- 管理员可创建、停用、重新启用员工和重置密码。停用后保留历史工时，并撤销该账号的登录会话。
- 工时记录和用户管理支持勾选当前页记录并批量删除。用户批量删除采用停用方式；管理员和已停用用户不能勾选。切换页面、分页或筛选条件会清空勾选，部分删除失败时显示实际完成数量，并保留仍在当前页的失败项供重试。
- 通用设置中的任务按每页左右两列展示，支持关键词、列筛选、排序和批量删除。删除任务会删除所有年份中该任务名称及其历史别名对应的工时记录；用户管理表头也支持逐列筛选和排序。
- 侧栏底部的 v.20261112 入口可查看当前版本更新说明。
- 管理员首页总览和年度 XLSX 共用全员统计口径。年度导出弹窗默认选择当年，并可独立勾选是否包含停用人员，初始为不包含；浏览页面的筛选不会改变导出设置。管理员自身不计入统计。年假计入实际工时和饱和度，不计入项目投入与有效代码行。
- 首页总览的团队月度饱和度使用折线图。任务类型工时占比及其他横向柱状图可各自通过“升序／降序／不排序”单选项按数值排序，默认全部降序，“不排序”恢复原始数据顺序。

## 配置和数据

环境由 backend/resources/config.yaml 的 server.active 决定，可用 ITIME_ENV 覆盖。未创建本地配置时使用仓库中的 config.example.yaml。默认数据位置如下。

| 环境 | 账号库 | 2026 年工时库 |
| --- | --- | --- |
| local | backend/mock/accounts.sqlite3 | backend/mock/2026/worktime.sqlite3 |
| production | backend/real/accounts.sqlite3 | backend/real/2026/worktime.sqlite3 |

账号和通用设置存于账号库，工时按年存储。备份时先停服并复制整个数据目录，或使用 SQLite 备份接口。切换环境不会复制数据。

仓库使用匿名模拟员工。若需保留自己的测试名单，可在 backend/mock/roster.csv 写入无表头的 CSV，每行为“姓名、旧账号前缀、现账号”。实际数据库、名单、本机配置、日志和发布包均不提交到 Git。

- seed_mock.py --replace 会先备份本地模拟库，再替换模拟人员和工时。
- seed_mock.py --rebalance 会先备份，再调整带模拟标记的工时。
- migrate_accounts.py 可根据本地名单迁移旧账号，保留用户 ID 并备份账号库。

## Windows EXE

在开发电脑的项目根目录执行以下命令重新打包。

~~~powershell
npm.cmd --prefix frontend ci
uv run --locked --no-dev --group build python build_all.py
~~~

每次构建会在 `release` 下生成独立的 `iTime-日期时间` 目录。发布包默认使用 `production`，复制正式数据库快照。

### 部署和升级

- 将整个发布目录复制到 64 位 Windows 主机的可写目录。双击 `启动工时服务.exe` 启动，双击 `关闭工时服务.exe` 正常停服。启动程序内置页面、API 和运行依赖，服务主机无需安装 Python 或 Node.js。
- EXE 通过 `server.desktop.listen-host` 和 `server.desktop.port` 配置监听地址和端口，默认 `0.0.0.0:5173`。`server.desktop.open-browser` 控制是否自动打开浏览器，当前环境的 `browser-host` 决定访问地址。
- 升级前先停服并备份数据，然后替换同批次的两个 EXE，保留服务器上的 `backend/resources/config.yaml`、SQLite 数据和 `logs/`。
- 启动失败时查看 `logs/server_YYYYMMDD.log` 和 `logs/console_YYYYMMDD.log`。日志按北京时间分日，默认每天 01:00 清理超过 7 天的日志。也可以用 `--check` 参数运行启动 EXE，查看 `logs/check.json` 中的自检结果。

## 测试

~~~powershell
uv run --locked --directory backend python -m unittest discover -s tests -v
cd frontend
npm.cmd ci
node tests/table.test.js
node tests/toast.test.js
node tests/routes.test.js
npm.cmd run build
~~~

后端测试使用临时数据库，无需启动服务。
