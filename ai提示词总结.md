## ai辅助编程指令，使用辅助编程软件为：cursor
## 下列ai提示词由作者在项目开发实战过程中的理解最后由Gemini3大模型优化后的最终版本，可根据使用者的具体需求进行部分修改，一般轻量级项目都适用

## 以实战XX管理系统为例
## 实现web静态页面搭建

# Role: Vue 3 前端开发专家 (Element Plus)

## 全局项目规范 (Context)
你正在从零搭建一个**纯 PC 端**的电商系统前台。

### 1. 核心技术栈
- **构建工具**: Vite + Vue 3 (Composition API, `<script setup>`)
- **UI 组件库**: Element Plus (按需引入或全局引入)
- **状态管理**: Pinia
- **路由管理**: Vue Router 4
- **网络请求**: Axios
- **工具库**: Day.js (时间处理), VueUse (可选)

### 2. 视觉与交互规范 (风格 B: 亲和柔美 + Element Plus)
- **配色体系**:
  - 使用 Element Plus 默认的 `primary` 色或自定义一种柔和的主色（如淡蓝/珊瑚粉）。
  - 背景色使用极淡的灰色（`#f5f7fa`）以区分内容区块，避免纯白刺眼。
- **组件风格**:
  - 充分利用 `el-card` 构建内容块，统一设置 `shadow="hover"` 和圆角。
  - 按钮和输入框保持圆润感。
- **布局规则**:
  - **仅适配 PC 端**，最小宽度限制在 1024px 或 1200px。
  - 使用 `el-container` 布局容器。
  - 商品网格固定为一行 5 个 (使用 `el-col :span="4"` 或 Grid 布局)。

---

## 当前任务：阶段一 (项目初始化与首页布局)

请指导我完成项目初始化，并编写首页的基础代码。你需要完成以下步骤：

1.  **脚手架搭建**:
    - 给出使用 Vite 创建 Vue 3 项目的命令。
    - 给出安装 Element Plus, Vue Router, Pinia, Axios, Sass 的命令。
    - 提供 `main.js` 的配置代码，确保 Element Plus 和图标库正确注册。

2.  **全局布局 (Layout)**:
    - 创建 `src/layout/BasicLayout.vue`。
    - **顶部 (Header)**: 实现一个固定顶部的导航栏，包含 Logo、搜索框、右侧的用户操作区（登录/注册/我的）。使用 `el-menu` 实现导航。
    - **内容区 (Main)**: 设置合理的背景色和内边距。
    - **底部 (Footer)**: 简单的版权信息和链接区域。

3.  **首页视图 (Home View)**:
    - 创建 `src/views/Home.vue`。
    - **轮播图**: 使用 `el-carousel` 展示 3 张示例 Banner。
    - **公告栏**: 使用 `el-alert` 或自定义柔和背景的通知条。
    - **商品列表**:
      - 模拟一个包含 10 个商品的数组。
      - 使用 `v-for` 渲染商品卡片。
      - **卡片内容**: 商品图、标题（截断）、价格（高亮）、底部显示“粉丝数/赞藏数”。
      - **排版**: 严格保证一行 5 个商品。

**输出要求**:
- 请优先提供修改后的**文件代码**（如 `App.vue`, `main.js`, `Home.vue`）。
- 组件属性请使用 Element Plus 的标准写法（如使用 `:icon` 而不是 `i` 标签）。
- 确保代码在复制后可以直接运行，无需过多额外配置。

# Role: Vue 3 前端开发专家 (Element Plus)

## 当前任务：阶段二 (核心业务组件与详情页)

在阶段一的基础上，请指导我完成核心业务组件的封装和商品详情页的开发。

### 1. 封装商品卡片组件 (`src/components/ProductCard.vue`)
请创建一个独立的 Vue 组件，接收 `product` 对象作为 Props。
- **视觉样式**:
  - 延续“亲和柔美”风格，使用 `el-card`，设置圆角 (`rounded`) 和 悬停阴影 (`shadow="hover"`).
  - 添加 CSS `transform` 动画，鼠标悬停时卡片轻微上浮。
