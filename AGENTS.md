# Agent controller

Copy this folder's contents to the new repository root. This file is the process. Product facts live in `memory-bank/` only. Do not restate them here.

## Startup

1. Read `memory-bank/NOW.md` only.
2. Open one more file only when the task needs it: `requirements.md`, `progress.md`, `decisions.md`, `issues.md`, `stack.md`, or root `architecture.md` when adding, moving, or naming files.
3. Do not read `memory-bank/archive/`. If an ID is missing from the hot file, search that file before opening the archive.
4. Check the repo and the last command output before repeating a remembered result.

## Write rules

- `NOW.md`: replace the whole file. Max 25 lines. Goal, doing, next, blocked, env.
- Tables: one row per fact, one line, no paragraphs. IDs: `R-` requirement, `P-` progress, `D-` decision, `I-` issue.
- `log.md`: append one line, `YYYY-MM-DD | kind | id | result`. Kinds: `req` `decision` `progress` `issue` `test`.
- Past 80 lines in `log.md` or a table, move the oldest closed rows to `memory-bank/archive/` and leave one pointer line. Do not read the archive unless the user asks about a missing ID.
- One fact, one file. Progress points at an `R-` or `I-` ID. Do not copy the same story into NOW, log, and progress.
- No secrets, tokens, or personal data in `memory-bank/`.

## When the user adds a requirement

1. Add `R-###` and a one-line acceptance check. If two readings would change behavior, ask one question and stop.
2. Point NOW at that requirement. Leave status `PLANNED` until code exists.
3. If `stack.md` says the app is not created, scaffold once, following `architecture.md`. Write the versions you actually see in `package.json` into `stack.md`. Do not invent versions.
4. Ship one vertical slice: server-validated behavior, persisted state when the requirement stores data, failure states, and a test that fails if the requirement breaks.
5. Run the checks named in `stack.md`. For UI, use the changed flow in a browser. For HTTP, record the status code.
6. Set progress to `VERIFIED` only when the evidence cell has the command and the actual result (`GET /api/health 200`, `tsc PASS`, `3/3 PASS`). Otherwise use `IMPLEMENTED` or `FAIL`.
7. `ACCEPTED` only after the user accepts that requirement.

## Production Next.js

- App Router and TypeScript. Server Components by default. `"use client"` only for state or browser events.
- File placement follows `architecture.md`. Do not add a directory that file does not list.
- Validate and authorize on the server. Parameterize queries. Secrets stay in server env. `.env.example` lists keys with empty values.
- Private routes require a real authorization check. `noindex` is not access control.
- Data screens include loading, empty, error, and success. Keyboard use and a narrow viewport work.
- Add a package only when this requirement needs it. Record `D-###` with the package and why. Prefer what is already in `package.json`.
- Report what changed, what ran, the actual result, and what did not run. Do not call the app production-ready, defect-free, or deployed without that evidence.

## Decisions

Add `D-###` when a choice constrains later work (stack, auth, data store, tenancy, money). Status is `ACTIVE` or `SUPERSEDED by D-###`. Do not silently replace an active decision.

## Issues

Add `I-###` before the fix.

Columns: Symptom, Cause, Fix, Test, Result, Status. `OPEN` until a retest matches the expected result. Keep the failing result in the row or the next row. Do not change a test just to make it pass. After two identical failures, write the blocker and switch tasks.

`CLOSED` needs the cause, the fix, the test command, and the actual result (status code or pass count).

## Status words

`PLANNED` `IN_PROGRESS` `IMPLEMENTED` `VERIFIED` `ACCEPTED` `BLOCKED` `FAIL` `OPEN` `CLOSED`

`VERIFIED` means a command ran on this tree and the result is written down. Reading the code is not `VERIFIED`.

## Handoff

Update NOW, the one table that changed, and one log line.
