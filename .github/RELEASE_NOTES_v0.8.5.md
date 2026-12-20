# GemLatch v0.8.5

## 简体中文

- 已登记的工作进程可以在其他任务保存报告、收尾时继续报心跳，网关会保留最新心跳时间。
- Git 检出中断且任务从未登记时，网关可把明确过期的租约移出活动列表，并留下检出目录和分支供排查。

## English

- A registered worker can renew its lease while other tasks persist reports and finish. The renewed heartbeat survives a gateway restart.
- When Git leaves an unfinished checkout for a task that was never registered, GemLatch can release its expired lease while retaining the checkout and branch for inspection.