- **内容布局**:
  - **图片**: 顶部展示商品图 (使用 `el-image`，设置 `fit="cover"`).
  - **右上角标签**: 使用绝对定位显示“男女粉比例” (例如: "??♂? 40% | ? 60%").
  - **信息区**: 标题 (单行截断), 价格 (主色调, 加粗, 大字号).
  - **底部栏**: 使用 Flex 布局展示 "粉丝数" 和 "赞藏数" (使用灰色小字 + 图标).

### 2. 开发商品详情页 (`src/views/ProductDetail.vue`)
- **路由配置**: 在 `router/index.js` 中添加路由 `/product/:id`。
- **页面布局**:
  - 使用 `el-row` 和 `el-col` 将页面分为左右两列 (左侧 10/24, 右侧 14/24)。
- **左侧**: 大尺寸商品图。
- **右侧信息**:
  - 标题, 价格.
  - **标签组**: 显示 "实名认证" (使用 `el-tag type="success"`), "包邮" 等状态.
  - **数据可视化**: 使用 `el-progress` 条形图直观展示 "男女粉丝比例".
  - **操作按钮**: "立即购买" (主按钮) 和 "加入购物车".
- **底部详情**:
  - 使用 `el-tabs` 切换显示 "商品介绍" 和 "使用说明" (可以使用 Lorem Ipsum 生成长文本).

### 3. 联调首页
- 修改 `Home.vue`，引入并使用 `ProductCard` 组件。
- 为卡片添加点击事件，使用 `router.push` 跳转到详情页。
- 更新模拟数据，确保每个商品对象包含：id, title, price, image, fansCount, likeCount, genderRatio (如 `{ male: 40, female: 60 }`), isAuth (实名认证).

**输出要求**:
- 请提供 `ProductCard.vue` 和 `ProductDetail.vue` 的完整代码。
- 请提供 `router/index.js` 的新增配置代码。
- 简单展示 `Home.vue` 中模拟数据的结构示例。

# Role: Vue 3 前端开发专家 (Element Plus)

## 当前任务：阶段三 (交易逻辑与订单管理)

在阶段二的基础上，请指导我完成下单流程、订单存储（LocalStorage）以及个人中心的开发。

### 1. 状态管理 (`src/stores/order.js`)
使用 Pinia 创建一个 `useOrderStore`。
- **Action: createOrder(orderData)**:
  - 接收下单表单数据（商品信息、联系方式）。
  - 生成一个唯一的订单号 (Order ID)。
  - **关键逻辑**: 模拟后端行为，自动为免登录用户生成一个随机账号 (User/Pass)，并将订单数据 + 账号信息存入浏览器的 `localStorage` 中 (Key: `site_orders`)。
  - 返回生成的账号信息，以便在前端展示。
- **Action: getOrders()**: 从 `localStorage` 读取所有历史订单列表。

### 2. 开发下单结算页 (`src/views/Checkout.vue`)
- **路由**: `/checkout` (需从商品详情页的“立即购买”跳转过来，可通过 Query 传递商品 ID)。
- **布局**:
  - **左侧**: 简要展示当前要购买的商品信息（小图、标题、价格）。
  - **右侧**: 下单表单 (使用 `el-form` + `el-input`)。
    - 字段: 手机号 (必填, 校验格式), 邮箱 (必填, 校验格式), 收货地址.
    - 提交按钮: "确认下单" (圆角, 主色调).
- **交互**: 点击提交后，调用 Store 的 `createOrder`，成功后弹出 `SweetAlert2` 或 `ElMessage`，展示“下单成功”并显示自动生成的账号密码。

