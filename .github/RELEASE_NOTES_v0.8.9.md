# GemLatch v0.8.9

## 简体中文

- GemLatch 默认每 15 秒复核任务页槽位，并在槽位已满时先回收确认已关闭的任务页再尝试准入。仍在运行、待审批、生成中或需要续接的原页不会被槽位复核关闭。
- 新开的只读 `recon` 和 `review` 默认允许后续任务并发补位。需要独占时可用 `--serial`。并发写入仍需要 `--isolate`。

## English

- GemLatch reviews task-page slots every 15 seconds and checks for closed pages before rejecting work at capacity. Slot reconciliation keeps live pages available for active work, approvals, generation, or continuation.
- New read-only `recon` and `review` tasks use parallel admission by default. Use `--serial` for an exclusive lease. Concurrent writes still require `--isolate`.
