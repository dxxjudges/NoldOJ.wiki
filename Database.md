# 数据库

## 概览

| 项目 | 说明 |
|------|------|
| 引擎 | **Node.js 内置 `node:sqlite`**（v1.8.0 起，原生同步直写、零 npm 依赖；此前为 `sql.js` WASM） |
| 文件 | `backend/data/NoldOJ.db`（路径由 `backend/config/config.js` 的 `database.path` 决定） |
| 迁移 | 启动时 `initDB()` 自动执行全部 schema 迁移（新增表/列），无需手工改库 |
| 驱动要求 | Node >= 24（`node:sqlite` 为内置模块，**无需** `npm install` 数据库驱动） |

运行后数据库目录会出现 `NoldOJ.db-wal` / `NoldOJ.db-shm` 文件（WAL 模式，崩溃安全、读写更快），**属正常现象，请勿手动删除**。

## 数据目录

```
backend/data/
├── NoldOJ.db          # SQLite 主库（用户/题目/提交/比赛等全部结构化数据）
├── NoldOJ.db-wal      # WAL 日志（勿删）
├── NoldOJ.db-shm      # WAL 共享内存索引（勿删）
└── problems/          # 题目测试数据（.in/.out 等，与库同级便于整体备份）
```

- 上传文件等运行时数据在仓库根 `data/`（自动创建）。
- 首次启动若根目录存在旧的 `problems/` 且 `backend/data/problems/` 不存在，`start.bat` 会自动迁移。

## 首次初始化

- 建库并建全部默认表、语言表，预置 10 个算法标签与成就（**不含示例题目**，题库从空开始）。
- 创建默认管理员 `admin`：**随机初始口令**，仅启动日志 `log/<时间戳>/server.log` 显示一次；测试/CI 可用 `NoldOJ_INIT_ADMIN_PASSWORD` 指定（见 [配置说明](https://github.com/dxxjudges/NoldOJ/wiki/Configuration)）。
- `config/jwt.txt` 缺失时自动生成 JWT 密钥。

## 备份与恢复

**备份**（务必先停服）：

1. 关闭 `start.bat` 窗口（或执行 `stop.bat`）。
2. 整体复制 `backend/data/` 目录（至少包含 `NoldOJ.db*` 与 `problems/`）。

**恢复**：停服后用备份覆盖回 `backend/data/`，再启动。

**单库校验**：

```batch
node scripts\migrate-sqlite.js
```

该脚本会自动备份 `NoldOJ.db` → `NoldOJ.db.backup-<时间戳>`、执行 `PRAGMA integrity_check` 完整性校验、统计全部业务表行数。

## 从 sql.js 迁移（v1.8.0 历史版本升级）

sql.js 导出的文件本身就是标准 SQLite 格式，**旧数据无需转换**，`node:sqlite` 可直接打开、原样保留。

1. **停止服务**（务必先停，避免文件占用）。
2. `git pull`
3. `cd backend && npm install`（无需数据库驱动）
4. （可选但推荐）`node scripts\migrate-sqlite.js` —— 备份 + 完整性校验 + 数据统计
5. `start.bat` —— 启动时自动完成 schema 迁移

回滚：用第 4 步生成的备份覆盖回 `NoldOJ.db` 即可。

## 测试隔离

- 需要数据库的测试**不读写生产库**：自动使用 `%TEMP%\NoldOJ-test\` 下的独立库，测试中断也不留脏数据。
- 可用 `DB_PATH` 环境变量指定其他库路径（见 [测试与 CI](https://github.com/dxxjudges/NoldOJ/wiki/Testing-CI)）。

## 相关文档

- [安装部署](https://github.com/dxxjudges/NoldOJ/wiki/Installation) · [测试与 CI](https://github.com/dxxjudges/NoldOJ/wiki/Testing-CI) · [开发指南](https://github.com/dxxjudges/NoldOJ/wiki/Development)
