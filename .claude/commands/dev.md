---
description: Start the dev server in the background and verify it's listening on :3000
allowed-tools: Bash(npm run dev:daemon), Bash(lsof:*), Bash(tail:*), Bash(sleep:*), Bash(pgrep:*)
---

Start the UIGen dev server if it isn't already running, then confirm it's up.

1. Check whether anything is already listening on port 3000 (`lsof -i :3000`). If it is, report that the server is already running and stop.
2. Otherwise run `npm run dev:daemon` (backgrounds Next.js + Turbopack, logs to `logs.txt`).
3. Poll up to ~20s for port 3000 to start listening, then `tail` the last ~20 lines of `logs.txt`.
4. Report whether the server is ready at http://localhost:3000 and surface any errors from the log.
