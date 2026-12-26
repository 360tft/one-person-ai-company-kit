---
name: search-open-prs-first
description: Use before you start any new feature, fix, script or scheduled job. Search open PRs, branches and the board so you do not build the same thing twice.
---
# Search open PRs before you start new work

## Steps
1. Search open PRs: `gh pr list --state open --limit 400 --search "<keyword>"`. Use 2 or 3 keywords.
2. Search recent merged PRs: `gh pr list --state merged --limit 200 --search "<keyword>"`.
3. Search branches: `git branch -a | grep -i <keyword>`.
4. Search the code and the scheduled jobs: `grep -ril <keyword> scripts/` and `crontab -l`.
5. Read the last 100 board lines for a CLAIM on the same task.

## Then
- If a match exists, extend it or review it. Do not start a second copy.
- If another seat holds it, send a note to their inbox instead.
- If nothing matches, CLAIM the task on the board, then start.

## Rules
- Use a high `--limit`. A low limit silently misses PRs.
- Search more than one word. Seats name the same thing in different ways.
- Name the repo every time. Two repos can share a PR number.

## What failed
- Two seats built the same report script on the same day. One had to be reverted. A one-minute search would have found it.
