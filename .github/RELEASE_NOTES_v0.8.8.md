# GemLatch v0.8.8

## 简体中文

- 已终结的审批任务在报告落盘、没有在途调用且原页空闲后，由 GemLatch 回收原页和槽位。仍可审批的任务保留原页。
- 收尾只关闭已核对的原标签，不点击审批按钮、不重发任务，也不删除聊天记录。生成中、有草稿、需要验证或由用户接管的页面会保留。

## English

- GemLatch releases the original tab and its slot for terminal approval tasks once the report is saved, there are no calls in flight, and the original tab is safe to close. Active approvals retain their tabs.
- Cleanup closes only the verified original tab. It never clicks approval controls, resends tasks, or deletes conversations. Tabs remain open during generation, verification, and user takeover, or when they contain a draft.
