# 配置说明

所有配置均通过 **`config/` 目录下的配置文件**管理，不使用环境变量（环境变量仅测试用，见文末）。

> **配置示例**：仓库 `example-config/` 目录提供全部配置文件的完整示例（含字段说明与默认值），可直接：
> ```batch
> copy example-config\* config\
> ```
> `config/` 已在 `.gitignore` 中忽略，不会提交密钥到仓库。

## `config/ai.txt` — AI 代码安全审查 / AI 能力

```
AI_ENABLED=false
URL=http://localhost:11434/api/chat
MODEL=qwen3:1.7b
KEY=
CODE_LENGTH_LIMIT=131072
```

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `AI_ENABLED` | `false` | 是否启用 AI 代码审查 |
| `URL` | `http://localhost:11434/api/chat` | AI 服务 API 地址（Ollama 或任意 OpenAI 兼容接口） |
| `MODEL` | `qwen3:1.7b` | 审查模型名称 |
| `KEY` | 空 | AI 服务 API Key（可选，用于需要认证的服务） |
| `CODE_LENGTH_LIMIT` | `131072` | 源代码最大字符数（128KB） |

## `config/email.txt` — 邮件发送

```
EMAIL_ENABLED=false
RESEND_API_KEY=
EMAIL_FROM=onboarding@resend.dev
```

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `EMAIL_ENABLED` | `false` | 是否启用邮箱功能（注册验证、密码找回） |
| `RESEND_API_KEY` | 空 | Resend API Key |
| `EMAIL_FROM` | `onboarding@resend.dev` | 发件人地址 |

## `config/cors.txt` — 跨域访问

```
CORS_RESTRICTED=true
```

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `CORS_RESTRICTED` | `true` | `true`：仅允许白名单源携带凭据访问 API；`false`：放开限制（反射任意 Origin），供 `@[url](URL)` 内嵌的外部网页跨源调用 OJ API。放开后凭据仍受 SameSite=strict Cookie + localStorage Token 双重保护。**设为 `false` 时启动日志会 WARN** |

## `config/register.txt` — 注册开关

```
REGISTER_ENABLED=true
```

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `REGISTER_ENABLED` | `true` | `true`：开放访客自行注册；`false`：仅超级管理员创建账号 |

也可在管理面板（仅超管）直接热切换，无需重启。

## 缺失时自动生成/默认的配置

以下文件**无需手动配置**，`config/` 缺失时自动采用默认值：

| 文件 | 行为 |
|------|------|
| `jwt.txt` | 首次启动自动生成强随机密钥 |
| `captcha.txt` | 缺失时默认开启验证码（`CAPTCHA_ENABLED=true`；设为 `false` 关闭） |
| `register.txt` | 缺失时默认开放注册 |
| `judge.txt` | 缺失时按 CPU 核数自动确定 `MAX_THREADS`（判题并发） |

## 核心配置（`backend/config/config.js`）

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `port` | `3000` | 服务器端口 |
| `jwt.accessSecret` | 内置默认值 | Access Token 签名密钥 |
| `jwt.refreshSecret` | 内置默认值 | Refresh Token 签名密钥 |
| `jwt.accessExpiry` | `15m` | Access Token 过期时间 |
| `jwt.refreshExpiry` | `7d` | Refresh Token 过期时间 |
| `database.path` | `../data/NoldOJ.db` | SQLite 数据库路径 |
| `sandbox.tempDir` | 系统临时目录 | 沙箱工作目录 |
| `sandbox.maxOutputSize` | `64KB` | 单次运行最大输出 |
| `rateLimit.submissions` | 10 次/分钟 | 提交频率限制 |
| `rateLimit.ideRun` | 20 次/分钟 | IDE 运行频率限制 |

## 环境变量（仅测试/CI）

生产环境**严禁设置**：

| 环境变量 | 用途 |
|----------|------|
| `NoldOJ_CAPTCHA_DEBUG=1` | 让验证码接口返回 `code` 供黑盒测试自动作答 |
| `NoldOJ_INIT_ADMIN_PASSWORD` | 首次初始化时指定 admin 初始口令（默认随机、仅启动日志显示一次），CI 用 |
| `ADMIN_USER` / `ADMIN_PASS` | 黑盒测试登录凭据覆盖（默认 `admin` / `admin123`） |
| `DB_PATH` | 覆盖数据库路径（测试使用独立库） |

详见 [测试与 CI](https://github.com/dxxjudges/NoldOJ/wiki/Testing-CI)。

## 相关文档

- [安装部署](https://github.com/dxxjudges/NoldOJ/wiki/Installation) · [判题与沙箱](https://github.com/dxxjudges/NoldOJ/wiki/Judge-Sandbox) · [常见问题](https://github.com/dxxjudges/NoldOJ/wiki/FAQ)
