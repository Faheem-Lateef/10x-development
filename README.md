# 10x-development

Copy this folder to a repository root. It is the process a coding agent follows on every later prompt. Product facts live in `memory-bank/`. File placement lives in `architecture.md`. The agent does not remember the previous chat. It resumes from the bookmark those files leave behind.

That is the accuracy gain. A new prompt continues the same requirement, the same issue, and the same file map. It does not guess where the work stopped, and it does not write a bug into the wrong file.

## How a chat starts

`AGENTS.md` is loaded with the repo. The first read is `memory-bank/NOW.md` only. That file is the bookmark: goal, what is in progress, what is next, what is blocked, and whether an app exists.

The chat then opens one more file, chosen from the task:

| You ask for | It opens | It writes |
|---|---|---|
| A new behavior | `memory-bank/requirements.md` | `R-###` plus a one-line acceptance check. Status stays `PLANNED` until code exists. |
| Work on that behavior | `memory-bank/progress.md` | One row pointing at that `R-` or `I-` id, with the command result. |
| A bug or a broken check | `memory-bank/issues.md` | `I-###` before the fix. |
| A choice later work must obey | `memory-bank/decisions.md` | `D-###` |
| A new or moved file | `architecture.md` | The file goes in the allowed tree. |
| Versions, scripts, or the database | `memory-bank/stack.md` | Only versions that are actually installed. |

`progress.md` is not read on every prompt. `NOW.md` is the resume point. `progress.md` is opened when the task is implementing or checking a requirement or an issue.

## How a bug is recorded

A report that something is broken opens `issues.md` before the code change. The row stores the symptom and stays `OPEN`. The fix comes after that row exists. `CLOSED` is allowed only when the same row contains the cause, the fix, the test command, and the actual result. A failed rerun stays in the row. After two identical failures the chat writes the blocker and switches tasks.

## What every chat leaves behind

1. `NOW.md` is replaced with the new bookmark.
2. The one table that changed gets its row.
3. `memory-bank/log.md` gets one line, such as `2026-10-08 | issue | I-001 | CLOSED`.

The same story is not copied into all three. `NOW.md` points at the id. The table holds the fact. The log holds the result.

`VERIFIED` means a command ran on this tree and the result is written down. Reading the code is not verification.

## Layout

`architecture.md` is the only placement authority. Routes stay in `src/app`. Pure rules stay in `src/domain`. Auth, database, and mutations stay in `src/server`. Shared UI stays in `src/components`. A file that fits no rule there is not given a new folder.
