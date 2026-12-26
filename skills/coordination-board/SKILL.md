---
name: coordination-board
description: Use whenever you start, finish, block or hand off work when several seats run at once. One shared append-only board file, one line per event.
---
# Multi-seat coordination board

## The file
- One file: `<SHARED>/board.md`. Every seat reads it. Every seat appends to it.
- Append only. Never edit or delete an earlier line. Correct a line with a new line.

## Line format
`<UTC time> | <seat> | <EVENT> | <detail with repo, PR number and full sha or path>`

Events: CLAIM, START, BLOCKED, HANDOFF, PASS, FAIL, MERGED, DONE, STATE SAVED.

## Time
- Get the time from `date -u +%Y-%m-%dT%H:%MZ` in the same command that appends the line.
- Never guess a time or write it from memory. Agents drift by 30 minutes or more.

## Append safely
```bash
echo "$(date -u +%Y-%m-%dT%H:%MZ) | seat-a | CLAIM | repo-x #120 abc1234" >> board.md
```
Use `>>`, never `>`. One `echo` per line, so two seats do not mix their text.

## Rules
- Name the repo on every PR line. Two repos can share a PR number.
- CLAIM a task before you start it. Read the last 50 lines first to see if another seat holds it.
- At most one active task per seat unless the owner sets another limit.
- Archive the board each month: move it to `board-YYYY-MM.md` and start a fresh file.

## What failed
- One seat wrote "PR #42 void" with no repo. Two repos had a #42. The wrong one stalled for a day.
