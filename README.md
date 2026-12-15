# 基于SpringBoot+Vue的实时通信系统

**项目编号** `A-114`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-114，基于SpringBoot+Vue的实时通信系统」。具体材料以回复为准。

## 项目简介

为管理员提供订单、菜品、通知、商家、骑手、仪表盘等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　菜品浏览下单、商家接单制作、骑手任务推送、配送状态更新、订单状态实时同步、地址管理。

本系统以典型外卖业务流程为背景，基于 WebSocket + STOMP 实现订单信息的实时推送与状态同步，包含用户端、商家端、骑手端和后台管理端四个终端。

#### 适用角色

- 用户选择角色（admin/user/merchant/rider），输入用户名和密码。
- 系统根据角色查询对应的数据表，校验密码和账号状态。
- **用户(User)**　普通消费者，浏览商家、下单、查看订单状态。
- **商家(Merchant)**　店铺经营者，管理菜品、处理订单。
- **骑手(Rider)**　配送人员，接收配送任务、更新配送状态。
- **管理员(Admin)**　系统管理者，管理用户/商家/骑手，监控数据。

#### 核心功能

**系统特点**

- **单端集中**　Vue 管理后台，所有功能在同一入口内完成，交互路径短。
- **状态驱动**　11 个字段使用枚举值表达业务状态（如 admin.status、user.gender、user.status），状态流转在服务层集中处理，前端只做展示。
- **技术要点**　Token 鉴权、文件上传、分页查询、ECharts 图表。
- **四端协同**　支持用户、商家、骑手、管理员四种角色，各端功能独立且数据联动。
- **实时推送**　基于WebSocket + STOMP协议，订单状态变更实时推送至各关联终端。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

- **展示列**　用户名 / 密码 / 昵称 / 手机号 / 邮箱 / 头像 / 性别 0:未知 1:男 2:女 / 状态 1:启用 0:禁用。

- **展示列**　订单编号 / 用户ID / 商家ID / 骑手ID / 配送地址 / 联系人 / 联系电话 / 订单总额。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

- **数据来源**　getAvailableOrders()（状态=2的待取餐订单）。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **实时通知**　基于 WebSocket + STOMP 的订单状态实时推送。

今日订单统计 — 数字卡片展示（今日订单数、今日营业额、今日新增用户、活跃骑手）。

#### 业务流程与规则

**订单状态流转汇总**

更新数据库中的订单状态和相关时间字段。记录推送日志到push_log表。

#### 系统设计

**技术要求**

- 图片使用上传组件而非URL输入。
- **配色方案**　专业商业化风格（蓝色+深灰为主调，无紫色和橙色）。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/01.jpg)
[![演示视频 00:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/02.jpg)

[![演示视频 00:20](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/03.jpg)
[![演示视频 00:35](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/04.jpg)

[![演示视频 00:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/05.jpg)
[![演示视频 01:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/06.jpg)

[![演示视频 01:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/07.jpg)
[![演示视频 01:49](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/08.jpg)

[![演示视频 02:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/09.jpg)
[![演示视频 02:32](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-114/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-114」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