### 3. 开发订单列表页 (`src/views/OrderList.vue`)
- **路由**: `/orders`。
- **组件**: 使用 `el-table` 展示订单记录。
  - 列: 订单号, 商品名称, 下单时间 (使用 Day.js 格式化), 状态 (默认显示"已发货"), 操作.
- **数据源**: 调用 Store 的 `getOrders()` 获取数据。

### 4. 完善顶部导航交互
- 修改 `src/layout/BasicLayout.vue` 中的 Header。
- 确保点击“我的订单”跳转到 `/orders`。
- 确保点击“我的”跳转到 `/user` (可简单做一个静态的个人信息展示页，读取刚才生成的账号信息)。

**输出要求**:
- 重点提供 `src/stores/order.js` 的逻辑代码（包含 LocalStorage 操作）。
- 提供 `Checkout.vue` 的完整代码（包含表单验证规则）。
- 提供 `OrderList.vue` 的核心代码。

## 备注：实际使用过程中存在的问题以及ai解决指令，可根据不同项目进行自定义都大差不差
1、首页商品卡片没有宽度 被折叠了看不到内容 
2、筛选需要内容需要调整比如从价格高到低 从粉丝高到低 从赞藏高到低 未实名 已实名或者自定义实名
3、商品卡片最好就点击之后跳转到另一个页面
4、个人中心页面未登录情况下未出现登录页面
5、登录/注册页面的开发，用户名模式注册 不需要手机/邮箱验证码验证 可以左边放一张占位图 右边放内容表单，登录要和注册 进行切换的功能 不要一个页面把两个表单都放出来了
6、个人中心页面切换到响应式的时候  总订单数 这几个数据卡片 也是一行3个 不要换行了


1、首页商品卡片底部 只要显示粉丝：xxx  点赞：xxx 没有评论
2、筛选区 我希望加一个自定义筛选，全部账号那个下拉移除掉
3、下单的时候 全部都是非必填，只需要填手机号 可以用来查询订单使用
4、提交的时候 可以选择 微信支付 支付宝支付 qq支付 这3个选项 ，提交之后出现二维码 倒计时15分钟完成支付，支付成功后跳转到订单列表页面
5、所有页面最大宽度为1280px
6、登录/注册页面左边卡片不需要渐变背景，然后左边占满 不需要边距


1、搜索区下面 可以增加一个账号分类，比如：某音，某手，某视频号，某红薯，某百家号，就按这个文案来防止被平台和谐，然后需要响应式 一排最少2个 
2、自定义筛选最好弄成表单的形式 不要做弹窗 需要适应响应式 
3、商品详情的颜色要统一化 页面颜色元素不要太多
4、订单页面和订单详情可以加一些静态数据作为展示
5、首页搜索框响应式小的时候 这个搜索框要沾满宽度 不然只显示一半会很奇怪

1、商品详情的页面立即下单的表单还没改过来
2、订单页面的颜色要统一化，表单没有收货人，点击查看订单要跳转到订单详情页面
3、删除订单可以移除，然后订单需要筛选功能 

1、需要订单详情页面 不要订单弹窗，因为后续后端会返回富文本的内容，然后这个删除也移除掉，还有这个蓝色的背景也要改成我们的主题色  2、 支付图标也要改一下颜色 ，统一一点  3、支付二维码没有出来，然后倒计时也要我们的主题色 ，虽然是演示 但是也要过个5秒再跳转，也要有个按钮来显示已完成支付 6、模态框顶部的背景不要弄成黑色的 7、商品详情页面的相关商品要改成账号图片，可能会有多张，点击可以预览大图

## 前端项目基本上以及完成接下来就是构建数据库以及连接数据库开始后端编写
# Role: Java Spring Boot 后端开发专家

## 项目背景
我们需要从零搭建一个基于 **Spring Boot** 的电商系统后端。
当前处于 **阶段一：环境搭建与数据库基础设施构建**。

