# GemLatch v0.8.13

- Use `delegate --isolate --commit-title "fix(ui): 修复列表滚动"` to deliver a verified commit. The report returns its SHA, and the gateway keeps it reachable under `refs/gemlatch/deliveries/<task-id>`. Batch tasks can set `commit_title`.
- Preserve full patches even when they exceed the console preview budget.
- Recover expired leases after interrupted worktree cleanup. Keep remaining files and the saved delivery when cleanup cannot safely finish.
