---
description: Wipe and re-migrate the local SQLite database
allowed-tools: Bash(npm run db:reset)
---

Run `npm run db:reset` to drop and recreate the SQLite database and re-apply Prisma migrations. Report the result. This deletes all local data (users, projects) — note that in the summary.
