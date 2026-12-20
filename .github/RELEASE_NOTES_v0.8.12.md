# GemLatch v0.8.12

## 简体中文

- GemLatch 可在同一 ego 空间仍有其他任务运行时，只读核对已关闭的原目标并释放旧槽。定时复核默认每 15 秒运行，新任务满槽时也会先对账。仍开着的任务页继续占用槽位。
- 新开的只读 `recon` 和 `review` 默认允许并发补位。需要独占可用 `--serial`。并发写入需要 `--isolate`。
- 可用 `gemlatch ego-release --slot <task-id>` 只读复核指定任务的槽位。

## English

- GemLatch can reconcile a closed tab while other jobs still use the same ego space. Slot review runs every 15 seconds and before rejecting a new task at capacity. Tabs that are still open keep their slots.
- New read-only `recon` and `review` tasks use parallel admission by default. Use `--serial` for an exclusive lease. Concurrent writes require `--isolate`.
- Use `gemlatch ego-release --slot <task-id>` to reconcile a single task slot without operating on any tab.
