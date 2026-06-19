---
description: Run the Vitest suite (optionally a single file or test name via $ARGUMENTS)
argument-hint: "[file path or -t \"test name\"]"
allowed-tools: Bash(npx vitest:*), Bash(npm test)
---

Run the test suite.

- If `$ARGUMENTS` is provided, run a targeted run: `npx vitest run $ARGUMENTS` (e.g. a file path, or `-t "test name"`).
- If `$ARGUMENTS` is empty, run the full suite once with `npx vitest run`.

Summarize pass/fail counts and surface any failing tests with their output.
