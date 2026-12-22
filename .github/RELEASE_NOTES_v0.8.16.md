# GemLatch v0.8.16

- **Recover missing receipts.** GemLatch saves the Gemini Web reply with its task when a formal receipt is missing. Use `gemlatch task recover-receipt <task-id>` to locate the saved reply. Its status still identifies the missing receipt.
- **Close finished tabs safely.** GemLatch records the conversation binding early and rechecks the exact task before reclaiming its tab or slot. Chat history is kept by default.
- **Run concurrent tasks more reliably.** Fixed-tab follow-ups use concurrent leases. On Windows, detached workers can outlive a short-lived launcher when the system permits it. The gateway identifies a worker exit before Send separately from a task timeout.
- **See what happened.** Task listings, quota observations, and Gemini Web and Windows notification signals provide more context during dispatch and completion.

## Downloads

Choose the archive for Windows x86-64, Linux x86-64, or macOS Apple Silicon. Verify it against `SHA256SUMS.txt` before installing.
