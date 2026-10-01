# API 文档

NoldOJ 后端提供 REST API，统一前缀 **`/api/v1`**，共 **22 个路由文件、21 组、162 个端点**。

> **完整接口文档**（含每个端点的请求/响应示例与错误码）：
> - [`docs/api/APIuse.md`](https://github.com/dxxjudges/NoldOJ/blob/main/docs/api/APIuse.md)
> - [`docs/api/openapi.yaml`](https://github.com/dxxjudges/NoldOJ/blob/main/docs/api/openapi.yaml)（OpenAPI 3.0）
>
> 本页为模块级总览。

## 认证方式

- **JWT 双令牌**：登录后获得 Access Token（`15m`）与 Refresh Token（`7d`）。
- 请求头：`Authorization: Bearer <access_token>`。
- 过期后调用 `POST /auth/refresh` 换新；登出、封禁、强制登出（`force_logout_at`）都会使令牌失效。
- 登录/注册需先取图形验证码：`GET /auth/captcha` → 提交 `captcha_id` + `captcha_code`（见 [使用指南](https://github.com/dxxjudges/NoldOJ/wiki/User-Guide)）。

### 角色层级

`su`（超级管理员）> `admin`（管理员）> `teacher`（教师）> `user`（用户）

### 错误响应格式

```json
{
  "code": 5,
  "reason": "ERR_UNAUTHORIZED",
  "message": "Invalid username or password."
}
```

`code` 为业务错误码（如 4 参数错误、5 未授权、6 禁止……），`reason` 为稳定机读原因，`message` 为面向用户的说明。

### 安全机制

helmet（CSP 等安全响应头）、CORS 白名单、IP+账号限流、上传伪装检测、提交锁——对应黑盒测试覆盖项见 [测试与 CI](https://github.com/dxxjudges/NoldOJ/wiki/Testing-CI)。

## 模块总览

| 模块 | 前缀 | 主要端点 |
|------|------|---------|
| 认证 | `/auth` | captcha、send-code、verify-code、login、register、refresh、logout、change-password、email-enabled |
| 题目 | `/problems` | 列表/详情 CRUD、测试点增删改、ZIP/文件测试数据、AI 生成测试数据、测试分组、计分脚本、题解、讨论、查重 |
| 标签 | `/tags` | 标签 CRUD、题目标签设置 |
| 提交 | `/submissions` | 列表、详情、提交代码、detail（含每点时间/内存/分组）、diff、rejudge、删除 |
| 在线编程 | `/ide` | languages、run（队列）、run 状态、review（AI 审查）、AI 提示 |
| 用户 | `/users` | 资料、列表、角色、封禁/解封、强制登出、重置密码、Rating、图床限额、sudo-login、创建/删除、注册开关 |
| 语言 | `/languages` | 语言 CRUD（仅超管） |
| 比赛 | `/contests` | CRUD、题目、邀请/加入、参赛者、排行榜、解封榜、公告、虚拟参赛、一键查重、讨论 |
| 文章 | `/articles` | 文章 CRUD |
| 文件 | `/uploads` | 上传/访问/删除（仅教师及以上） |
| 分类 | `/categories` | 分类 CRUD、题目归类 |
| 公告 | `/announcements` | 公告 CRUD |
| 题单 | `/problem-sets` | 题单 CRUD、进度、标记 AC |
| 虚拟比赛 | `/virtual-contests` | 详情、本人排名 |
| 查重 | `/plagiarism` | 任务进度、查重对详情 |
| 成就 | `/achievements` | 成就列表与进度 |
| 数据看板 | `/statistics` | 个人统计数据 |
| 收藏 | `/favorites` | 收藏列表/状态/增删 |
| 讨论 | `/discussions` | 讨论/回复 CRUD、置顶、锁定、官方题解 |
| 统计 | `/stats` | 首页统计 |
| 系统 | （`server.js` 直接定义） | `GET /api/v1/health`、`GET /api/v1/stats`、`GET /api/v1/jobs/:id` |

## 高频接口速查

| 场景 | 方法与路径 |
|------|-----------|
| 登录 | `POST /api/v1/auth/login` |
| 题目列表 | `GET /api/v1/problems` |
| 提交代码 | `POST /api/v1/submissions` |
| 提交详情（每点耗时/内存） | `GET /api/v1/submissions/:id/detail` |
| 重测 | `POST /api/v1/submissions/:id/rejudge` |
| IDE 运行 | `POST /api/v1/ide/run` → `GET /api/v1/ide/run/:id` |
| 健康检查 | `GET /api/v1/health` |

## 自定义计分脚本

语法、常量、传入/需定义变量与示例见 **[判题与沙箱](https://github.com/dxxjudges/NoldOJ/wiki/Judge-Sandbox#计分脚本语法)**。

## 前端页面

页面路径见 `frontend/pages/`（41 个页面，全中文）：题库 `problems.html`、题目 `problem.html?id=X`、提交 `submit.html`、提交详情 `submission.html?id=X`、IDE `ide.html`、比赛 `contest.html?id=X`、管理面板 `admin.html` 等，完整清单见 `APIuse.md` 末尾「前端页面」表。

## 相关文档

- [判题与沙箱](https://github.com/dxxjudges/NoldOJ/wiki/Judge-Sandbox) · [测试与 CI](https://github.com/dxxjudges/NoldOJ/wiki/Testing-CI) · [开发指南](https://github.com/dxxjudges/NoldOJ/wiki/Development)
