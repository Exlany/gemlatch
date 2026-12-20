# GemLatch v0.8.7

## 简体中文

- GemLatch 在打开新的 ego 任务页前预留槽位。待收尾及待审批页面占用槽位，释放后才能补位。可用网关 `/health` 的 `ego_page_slots` 查看占用。
- 完成后核实原任务、目标和已保存成果再关闭。程序会复用初始空白页，并保留需复查页面的代理归属。
- 续报心跳不再等待其他任务收尾。过期且从未登记的半成品检出保留现场，并从活动租约移出。

## English

- GemLatch reserves an ego page slot before opening a task page. Pages awaiting cleanup or approval keep their slots. The gateway exposes usage as `ego_page_slots` in `/health`.
- Cleanup checks the original task, target, and saved result. GemLatch reuses starter blanks and retains ownership of pages awaiting review.
- Worker heartbeats can renew during other tasks' finalization. An expired lease for an unfinished, unsubmitted checkout can be released while its files and branch are retained for inspection.

