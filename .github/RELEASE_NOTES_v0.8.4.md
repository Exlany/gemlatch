# GemLatch v0.8.4

## 简体中文

- 创建隔离工作树时，已启动的任务可以继续向网关发送心跳。
- 网关已接受任务但 CLI 无法确认工作进程注册时，CLI 会返回原任务 ID 和已知的投递状态。可以用 `gemlatch task status <task-id>` 查询原单。
- 在 Windows、Linux 和 macOS 上运行完整回归并验证发布包。

## English

- Existing managed workers can renew their leases while concurrent jobs check out isolated Git worktrees.
- When the gateway accepts a task but the CLI cannot confirm worker registration, the CLI returns the original task ID and the last known delivery state. Query that task with `gemlatch task status <task-id>` before retrying.
- The release pipeline runs the complete regression suite and verifies the published archives on Windows, Linux, and macOS.
