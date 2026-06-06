# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概览

苍穹外卖（Sky Take-Out）— 一个外卖管理系统，后端使用 Spring Boot，管理端前端使用 Vue 2 + TypeScript。

---

## 后端：`backend/sky-take-out/`

Maven 多模块项目。**Java 8+，Spring Boot 2.7.3**，MySQL + MyBatis，Redis 缓存。

### 构建与运行

```bash
# 构建所有模块
cd backend/sky-take-out
mvn clean package -DskipTests

# 运行（dev 环境，端口 8080）
cd sky-server
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

数据库配置在 `sky-server/src/main/resources/application-dev.yml`。默认：`localhost:3306/sky_take_out`，用户名 `root`，密码 `root`。

### 模块架构

| 模块 | 职责 |
|---|---|
| **sky-common** | 共享工具类、常量、异常、配置属性、JSON 映射（`JacksonObjectMapper`）、JWT/OSS/微信支付工具 |
| **sky-pojo** | 纯数据对象：实体类（entity）、DTO、VO。不包含业务逻辑。 |
| **sky-server** | 可运行的应用：controller、service、mapper、拦截器、配置、MyBatis XML |

### 分层模式（sky-server）

**Controller → Service → Mapper**，通过 `@Autowired` 注入依赖。

- **Controller** 位于 `com.sky.controller.admin`（管理端）。接口路径为 `/admin/**`。
- **Service** 接口定义在 `com.sky.service`，实现在 `com.sky.service.impl`。
- **Mapper** 是 MyBatis 接口，位于 `com.sky.mapper`，使用 `@Mapper` 注解。简单查询用注解方式写在接口方法上；复杂查询写在 `resources/mapper/*.xml` 中。

### 核心约定

- **统一返回结果**：所有 Controller 返回 `Result<T>`（code=1 成功，code=0 失败）。定义在 `sky-common` 中。
- **分页**：使用 `sky-common` 中的 `PageResult<T>` + PageHelper 插件。分页查询接口接收 `*PageQueryDTO`，返回 `PageResult`。
- **JWT 认证**：`JwtTokenAdminInterceptor` 拦截所有 `/admin/**` 请求（`/admin/employee/login` 除外）。Token 通过 `token` 请求头传递。Token 配置通过 `application.yml` 中的 `sky.jwt.*` 设置。
- **异常处理**：业务异常继承 `BaseException`。`GlobalExceptionHandler`（`@RestControllerAdvice`）捕获异常并返回 `Result.error(msg)`。
- **ThreadLocal 上下文**：`BaseContext` 通过 `ThreadLocal<Long>` 保存当前用户 ID。
- **日期格式**：JSON 序列化使用 `JacksonObjectMapper`，`LocalDateTime` 格式为 `yyyy-MM-dd HH:mm`。
- **API 文档**：Knife4j（Swagger）访问路径为 `/doc.html`。Docket 扫描 `com.sky.controller` 包。

### 核心依赖

MyBatis + Druid（数据库）、Redis（缓存）、Knife4j（API 文档）、jjwt 0.9.1（认证）、阿里云 OSS（文件上传）、微信支付 SDK、Apache POI（Excel 导出）、WebSocket、PageHelper

---

## 前端：`frontend/project-sky-admin-vue-ts/`

Vue 2.6 + TypeScript 3.6，Vue CLI 3，Element UI，ECharts 5。

### 构建与运行

```bash
cd frontend/project-sky-admin-vue-ts
npm install

# 开发服务器（端口 8888，/api 代理到 localhost:8080）
npm run serve

# 代码检查
npm run lint

# 单元测试（Jest）
npm run test:unit

# 生产构建
npm run build
```

### 架构

- **`src/api/`** — 基于 Axios 的 API 模块，按业务域划分文件（`employee.ts`、`dish.ts`、`order.ts`、`setMeal.ts`、`category.ts`、`charts.ts`、`users.ts`、`inform.ts`）。每个文件导出调用 `src/utils/request.ts` 中 `request()` 的函数。
- **`src/utils/request.ts`** — Axios 实例，base URL 来自环境变量 `VUE_APP_BASE_API`。请求拦截器从 Vuex store 中获取 JWT `token` 并附加到请求头。响应拦截器处理 401 → 跳转 `/login`。
- **`src/store/`** — Vuex，使用 `vuex-module-decorators`。两个模块：`app`（侧边栏、设备类型）和 `user`（token、用户信息、登录/登出操作）。
- **`src/router.ts`** — 所有 `/` 下的路由均在 `Layout`（侧边栏 + 导航栏）中渲染。路由组件懒加载。`meta.notNeedAuth: true` 跳过 `/login` 和 `/404` 的认证检查。
- **`src/permission.ts`** — 导航守卫：检查 cookie 中的 `token`；受保护路由缺少 token 时跳转 `/login`。使用 NProgress 进度条。
- **`src/views/`** — 页面组件：`login`（登录）、`dashboard`（工作台）、`statistics`（数据统计）、`orderDetails`（订单管理）、`dish`（菜品管理）、`setmeal`（套餐管理）、`category`（分类管理）、`employee`（员工管理）、`inform`（通知管理）、`chart`（图表）、`404`。

### 核心约定

- **`@/` 别名**映射到 `src/`（在 `tsconfig.json` paths 和 webpack 中配置）。
- **SCSS 变量**：`src/styles/_variables.scss` 和 `_mixins.scss` 通过 `style-resources-loader` 自动注入到每个组件中。
- **图标**：基于 SVG，使用 `vue-svgicon`。图标组件位于 `src/icons/components/`。
- **Vue Class Component** 风格：组件使用 `vue-property-decorator`（`@Component`、`@Prop` 等）。
- **API 响应格式**：后端返回 `{ code: 1, msg, data }`。前端判断 `code === 1` 表示成功。

### 环境变量

- `.env.development`：`VUE_APP_BASE_API=/api`，`VUE_APP_URL=http://localhost:8080/admin`
- `.env.production`：`VUE_APP_BASE_API=/api`，`VUE_APP_URL=''`（同源部署）

开发服务器将 `/api` 请求代理到 `VUE_APP_URL`，并去掉 `/api` 前缀。
