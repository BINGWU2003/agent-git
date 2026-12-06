# @agent-git/mcp

Agent-Git 的 MCP Server 适配包，面向支持 MCP tools 的 Agent 客户端。

它把 `@agent-git/core` 的能力注册为 MCP tools，并将结构化业务结果格式化为文本响应。MCP 层只负责 schema、tool 注册、响应格式化和错误包装，不直接实现 Git 业务逻辑。

Agent-Git Skill（[`skills/agent-git/SKILL.md`](../../skills/agent-git/SKILL.md)）使用 CLI 作为运行时入口，不通过本 MCP Server 执行。

## 前置条件

- 已安装 Git、Node.js 和 `npx`。
- MCP 客户端支持启动 stdio server。
- 调用时能够提供目标 Git 仓库的 workspace 路径，建议使用绝对路径。
- 命令会真实修改目标仓库，请先阅读本文的[安全说明](#安全说明)。

## 启动 Server

直接启动：

```bash
npx -y @agent-git/mcp@latest
```

该进程通过 stdin/stdout 使用 MCP stdio transport，通常由 MCP 客户端负责启动和管理，不需要人工保持交互。

## MCP 客户端配置

如果客户端支持 `mcpServers` 配置，可以使用：

```json
{
  "mcpServers": {
    "agent-git": {
      "command": "npx",
      "args": ["-y", "@agent-git/mcp@latest"]
    }
  }
}
```

如果客户端要求显式声明 transport：

```json
{
  "mcpServers": {
    "agent-git": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@agent-git/mcp@latest"]
    }
  }
}
```

不同客户端的配置文件位置和字段名称可能不同，但启动命令保持一致。

配置完成后，客户端应发现以下 tools：

- `agent-git_status`
- `agent-git_save`
- `agent-git_undo`
- `agent-git_squash`

## 通用参数

所有 tools 都要求传入 `workspacePath`：

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `workspacePath` | string | 是 | Git workspace 路径，建议使用仓库根目录的绝对路径。 |

Linux/macOS 示例：

```json
{
  "workspacePath": "/home/user/project"
}
```

Windows 示例：

```json
{
  "workspacePath": "D:\\files\\project"
}
```

相对路径会相对于 MCP Server 进程的当前目录解析，因此不建议使用。

## `agent-git_status`

查看当前分支、工作区变更、从 `HEAD` 开始连续出现的 AI Checkpoint 数量和最近 5 个提交。

### 参数

| 参数 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `workspacePath` | string | 是 | 无 |

### 调用示例

```json
{
  "workspacePath": "/path/to/repo"
}
```

响应文本示例：

```text
当前分支：main

有 1 个文件未提交：
   M packages/mcp/README.md

有 1 个连续 AI Checkpoint 待合并（可调用 agent-git_squash 压缩）

最近提交记录：
  1. a1b2c3d [AI Checkpoint] 准备更新 MCP 文档 (10:30:00)
```

该 tool 是只读操作。

## `agent-git_save`

将调用时已经存在的 workspace 变更保存为临时 AI Checkpoint。

### 参数

| 参数 | 类型 | 必填 | 默认值 | 约束和说明 |
| --- | --- | --- | --- | --- |
| `workspacePath` | string | 是 | 无 | Git workspace 路径。 |
| `message` | string | 是 | 无 | 不能为空；描述下一阶段准备修改的内容。 |

### 调用示例

```json
{
  "workspacePath": "/path/to/repo",
  "message": "准备重构订单提交流程"
}
```

成功响应示例：

```text
存档成功！记录: [AI Checkpoint] 准备重构订单提交流程 (10:30:00)
```

如果工作区干净，tool 会跳过，不创建空提交。

### 实际行为

`agent-git_save` 会先执行 `git add .`，然后把整个 workspace 中可暂存的已有变更创建为 checkpoint。它不是在干净工作区上创建基线空提交；干净工作区的 `HEAD` 本身就是可恢复基线。

## `agent-git_undo`

硬重置回退最近若干提交。该操作具有破坏性，只应在明确需要丢弃修改时调用。

### 参数

| 参数 | 类型 | 必填 | 默认值 | 约束和说明 |
| --- | --- | --- | --- | --- |
| `workspacePath` | string | 是 | 无 | Git workspace 路径。 |
| `steps` | number | 否 | `1` | 必须是 `1～20` 的整数。 |

### 调用示例

```json
{
  "workspacePath": "/path/to/repo",
  "steps": 1
}
```

响应示例：

```text
已回滚 1 步！所有相关修改已撤销。
```

### 实际行为

`steps: N` 实际执行 `git reset --hard HEAD~N`：

- 删除最近 N 个本地提交；
- 丢弃暂存区和工作区中的未提交变更；
- 按提交数量回退，而不是只按 checkpoint 数量回退；
- 不验证目标提交是否带有 `[AI Checkpoint]` 标记。

调用前建议先使用 `agent-git_status`，必要时再检查原生 `git log`。

## `agent-git_squash`

识别从 `HEAD` 开始连续出现的 AI Checkpoint，并将它们与当前未提交变更合并成一个正式提交。

### 参数

| 参数 | 类型 | 必填 | 默认值 | 约束和说明 |
| --- | --- | --- | --- | --- |
| `workspacePath` | string | 是 | 无 | Git workspace 路径。 |
| `summary` | string | 是 | 无 | 不能为空；作为最终正式提交信息。 |
| `preview` | boolean | 否 | `false` | `true` 只展示合并范围；`false` 正式执行。 |

### 预览调用

```json
{
  "workspacePath": "/path/to/repo",
  "summary": "feat: 重构订单提交流程",
  "preview": true
}
```

预览响应示例：

```text
预览：以下内容将被压缩合并为：
   "feat: 重构订单提交流程"

2 个 AI Checkpoint：
  1. a1b2c3d [AI Checkpoint] 准备补充测试 (11:20:00)
  2. e4f5a6b [AI Checkpoint] 准备重构服务层 (10:30:00)

1 个未提交变更（将一并纳入）：
   M packages/mcp/README.md

确认无误后，请以 preview: false 重新调用 agent-git_squash 执行合并。
```

预览不创建正式提交，但当前实现仍会执行 `git add .`，可能改变暂存区状态。

### 正式调用

检查预览后，保持相同的 `summary` 并传入 `preview: false`：

```json
{
  "workspacePath": "/path/to/repo",
  "summary": "feat: 重构订单提交流程",
  "preview": false
}
```

`preview` 省略时也会正式执行，因此 Agent 工作流应显式先传 `true` 预览。

正式执行时，Agent-Git 会：

1. 执行 `git add .` 暂存当前变更。
2. 收集从 `HEAD` 开始连续出现的 checkpoint，最多检查 100 个提交。
3. 对这些 checkpoint 执行 soft reset。
4. 将 checkpoint 和当前变更创建为一个以 `summary` 命名的新提交。

遇到第一个普通提交后停止识别，历史中更早且不连续的 checkpoint 不会被纳入。如果没有连续 checkpoint 且工作区没有变更，调用会跳过。

## 推荐的 Agent 调用流程

1. 调用 `agent-git_status` 确认当前状态。
2. 当前已有需要保护的变更时，调用 `agent-git_save`。
3. Agent 修改并验证代码。
4. 修改失败且明确需要丢弃时，确认范围后调用 `agent-git_undo`。
5. 任务完成后调用 `agent-git_squash`，传入 `preview: true`。
6. 检查预览内容正确后，以相同 summary 和 `preview: false` 正式执行。

不要让同一个 Agent 同时通过 MCP 和 CLI 重复执行同一步骤。

## 错误处理

所有 tool 调用都会统一捕获错误，并返回 `isError: true` 的 MCP 响应。常见错误包括：

- 缺少 `workspacePath`、`message` 或 `summary`；
- workspace 不是 Git 仓库；
- `steps` 不是 `1～20` 的整数；
- Git 用户身份未配置；
- reset、commit 或其他 Git 命令失败。

错误消息会保留为面向用户的文本，方便 Agent 解释原因和下一步操作。

## 安全说明

- `agent-git_save`、`agent-git_squash` 及其预览都会执行 `git add .`。
- `agent-git_undo` 会丢弃未提交变更，并可能删除普通提交。
- 正式 squash 会改写连续 checkpoint 的本地历史。
- 已推送或与他人共享的提交不建议直接回退或压缩。
- Agent-Git 不区分 workspace 中的变更属于用户还是 Agent。

## 架构边界

- MCP 层只定义 tool schema、注册 tools、格式化响应和包装错误。
- Git 操作全部通过 `@agent-git/core` 完成。
- MCP 层不直接调用 `git` 命令。
- MCP 层不复制 Skill 工作流，也不承担 CLI 命令行交互职责。