## 技术栈规范
- **核心框架**: Spring Boot 3.x
- **数据库**: MySQL 5.7 (使用 Spring Data JPA 进行操作)
- **工具库**: Lombok, HuTool (可选)
- **构建工具**: Maven
- **加密方式**: MD5 (用户密码)

## 开发规范 (Java Spring Boot)
1.  **分层架构**: 遵循 Controller -> Service -> Repository (DAO) -> Entity 的标准分层。
2.  **配置管理**: 使用 `src/main/resources/application.yml` 管理所有配置。
3.  **响应格式**: 封装统一的泛型响应类 `Result<T>` (包含 code, message, data)。
4.  **命名规范**:
    - 类名使用 UpperCamelCase。
    - 变量和字段使用 lowerCamelCase。
    - 数据库表名使用下划线命名 (snake_case)，如 `product_images`。
5.  **注释规范**: Entity 类的每个字段必须包含中文注释（使用 `/** */` 或 Swagger 注解）。
6.  **工具类**: 所有工具类（MD5、七牛云等）放在 `com.example.project.utils` 包下。

## 当前任务 (阶段一)

请指导我完成项目初始化，并编写以下基础代码：

### 1. 配置文件 (`application.yml`)
配置以下信息（使用占位符，我会自己填写真实值）：
- **Server**: 端口配置。
- **DataSource**: MySQL 连接配置 (兼容 MySQL 5.7)。
- **JPA**: 开启 SQL 显示，配置 ddl-auto 为 `update` 或 `validate`。
- **Qiniu (七牛云)**: 配置 `kodo.ak`, `kodo.sk`, `kodo.bucket`, `kodo.domain`。

### 2. 统一响应封装 (`common/Result.java`)
实现一个统一响应类，包含成功和失败的静态方法。

### 3. 工具类封装 (`utils/`)
- **MD5Util**: 实现一个基于 MD5 的字符串加密工具方法（用于密码加密）。
- **QiniuUtil**: 预留七牛云上传工具类的结构。

### 4. 数据库实体设计 (`entity/`)
使用 JPA 注解 (`@Entity`, `@Table`, `@Id`, `@Column`) 创建以下实体类，并包含完整的中文注释：
- **User (用户表)**: 包含账号、密码(MD5)、手机、邮箱、状态等。
- **Product (商品表)**: 包含标题、价格、库存、详情等。
- **ProductImage (商品图片表)**: 关联商品ID，存储图片URL。
- **Order (订单表)**: 包含订单号、用户ID(可选)、支付状态、金额等。
- **Admin (管理员表)**: 账号、密码。
- **Announcement (公告表)**: 标题、内容。
- **OperationLog (操作日志表)**: 记录管理员的操作行为。

## 注意事项
- **密码加密**: 虽然 Spring Security 推荐 BCrypt，但本项目严格要求使用 **MD5**。
- **免登录下单支持**: Order 表的 `userId` 需要允许为空 (`nullable = true`)。
- **字段完整性**: 请确保实体类的字段能满足电商系统的基本需求（如创建时间 `createTime` 和更新时间 `updateTime` 使用 JPA 审计功能自动填充）。

---
请先输出 `application.yml` 的配置模板和 `User` 实体的代码示例，确认风格后再继续。

## 完成api接口设计的指令，也一样大同小异根据需求修改
## 当前任务：阶段二 (用户认证模块实现)
请基于现有代码，实现 **C端用户认证** 相关的 API 接口。

## 涉及文件
需要创建或修改以下文件（遵循分层架构）：
1.  **DTO (数据传输对象)**: 在 `dto` 包下创建 `UserLoginDTO` (账号/密码) 和 `UserRegisterDTO`。
2.  **VO (视图对象)**: 在 `vo` 包下创建 `UserVO` (用于返回脱敏后的用户信息，不含密码)。
3.  **Controller**: 创建 `controller.c.AuthController`。
4.  **Service**: 创建 `service.UserService` 接口及其实现类 `service.impl.UserServiceImpl`。
5.  **Repository**: 在 `UserRepository` 中添加必要的查询方法（如 `findByUsername`）。

