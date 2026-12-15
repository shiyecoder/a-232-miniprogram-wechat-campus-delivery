# 基于SpringBoot+微信小程序的校园外卖柜管理系统设计与实现

**项目编号** `A-232`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-232，基于SpringBoot+微信小程序的校园外卖柜管理系统设计与实现」。具体材料以回复为准。

## 项目简介

校园外卖配送存在管理混乱、餐品错拿/丢失、信息沟通不畅等问题。本系统以智能外卖柜为核心载体，构建学生、骑手、管理员三端协同的数字化管理平台，实现从存餐到取餐的全流程闭环管理。

为管理员提供骑手、用户、菜单、Cell、公告、账户等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　骑手扫码存件、柜格状态管理、取件码生成与核验、超时未取提醒、远程开柜、故障格口标记。

#### 适用角色

- **学生（用户）**　校园师生，外卖的最终取餐人。
- **骑手（配送员）**　负责将外卖存入柜中的配送人员。
- **管理员**　系统后台管理人员，负责平台运营与维护。

#### 核心功能

- **状态驱动**　17 个字段使用枚举值表达业务状态（如 role.status、menu.visible、menu.is_system），状态流转在服务层集中处理，前端只做展示。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

- **展示列**　用户名 / 密码(SHA-256) / 昵称 / 头像路径 / 性别 0未知 1男 2女 / 学院 / 宿舍楼栋 / 手机号。

- **展示列**　用户名 / 密码(SHA-256) / 昵称 / 真实姓名 / 头像路径 / 手机号 / 身份证号 / 身份证正面照片。

- **展示列**　订单编号 / 骑手ID / 取餐用户ID / 柜体ID / 格口ID / 取餐码(6位) / 状态 0待取餐 1已取餐 2已超时 3异常 4已处理 / 备注信息。

**全局 tabBar**

未配置 tabBar，首页通过功能卡片进入各子页面。小程序未配置 tabBar，页面通过首页卡片或按钮跳转进入。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 role、menu、role_menu）建立索引，18 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/01.jpg)
[![学生取件确认页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/02.jpg)

[![服务评价页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/03.jpg)
[![骑手存件操作页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/04.jpg)

[![骑手认证审核页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/05.jpg)
[![柜体管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/06.jpg)

[![订单管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/07.jpg)
[![首页仪表盘](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/08.jpg)

[![数据统计图表](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/09.jpg)
[![消息中心页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-232/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-232」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
