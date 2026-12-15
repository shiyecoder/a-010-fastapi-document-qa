# 基于FastAPI+Vue的本地文档智能问答系统的设计与实现

**项目编号** `A-010`  
**技术栈** Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-010，基于FastAPI+Vue的本地文档智能问答系统的设计与实现」。具体材料以回复为准。

## 项目简介

解决传统本地文档「关键词搜索效率低、信息提取不精准」的问题。

实现「提问即获精准答案」的高效检索模式（文本检索 + 模型生成）。

提供一套带后台管理（用户 / 角色 / 菜单 / 权限）的完整 Web 系统。

为管理员提供线路、公共等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　多格式文档上传、自动解析与切片索引、带原文引用的问答、检索范围选择、历史会话管理、解析状态跟踪。

#### 适用角色

- 列表 / 新增 / 编辑 / 删除（含角色编码、名称、状态、备注）。
- 分配菜单（树形复选。隐藏「菜单管理」节点）。

#### 核心功能

**认证模块**

用户注册（用户名、密码、邮箱、昵称、验证码可选）。头像上传（图片上传组件，上传后右上角实时同步）。

**个人中心**

查看 / 修改个人资料（昵称、邮箱、手机、性别、简介）。头像上传组件（不能用 URL 输入）。

**用户管理**

列表（支持按用户名/昵称/状态搜索。分页）。新增 / 编辑 / 删除 / 重置密码 / 启停用。

**菜单管理（隐藏菜单本身，但接口保留）**

- 树形菜单（一级目录、二级菜单、按钮）。
- **字段**　父菜单、菜单名称、路由、组件、图标、排序、是否隐藏、权限标识。

**文档管理**

- **文档上传（多格式**　PDF、DOC、DOCX、XLS、XLSX、TXT，单文件 ≤ 100MB）。
- **文档列表（搜索**　名称/类型/上传人/状态。分页）。
- **文档详情（结构化内容预览**　章节 / 段落 / 表格）。
- **解析状态**　等待中、解析中、已完成、失败。
- OCR 处理扫描件 (PaddleOCR 钩子，提供本地占位实现)。

**智能问答**

- 选择文档范围（全部 / 单个文档）。
- 流式/同步返回答案 + 命中片段（文档名 + 页码 / 段落号）。
- **历史记录列表（搜索**　问题关键字。分页）。
- 历史详情（问题、答案、命中来源、耗时）。

文档总数 / 用户数 / 问答次数 / 今日问答（数字卡片）。

**系统监控**

操作日志（用户、模块、操作、IP、耗时、时间。分页）。登录日志（用户、IP、UA、状态、时间。分页）。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（SQLAlchemy Pool），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

#### 可演示的业务场景

**验收清单（执行项目生成后逐条核对）**

[ ] 任意角色登录，菜单按权限动态加载，且不显示「菜单管理」。[ ] 首页 5–7 图表一屏显示，无滚动条溢出。[ ] 上传图片处统一使用 ImageUpload 组件。[ ] 时间显示统一通过 formatTime。[ ] 个人信息修改 / 密码修改 / 头像上传 → 右上角同步。[ ] SQL 数据 create_time 分散在最近 60 天。[ ] 登录注册页面重做，含主题背景图。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-010/08.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
