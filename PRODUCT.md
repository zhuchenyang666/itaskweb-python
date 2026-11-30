# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- 员工使用 iTime 填报工时、查询本人记录并维护个人信息。
- 管理员查看全员工时和年度工作饱和度，管理人员和任务类型，并导出年度 XLSX。

## Product Purpose

iTime 将日常工时填报与年度工作饱和度统计连接起来，让员工维护工作记录，让管理员按人员、项目、月份和任务类型了解工时分布。

## Operating Context

- 界面为简体中文，现有 Vue 工作台可通过浏览器使用，也随 Windows EXE 分发。
- 工时记录支持按列筛选和排序。年度总览与 XLSX 采用相同统计口径，导出设置独立于页面筛选。
- 账号权限区分员工和管理员。停用人员的历史工时保留，管理员可选择将其纳入统计。

## Capabilities and Constraints

现有后台业务已投入使用。界面迭代须保留现有权限、路由、业务流程、接口及统计口径。年假计入实际工时和饱和度，不计入项目投入与有效代码行。

## Brand Commitments

延续 iTime 名称、应用图标和鼠尾草绿主题。界面清晰易扫读，适合日常填报和管理查阅。
