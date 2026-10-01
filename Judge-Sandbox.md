# 判题与沙箱

## 判题流程

```
提交代码 → 限流/提交锁检查 → 进入评测队列 → 编译 → 逐测试点运行 → 计分
                ↘ WebSocket 实时推送状态（pending → compiling → running → 结果）
```

- **评测并发**：`config/judge.txt` 缺失时按 CPU 核数自动确定 `MAX_THREADS`。
- **崩溃恢复**：启动时 `recoverInterruptedSubmissions()` 把中断的提交置为系统错误；IDE 残留的 `pending/pending_review/compiling/running` 中间态同步收敛，避免永远显示「运行中」。
- **限流**：提交 10 次/分钟、IDE 运行 20 次/分钟（可调，见 [配置说明](https://github.com/dxxjudges/NoldOJ/wiki/Configuration)）。
- **提交锁**：存在未完成提交时禁止再次提交，超管及特权用户可豁免。

## 沙箱架构

主要支持平台为 **Windows**，两种执行模式：

| 模式 | 条件 | 隔离手段 |
|------|------|---------|
| **安全沙箱模式**（推荐） | `sandbox/sandbox_runner.exe` 存在 | Job Object（内存/CPU/进程树限制）+ 受限令牌 + 低完整性级别（Low IL），文件 IO 题目模式降权写入 |
| **传统回退模式** | 运行器缺失或非 Windows | 直接 spawn 编译产物，仅靠超时 kill 与输出限制兜底 |

- `start.bat` 检测到 `sandbox_runner.exe` 缺失时会自动从 `sandbox/sandbox_runner.cpp` 编译；**回退发生时启动日志会明确 WARN**。
- 沙箱模式下内存峰值由 Job Object 测量；回退模式不测量内存（显示 0KB 即说明发生了回退）。
- Linux（如 CI）总是走传统回退模式；运行命令由语言配置的 `runUnix` 决定。
- Windows 下超时通过 `taskkill /F /T` 异步杀进程树，其他平台用 `SIGKILL`。
- 单次运行最大输出 `64KB`（`sandbox.maxOutputSize`），工作目录为系统临时目录，判题后自动清理。

## 安全基线

- **AI 代码安全审查**（可选）：提交/IDE 运行前经 LLM 审查，含 15 种提示词注入模式检测，异步执行不阻塞响应；恶意代码可自动封禁。
- **代码长度限制**：128KB（`CODE_LENGTH_LIMIT`）。
- **封禁链路**：封禁后 Access Token 与 Refresh Token 全拦截，并支持强制登出时间戳。
- **注册限流**：单 IP 每小时 1 次注册。
- 编译/运行命令与参数经模板替换后**不经 shell** 拆词执行，杜绝参数注入；多文件 C++ 编译走参数数组直传。

## 测试点、子任务与计分

- **测试点**：`.in`/`.out` 成对上传（手传、ZIP、批量接口均可），SPJ 特殊测试脚本在沙箱内执行。
- **子任务（Subtask）**：测试点分组，组间可配置依赖与聚合策略（求和/取最小/取最大）。
- **题目级/组级计分脚本**：自定义评分逻辑。

### 计分脚本语法

- **语句**以 `;` 分隔；**变量**以 `@` 开头（`@total_score`、`@status1`）。
- 运算：算术 `+ - * / %`，位运算与逻辑运算 `and or not xor`，比较 `== != >= <= > <`；条件表达式支持括号。
- 内置函数：`min(a, b)`、`max(a, b)`、`abs(a)`。
- 条件语句：
  ```
  if 条件; then
      语句;
  else
      语句;
  fi
  ```
- **常量**：测试点 `AC`(1)、`WA`(2)、`TLE`(3)、`MLE`(4)；Subtask/整题 `AC`(1)、`UNAC`(2)。
- **传入变量**：`@statusX`、`@scoreX`、`@timeX`、`@memoryX`（X 为测试点/Subtask ID）。
- **需定义变量**：`@total_score`、`@final_status`、`@final_time`、`@final_memory`。

**示例**：

```
if (@status4==AC) and (@status3==AC or @status5==AC); then
    @total_score = 30;
    @final_status = AC;
    @final_time = @time4;
    @final_memory = @memory4;
else
    @total_score = 0;
    @final_status = UNAC;
fi
```

```
@total_score = min(@score1 + @score2, 30);
@final_time = max(@time1, @time2);
```

## 语言配置

默认语言（`backend/database/db.js` 初始化）：

| 语言 | 编译命令 | 运行命令 |
|------|---------|---------|
| C | `gcc -O2 -Wall -o "{exe}" "{src}"` | `"{exe}"` |
| C++ | `g++ -O2 -Wall -std=c++17 -o "{exe}" "{src}"` | `"{exe}"` |
| Python 3 | — | `python "{src}"` |
| Java | `javac "{src}" -d "{workdir}"` | `java -cp "{workdir}" Main` |
| JavaScript | — | `node "{src}"` |

占位符：`{src}` 源文件、`{exe}` 可执行文件（Windows 下自动补 `.exe`）、`{workdir}` 工作目录。**新增/修改语言**：超级管理员在「语言」管理页面填写即可（存数据库、热生效）。

## 相关文档

- [使用指南](https://github.com/dxxjudges/NoldOJ/wiki/User-Guide) · [API 文档](https://github.com/dxxjudges/NoldOJ/wiki/API-Reference) · [测试与 CI](https://github.com/dxxjudges/NoldOJ/wiki/Testing-CI)
