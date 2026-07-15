# @agent-git/cli

Agent-Git 的命令行入口，供终端用户直接调用，也是 `@agent-git/skill` 工作流的运行时入口。

CLI 负责解析命令、格式化终端输出并调用 `@agent-git/core`；它不重复实现 Git 业务逻辑。

## 前置条件

- 已安装 Git、Node.js 和 `npx`。
- workspace 必须是 Git 仓库中的目录，建议使用仓库根目录的绝对路径。
- 命令会直接操作目标仓库，请先阅读本文的[安全说明](#安全说明)。

## 运行方式

无需全局安装，推荐通过 `npx` 使用最新版本：

```bash
npx -y @agent-git/cli@latest <command> [options]
```

如果已经全局安装或作为依赖安装，也可以使用二进制命令：

```bash
agent-git <command> [options]
```

查看帮助：

```bash
npx -y @agent-git/cli@latest --help
```

## 命令概览

```text
agent-git status [--workspace <path>]
agent-git save "message" [--workspace <path>]
agent-git undo [--steps <number>] [--workspace <path>]
agent-git squash "summary" [--preview] [--workspace <path>]
```

| 命令 | 作用 |
| --- | --- |
| `status` | 查看分支、工作区变更、连续 checkpoint 数量和最近提交。 |
| `save` | 把当前已有变更保存为临时 AI Checkpoint。 |
| `undo` | 硬重置回退最近若干提交。 |
| `squash` | 预览或执行连续 checkpoint 与未提交变更的压缩提交。 |

## 通用参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `--workspace <path>`、`-w <path>` | 路径 | 否 | 当前目录 | Git workspace。建议传入仓库根目录的绝对路径。 |
| `--help`、`-h` | 标志 | 否 | — | 显示帮助，不执行 Git 操作。 |

Linux/macOS 路径示例：

```bash
--workspace /home/user/project
```

Windows PowerShell 路径示例：

```powershell
--workspace "D:\files\project"
```

## `status`

查看当前分支、工作区变更、从 `HEAD` 开始连续出现的 AI Checkpoint 数量，以及最近 5 个提交。

### 语法

```bash
agent-git status [--workspace <path>]
```

### 示例

```bash
npx -y @agent-git/cli@latest status --workspace /path/to/repo
```

输出示例：

```text
当前分支：main

有 2 个文件未提交：
   M packages/cli/README.md
  ?? docs/example.md

有 1 个连续 AI Checkpoint 待合并（可执行 agent-git squash 压缩）

最近提交记录：
  1. a1b2c3d [AI Checkpoint] 准备更新文档 (10:30:00)
  2. e4f5a6b feat: 初始化 CLI
```

`status` 是只读操作，不会修改暂存区、工作区或提交历史。

## `save`

把命令执行时已经存在的工作区变更保存为一个临时 checkpoint。提交信息格式为：

```text
[AI Checkpoint] <message> (<本地时间>)
```

### 语法

```bash
agent-git save "<message>" [--workspace <path>]
agent-git save --message "<message>" [--workspace <path>]
```

### 参数

| 参数 | 类型 | 必填 | 默认值 | 约束和说明 |
| --- | --- | --- | --- | --- |
| 位置参数 `message` | 字符串 | 二选一 | 无 | 描述下一阶段准备做什么。多个未加选项的词会用空格连接。 |
| `--message <text>`、`-m <text>` | 字符串 | 二选一 | 无 | 与位置参数作用相同；两者同时出现时本参数优先。 |

message 不能为空。推荐描述“接下来准备做什么”，例如“准备重构订单提交流程”，不要写成最终正式提交信息。

### 实际行为

1. 执行 `git add .`，暂存整个 workspace 中可暂存的变更。
2. 如果没有任何变更，跳过并且不创建空提交。
3. 如果存在变更，创建带 `[AI Checkpoint]` 标记的提交。

因此，`save` 适合在开始下一阶段修改前保护当前已有变更。工作区干净时无需创建 checkpoint。

### 示例

```bash
npx -y @agent-git/cli@latest save --workspace /path/to/repo --message "准备重构订单提交流程"
```

等价的位置参数写法：

```bash
npx -y @agent-git/cli@latest save "准备重构订单提交流程" --workspace /path/to/repo
```

成功输出：

```text
存档成功！记录: [AI Checkpoint] 准备重构订单提交流程 (10:30:00)
```

工作区干净时输出：

```text
工作区无任何变更，跳过本次存档，请先修改代码再存档。
```

## `undo`

将仓库硬重置到最近若干提交之前。

### 语法

```bash
agent-git undo [--steps <number>] [--workspace <path>]
```

### 参数

| 参数 | 类型 | 必填 | 默认值 | 约束和说明 |
| --- | --- | --- | --- | --- |
| `--steps <number>` | 整数 | 否 | `1` | 允许 `1～20`，表示执行 `HEAD~N`。 |

### 实际行为

`undo --steps N` 实际执行：

```bash
git reset --hard HEAD~N
```

这意味着它会：

- 删除最近 N 个本地提交；
- 丢弃暂存区和工作区中的未提交变更；
- 按提交数量回退，而不是只按 checkpoint 数量回退；
- 不验证即将删除的提交是否带有 `[AI Checkpoint]` 标记。

执行前应先使用 `status` 和 `git log` 确认回退范围。

### 示例

```bash
npx -y @agent-git/cli@latest status --workspace /path/to/repo
npx -y @agent-git/cli@latest undo --workspace /path/to/repo --steps 1
```

成功输出：

```text
已回滚 1 步！所有相关修改已撤销。
```

无效值（例如 `0`、`1.5` 或 `21`）会报错并以非零退出码结束。

## `squash`

识别从 `HEAD` 开始连续出现的 AI Checkpoint，并将它们与当前未提交变更合并为一个正式提交。

### 语法

```bash
agent-git squash "<summary>" [--preview] [--workspace <path>]
agent-git squash --summary "<summary>" [--preview] [--workspace <path>]
```

### 参数

| 参数 | 类型 | 必填 | 默认值 | 约束和说明 |
| --- | --- | --- | --- | --- |
| 位置参数 `summary` | 字符串 | 二选一 | 无 | 最终正式提交信息。 |
| `--summary <text>`、`-s <text>` | 字符串 | 二选一 | 无 | 与位置参数作用相同；两者同时出现时本参数优先。 |
| `--preview` | 标志 | 否 | `false` | 展示将被合并的 checkpoint 和文件，不创建正式提交。 |

summary 不能为空。建议使用项目约定的 commit message，例如：

```text
feat: 重构订单提交流程
```

### Checkpoint 识别规则

Agent-Git 从最新提交 `HEAD` 开始向前检查，连续收集提交标题中包含 `[AI Checkpoint]` 的提交。遇到第一个普通提交后立即停止，最多检查 100 个提交。

非连续的旧 checkpoint 不会被本次 squash 纳入。

### 预览

```bash
npx -y @agent-git/cli@latest squash --workspace /path/to/repo --summary "feat: 重构订单提交流程" --preview
```

输出示例：

```text
预览：以下内容将被压缩合并为：
   "feat: 重构订单提交流程"

2 个 AI Checkpoint：
  1. a1b2c3d [AI Checkpoint] 准备补充测试 (11:20:00)
  2. e4f5a6b [AI Checkpoint] 准备重构服务层 (10:30:00)

1 个未提交变更（将一并纳入）：
   M packages/cli/README.md

确认无误后，请执行 agent-git squash --summary "..." 完成合并。
```

预览不会创建正式提交，但当前实现会先执行 `git add .`，因此可能改变暂存区状态。

### 正式执行

确认预览内容后，使用同一个 summary 去掉 `--preview`：

```bash
npx -y @agent-git/cli@latest squash --workspace /path/to/repo --summary "feat: 重构订单提交流程"
```

正式执行时：

1. 暂存当前 workspace 中可暂存的全部变更。
2. 对连续 checkpoint 执行 soft reset。
3. 将 checkpoint 和当前变更创建为一个新提交。

如果既没有连续 checkpoint，也没有未提交变更，命令会跳过。

## 完整工作流示例

假设开始任务时仓库已经有其他未提交变更：

```bash
# 1. 确认当前状态
npx -y @agent-git/cli@latest status --workspace /path/to/repo

# 2. 保存开始任务前已有的变更
npx -y @agent-git/cli@latest save --workspace /path/to/repo --message "准备实现订单导出"

# 3. 修改并验证代码；必要时在下一阶段前再次保存当前成果
npx -y @agent-git/cli@latest save --workspace /path/to/repo --message "准备补充订单导出测试"

# 4. 完成后检查压缩范围
npx -y @agent-git/cli@latest squash --workspace /path/to/repo --summary "feat: 增加订单导出功能" --preview

# 5. 确认后创建正式提交
npx -y @agent-git/cli@latest squash --workspace /path/to/repo --summary "feat: 增加订单导出功能"
```

如果开始时工作区干净，第 2 步会跳过，可以直接修改代码。

## 错误与退出码

- 成功或主动跳过时，进程正常结束。
- 参数缺失、参数无效、workspace 不是 Git 仓库或 Git 命令失败时，错误会写入 stderr，并设置非零退出码。
- 未知命令会返回 `Unknown command`。
- CLI 当前不会自动修复 Git 冲突、身份配置或权限问题，应根据 Git 返回的错误处理。

## 安全说明

- `save`、`squash` 和 `squash --preview` 都可能执行 `git add .`。
- `undo` 是破坏性操作，会丢弃未提交变更。
- `squash` 会改写连续 checkpoint 的本地历史。
- 已推送或共享的提交不建议直接回退或压缩。
- Agent-Git 不区分变更属于用户还是 Agent；workspace 内所有可暂存变更都可能被纳入。

## 与 Skill 和 MCP 的关系

- Skill 安装后会指导 Agent 通过本 CLI 执行工作流。
- MCP Server 是面向支持 MCP tools 客户端的独立入口。
- CLI 和 MCP 都调用 `@agent-git/core`，二者不是主备关系。
- 同一个工作流步骤不要通过 CLI 和 MCP 重复执行。
