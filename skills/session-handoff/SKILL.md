---
name: session-handoff
description: Use before you stop, compact or clear a session. Writes a state file so a fresh session continues the work with no lost context.
---
# Session handoff and state file

## When
- At a safe point: nothing half-run, no open transaction, no server left running.
- Before any compaction or clear.
- When the session feels long or slow.

## Steps
1. Open `<SHARED>/state/<seat>.md`. Use `templates/state-file.md` if it does not exist.
2. Fill every section. Write `None` for an empty section. Do not delete headings.
3. Keep it under 150 lines. Plain facts: exact PR numbers, commit shas, paths, dates.
4. Add a board line: `<UTC time> | <seat> | STATE SAVED | <path>`.
5. After the restart, read the rules file, the board tail and the state file first. Do not redo finished work.

## Rules
- Be specific. "Fixed login" is useless. "Added a cookie check in `src/auth.ts` line 42" is useful.
- "Verification deferred" is the most important section. List every check you skipped and what could break.
- "Decided" holds the owner's words with a date. Do not argue those again.
- End with one "Next step" sentence in the imperative.

## What failed
- A handoff said "tests pass" from a run two hours earlier. The next seat merged on it. Rerun checks before you write them down.
