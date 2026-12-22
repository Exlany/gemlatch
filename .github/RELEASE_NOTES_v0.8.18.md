# GemLatch v0.8.18

- Delegated agents can describe what they are waiting for and what they will do next. GemLatch keeps that context with the original task ID, including across a gateway restart.
- GemLatch detects Cargo build-lock waits and gives tasks with verified activity more time, up to a fixed limit.
- A build check deferred by a Cargo lock can be resumed on the original task without sending the task again.

Verify your download against `SHA256SUMS.txt` before installing.
