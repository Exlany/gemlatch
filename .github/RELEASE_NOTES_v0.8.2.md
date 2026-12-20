# GemLatch v0.8.2

## 简体中文

- 慢回执和一次性工具审批可以续接原任务。审批默认等待调用者确认，也可以按明确授权执行 Allow once。
- 按账号和模型查看额度观测。主动查询时刷新页面。日常任务使用 Helium。
- GemLatch 自动回收符合条件的自建标签，并在重启后继续复查。需要人工操作或续接的标签会保留。外部保存的补丁可以用 `gemlatch task register-patch` 独立复放核验，再进入原标签的清理队列。
- 终态任务的迟到写入会被拒绝。Windows 后台 ego 调用不再弹出终端窗口。

- 修正审批与原会话续验回归中的状态等待，发布门禁会完整执行对应检查。

## English

- Resume original tasks after delayed receipts or one-time tool approval. Approval waits for the caller by default. Explicit authorization can select Allow once.
- Inspect quota observations by account and model. Live checks refresh the page. Helium is available for everyday work.
- GemLatch rechecks eligible tabs it created even after a restart. Tabs that need user action or recovery are kept. Use `gemlatch task register-patch` to verify an externally saved delivery patch before cleanup.
- Late writes from finalized tasks are rejected. Background ego calls on Windows no longer flash a console window.

The English and Chinese READMEs include a quick start and an agent-ready installation, configuration, and upgrade guide.

Release checks wait for the approval receipt and recovered conversation state before verifying acceptance.

Download the archive for your platform and verify it against SHA256SUMS.txt.
