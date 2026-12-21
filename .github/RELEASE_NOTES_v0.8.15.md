# GemLatch v0.8.15

- Automatically close the exact task tab after verified delivery, including conversations that show a Gemini approval reply after the original task prompt.
- Keep chat history by default. Use `delegate --new-chat --delete-chat-on-close` to delete the completed task's own conversation before closing its tab.
- Reconcile slow isolated worktree checkouts and distinguish page submission, worker claim, formal task results, and acceptance.
- Resume the original task after manual browser verification and improve concurrent batch refill and recovery.
