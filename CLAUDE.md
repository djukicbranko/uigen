# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

UIGen is an AI-powered React component generator. A user chats with Claude to generate React components, which render in a live preview. The generated components are **never written to disk** — they live in an in-memory virtual file system that is serialized to the database per project.

## Commands

```bash
npm run setup        # install deps, generate Prisma client, run migrations (run once after clone)
npm run dev          # dev server with Turbopack at http://localhost:3000
npm run dev:daemon   # dev server in background, logs to logs.txt
npm test             # run Vitest suite
npx vitest run src/lib/__tests__/file-system.test.ts   # single test file
npx vitest run -t "test name"                          # single test by name
npm run lint
npm run db:reset     # wipe and re-migrate the SQLite db (prisma migrate reset --force)
```

- Do **not** run `npm audit fix` — dependencies are intentionally pinned to compatible versions; flag issues instead of auto-bumping.
- Prisma client is generated to `src/generated/prisma` (not `node_modules`). Re-run `npx prisma generate` after editing `prisma/schema.prisma`.
- No API key is required for development: with `ANTHROPIC_API_KEY` unset or left as `your-api-key-here`, the app falls back to a mock provider (`MockLanguageModel` in `src/lib/provider.ts`) that returns canned counter/form/card components.

## Architecture

**Stack:** Next.js 15 (App Router) · React 19 · TypeScript · Tailwind v4 · Prisma + SQLite · Vercel AI SDK (`ai`) with `@ai-sdk/anthropic`. Default model is `claude-haiku-4-5`.

**The core idea — virtual file system.** `src/lib/file-system.ts` (`VirtualFileSystem`) is an in-memory tree of files. Nothing touches the real disk. The same class is used on both client and server:
- **Client:** wrapped by `FileSystemProvider` (`src/lib/contexts/file-system-context.tsx`). The chat's tool calls are applied to it via `handleToolCall`, which drives the editor and preview.
- **Server:** the chat route reconstructs a `VirtualFileSystem` from the serialized files the client sends, runs the AI's tool calls against it, and persists the result.

**Chat / generation flow:**
1. `ChatProvider` (`src/lib/contexts/chat-context.tsx`) wraps the AI SDK's `useChat`, posting to `/api/chat` with the current serialized file system in the request body. Tool calls stream back and are applied to the client file system via `onToolCall`.
2. `src/app/api/chat/route.ts` prepends the system prompt (`src/lib/prompts/generation.tsx`, cached via Anthropic ephemeral cache control), deserializes the file system, and calls `streamText` with two tools.
3. On finish, if a `projectId` is present and the user is authenticated, messages + serialized file system are saved to the `Project` row.

**The two AI tools** (`src/lib/tools/`) operate exclusively on the `VirtualFileSystem`:
- `str_replace_editor` (`str-replace.ts`) — view/create/str_replace/insert on file contents.
- `file_manager` (`file-manager.ts`) — rename (also moves, creating parent dirs) and delete.

**Live preview** (`src/components/preview/PreviewFrame.tsx`) renders inside an iframe. `src/lib/transform/jsx-transformer.ts` uses `@babel/standalone` to transpile JSX/TSX in the browser, builds an import map, resolves `@/` aliases against the virtual FS, and stubs missing imports so partial code still renders. Entry point is `/App.jsx` (the system prompt requires every project to have one).

**Persistence model** (`prisma/schema.prisma`): `Project.messages` and `Project.data` are both JSON serialized into `String` columns — `messages` is the chat history, `data` is the serialized virtual file system. `userId` is nullable so projects can exist before auth association.

**Auth & anonymous work:**
- `src/lib/auth.ts` — JWT sessions (jose) stored in an httpOnly `auth-token` cookie. `src/middleware.ts` guards `/api/projects` and `/api/filesystem`.
- Anonymous users have no DB project. Their work is stashed in `sessionStorage` via `src/lib/anon-work-tracker.ts`; on sign-up/sign-in it can be promoted into a real project.
- `src/app/page.tsx` redirects authenticated users to their most recent project (creating one if none exists); anonymous users get a transient in-memory session.

## Conventions

- Imports use the `@/` alias for `src/` (e.g. `@/lib/file-system`). Generated components also use `@/` for cross-file imports within the virtual FS.
- Server-only modules import `"server-only"` (e.g. `src/lib/auth.ts`).
- Server Actions live in `src/actions/`; UI primitives (shadcn-style) in `src/components/ui/`.
- Tests are colocated in `__tests__/` directories and run under Vitest + jsdom + Testing Library.