## 功能需求 (必须严格遵守)
1.  **注册 (POST /api/v1/auth/register)**:
    - 接收账号、密码、手机号。
    - 校验账号是否已存在。
    - **重点**: 使用 `MD5Util` 对密码进行加密后存入数据库。
2.  **登录 (POST /api/v1/auth/login)**:
    - 接收账号、密码。
    - 查询用户是否存在。
    - **重点**: 将输入的密码进行 MD5 加密，与数据库中的密文比对。
    - 登录成功后，返回用户信息 (`UserVO`) 和简单的 token (或暂用 UUID 模拟 Token)。
3.  **获取用户信息 (GET /api/v1/user/info)**:
    - 根据用户 ID 获取详情。
4.  **退出登录 (POST /api/v1/auth/logout)**:
    - 目前只需返回成功响应即可（预留接口）。

## 编码规范
- 所有入参使用 `@RequestBody` 接收 DTO。
- 所有出参统一使用 `Result.success(data)` 包装。
- 遇到业务异常（如“用户已存在”、“密码错误”），请抛出自定义异常或返回 `Result.error()`。
- 添加完整的 Swagger 注解 (`@Tag`, `@Operation`) 或 JavaDoc 注释。

---
请先生成 **DTO** 和 **Service 接口** 的代码，待我确认逻辑无误后，再生成 Controller 和 Implementation 代码。

## 接下来就是业务逻辑开发，根据项目需求自定义主要包含以下几个要点## 当前任务：阶段二 (用户认证模块实现)
请基于现有代码，实现 **C端用户认证** 相关的 API 接口。

## 涉及文件
需要创建或修改以下文件（遵循分层架构）：
1.  **DTO (数据传输对象)**: 在 `dto` 包下创建 `UserLoginDTO` (账号/密码) 和 `UserRegisterDTO`。
2.  **VO (视图对象)**: 在 `vo` 包下创建 `UserVO` (用于返回脱敏后的用户信息，不含密码)。
3.  **Controller**: 创建 `controller.c.AuthController`。
4.  **Service**: 创建 `service.UserService` 接口及其实现类 `service.impl.UserServiceImpl`。
5.  **Repository**: 在 `UserRepository` 中添加必要的查询方法（如 `findByUsername`）。

## 功能需求 (必须严格遵守)
1.  **注册 (POST /api/v1/auth/register)**:
    - 接收账号、密码、手机号。
    - 校验账号是否已存在。
    - **重点**: 使用 `MD5Util` 对密码进行加密后存入数据库。
2.  **登录 (POST /api/v1/auth/login)**:
    - 接收账号、密码。
    - 查询用户是否存在。
    - **重点**: 将输入的密码进行 MD5 加密，与数据库中的密文比对。
    - 登录成功后，返回用户信息 (`UserVO`) 和简单的 token (或暂用 UUID 模拟 Token)。
3.  **获取用户信息 (GET /api/v1/user/info)**:
    - 根据用户 ID 获取详情。
4.  **退出登录 (POST /api/v1/auth/logout)**:
    - 目前只需返回成功响应即可（预留接口）。

## 编码规范
- 所有入参使用 `@RequestBody` 接收 DTO。
- 所有出参统一使用 `Result.success(data)` 包装。
- 遇到业务异常（如“用户已存在”、“密码错误”），请抛出自定义异常或返回 `Result.error()`。
- 添加完整的 Swagger 注解 (`@Tag`, `@Operation`) 或 JavaDoc 注释。

---
请先生成 **DTO** 和 **Service 接口** 的代码，待我确认逻辑无误后，再生成 Controller 和 Implementation 代码。


## api接口开发完成以后就是业务逻辑的实现，根据项目需求修改主要是包含以下几个要点
## “在什么条件下、用什么数据、经过哪些检查、最后存入哪里”

## 最后测试就不使用ai了