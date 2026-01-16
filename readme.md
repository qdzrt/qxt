# 螃蟹系统移动端 Uni‑app — 项目简介

## 项目概述

本项目是螃蟹管理系统移动端，基于 uni-app 框架开发的微信小程序端，通过条件编译能兼容 H5 端，主要用于移动端场景下的供应链业务操作与管理。小程序为"七欣天物料采购"，主要服务于七欣天的物料采购流程，涵盖门店、供应商、配送等各个环节。

目标用户包括：

- 门店端用户：进行订货、收货、订单管理等操作
- 供应商：处理订单、询价、招募、评价等功能
- 配送司机：处理配送订单和历史记录

## 项目主要技术栈与关键点

- 框架：**uni-app**（基于 Vue 风格开发，声明式页面由 [pages.json](file://d:\CZR.SupplyChain\qxt-scs-ui-h5\pages.json) 管理）
- UI：`uv-*` 组件库（位于 [uni_modules/](file://d:\CZR.SupplyChain\qxt-scs-ui-h5\uni_modules/)），以及自定义 `crab-*` 组件集合
- 网络与鉴权：项目使用集中式请求封装（[utils/request.js](file://d:\CZR.SupplyChain\qxt-scs-ui-h5\utils/request.js)），并采用 **AES（对称）+ RSA（非对称）** 混合加密方案保护请求体与传输 AES 密钥
- 加密库：`crypto-js`（AES、MD5 等）与 `jsencrypt`（RSA 加密）
- 第三方集成：钉钉 H5 SDK `dingtalk-jsapi` 用于授权与第三方登录流程
- 开发/构建：HBuilderX / uni-app 构建工具（[manifest.json](file://d:\CZR.SupplyChain\qxt-scs-ui-h5\manifest.json), [package.json](file://d:\CZR.SupplyChain\qxt-scs-ui-h5/package.json)）
- 兼容性与 Promise 化：包含 [uni.promisify.adaptor.js](file://d:\CZR.SupplyChain\qxt-scs-ui-h5\uni.promisify.adaptor.js) 等适配器以便用 Promise 管理 uni API

## 各文件 / 目录主要功能

- `App.vue` — 应用根组件：挂载全局样式、根布局与生命周期钩子（如 onLaunch）。
- `main.js` — 应用入口：注册插件、全局 mixins、路由守卫与全局配置。
- `index.html` — H5 模板（meta、引入 polyfill 等）。
- `manifest.json` — 打包与平台配置（AppId、权限、发布信息）。
- `package.json` — 项目依赖与脚本（NPM 相关）。
- `pages.json` — 页面路由与 `tabBar` 配置（uni-app 的页面入口声明）。
- `main.scss` / `uni.scss` — 全局样式、变量与主题样式。
- `components/` — 公共可复用组件（以 `crab-` 前缀命名，如 `crab-search.vue`、`crab-order-card.vue`）。
- `mixins/` — 复用逻辑（例如 `receipt.js`, `shareMixin.js`）。
- `pages/` — 业务页面，按模块组织（`index/`, `login/`, `scan/`, `supplier/` 等）。
- `store/` — 业务状态管理模块（按功能拆分，如 `order/`, `purchase/`, `supplier-evaluation/`）。
- `utils/` — 工具与核心逻辑：
  - `request.js` — HTTP 封装与鉴权流程（AES+RSA 混合加密、Authorization 管理）。
  - `crypto.js`, `jsencrypt.js` — 加密工具（AES 加密、RSA 加密密钥传输）。
  - 其他辅助工具（`tools.js`, `utils.js`, `downloadFile.js` 等）。
- `uni_modules/` — 第三方或本地 uni 模块（大量 `uv-*` UI 组件与 `mumu-*` 功能模块）。
- `static/` — 静态资源（字体、图标、图片等）。
- `unpackage/` — HBuilderX 构建输出目录（不需手动编辑）。

## Pages 目录结构

```
pages/
├── index/                    # 首页相关页面
│   ├── components/           # 首页组件
│   └── index.vue             # 首页主页面
├── login/                    # 登录相关页面
│   ├── components/           # 登录组件
│   └── index.vue             # 登录页面
├── scan/                     # 扫码相关页面
│   ├── index.vue             # 扫码主页面
│   └── qrcode.vue            # 二维码页面
├── store/                    # 门店相关功能模块
│   ├── e-signature/          # 电子签名功能
│   ├── no-crab/              # 干冻货订单功能
│   ├── order/                # 订单管理功能
│   ├── order-receipt/        # 订单收货功能
│   ├── purchase/             # 订货功能
│   ├── settings/             # 设置功能
│   ├── supplier-evaluation/  # 供应商评价功能
│   └── warn/                 # 预警功能
├── supplier/                 # 供应商相关功能模块
│   ├── inquire/              # 询价功能
│   ├── order/                # 供应商订单管理
│   ├── recruitSupplier/      # 招标功能
│   └── user/                 # 供应商用户中心
└── web-view/                 # Web视图页面
    └── web-view.vue          # 内嵌网页页面
```

## 各页面功能详解

- `pages/index/index.vue` — 主页（基于角色显示三种视图：门店 / 司机 / 供应商），每种视图包含统计面板、常用入口、扫码入口与预警信息；关键子组件位于 `pages/index/components/{store.vue,driver.vue,supplier.vue}`。
- `pages/login/index.vue` — 登录页：支持手机号快捷登录（微信授权/小程序）、账号登录与隐私协议链接（通过 `pages/web-view/web-view.vue` 打开）；包含 `login-account` / `login-wx` 两个子组件。
- `pages/scan/index.vue` & `pages/scan/qrcode.vue` — 扫码页面：分别用于一维码/条码扫码和二维码扫码，扫码结果通过全局事件广播给上层页面（用于收货、装车等流程）。
- `pages/store/order/list.vue` — 门店订单管理：支持一级/二级 Tab（如全部 / 待收货 / 收货中 / 已收货 / 售后）、筛选、上拉/下拉刷新以及订单详情与收货码弹窗。
- `pages/store/purchase/index.vue` — 订货页：物料分类浏览、规格选择、加购（购物车）、购物车下单与未收货校验逻辑。
- `pages/store/order-receipt/*` — 收货模块：包含店内收货表单（`receipt-store-form.vue`）、直配收货（`receipt-direct-form.vue`）和收货详情（`receipt-detail.vue`）。
- `pages/store/settings/index.vue` — 设置页：显示账户信息、修改密码、协议与隐私、问题反馈与退出登录流程。
- `pages/store/warn/*` — 预警/通知：门店端用来展示系统下发的预警消息与公告（可跳转到详细页）。
- `pages/supplier/inquire/*` — 供应商询价：任务邀请、参与/接收邀请、报价与历史项目查看（`index.vue`, `list.vue`, `detail.vue`, `result.vue`）。
- `pages/supplier/order/*` — 供应商订单：汇总面板（仓配/直配）、按状态查看订单列表与订单详情页（含新订单提醒）。
- `pages/supplier/user/user.vue` — 供应商账户页：个人信息、等级/绩效展示以及常用功能入口（资质、合同、投诉等）。
- `pages/web-view/web-view.vue` — 通用 H5 打开页，用于展示外部协议/隐私或其他外链页面，支持设置标题。

## 页面配置说明

### 主包页面 (pages)

| 页面路径          | 页面名称 | 导航栏标题 | 功能说明                       |
| ----------------- | -------- | ---------- | ------------------------------ |
| pages/index/index | 首页     | 首页       | 应用启动页，自定义导航栏样式   |
| pages/login/index | 登录页   | 登录       | 用户登录页面，自定义导航栏样式 |
| pages/scan/index  | 扫码页   | -          | 扫码功能页面                   |
| pages/scan/qrcode | 二维码页 | -          | 二维码功能页面                 |

### 分包页面 (subPackages)

#### 门店端 分包 (pages/store)

| 页面路径                          | 页面名称       | 导航栏标题 | 功能说明                         |
| --------------------------------- | -------------- | ---------- | -------------------------------- |
| purchase/index                    | 订货首页       | 订货       | 订货功能首页                     |
| purchase/detail                   | 订货详情       | 订单详情   | 订货详情页面                     |
| order/list                        | 订单列表       | 订单管理   | 订单管理列表页                   |
| order/advance-order-detail        | 预订单详情     | 订单详情   | 预订单详情页面                   |
| no-crab/list                      | 干冻货订单列表 | 订单管理   | 干冻货订单管理                   |
| no-crab/receipt                   | 干冻货收货     | 收货       | 干冻货收货页面，自定义导航栏样式 |
| order-receipt/receipt-store-form  | 仓配收货表单   | 仓配收货   | 仓配收货表单页面                 |
| order-receipt/receipt-direct-form | 直配收货表单   | 直配收货   | 直配收货表单页面                 |
| order-receipt/receipt-detail      | 收货详情       | 收货详情   | 收货详情页面                     |
| supplier-evaluation/add           | 供应商评价添加 | 供应商评价 | 添加供应商评价                   |
| supplier-evaluation/detail        | 供应商评价详情 | 供应商评价 | 供应商评价详情                   |
| warn/warn                         | 预警页面       | 预警       | 预警功能页面                     |
| settings/index                    | 设置首页       | 设置       | 应用设置页面                     |
| settings/change-pwd               | 修改密码       | 修改密码   | 密码修改页面                     |
| settings/feedback                 | 问题反馈       | 问题反馈   | 问题反馈页面                     |
| e-signature/e-signature           | 电子签名       | 签名       | 电子签名页面，横屏显示           |

#### 供应商端 分包 (pages/supplier)

| 页面路径                      | 页面名称       | 导航栏标题   | 功能说明                           |
| ----------------------------- | -------------- | ------------ | ---------------------------------- |
| order/index                   | 供应商订单总览 | 总览         | 供应商订单总览页面                 |
| order/list                    | 供应商订单列表 | 订单管理     | 供应商订单管理列表，支持下拉刷新   |
| order/detail                  | 供应商订单详情 | 订单详情     | 供应商订单详情页面                 |
| user/user                     | 供应商个人中心 | 个人中心     | 供应商个人中心页面                 |
| recruitSupplier/index         | 招标首页       | 招标首页     | 招标功能首页，自定义导航栏样式     |
| recruitSupplier/biddingDetail | 招标详情       | 招标详情     | 招标详情页面，自定义导航栏样式     |
| recruitSupplier/submitForm    | 招商资质上报   | 招商资质上报 | 招商资质上报表单，自定义导航栏样式 |
| inquire/index                 | 询价首页       | 首页         | 询价功能首页                       |
| inquire/list                  | 询价历史任务   | 历史任务     | 询价历史任务列表                   |
| inquire/detail                | 询价详情       | 详情         | 询价详情页面，支持下拉刷新         |
| inquire/result                | 询价结果       | 详情         | 询价结果页面                       |

#### Web-view 分包 (pages/web-view)

| 页面路径          | 页面名称 | 导航栏标题 | 功能说明               |
| ----------------- | -------- | ---------- | ---------------------- |
| web-view/web-view | 内嵌网页 | -          | 用于加载外部网页的页面 |

## 分包说明

1. **主包 (Main Package)**: 包含应用启动页和基础功能页面
2. **Store 分包**: 面向门店端的功能模块，包括订货、订单管理、收货、评价等功能
3. **Supplier 分包**: 面向供应商的功能模块，包括订单、询价、招标等功能
4. **Web-view 分包**: 用于加载外部网页

## 特殊配置说明

- 应用全局标题为"螃蟹管理系统"
- 主包页面支持预下载功能
- 部分页面使用了自定义导航栏样式
- 部分页面使用了自定义组件，如 crab-receipt 组件
- 支持下拉刷新和上拉加载功能
