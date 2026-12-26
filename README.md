# The One-Person AI Company Kit

Join the waitlist: https://github.com/360tft/one-person-ai-company-kit/issues/1

A starter pack for a solo founder who runs several Claude Code sessions at once.
It turns those sessions into a small, disciplined AI team.
Each session gets a seat, a lane, clear rules and a shared record of what happened.

The kit comes from how one real business runs 12 AI seats every day.
All private detail is removed. The examples use a made-up business, "Example Co".

## Who it is for

- Solo founders and small teams who already use Claude Code.
- People who run two or more sessions in parallel and lose track of who did what.
- People who want agents to act on their own, but never touch money, customers or live data without a yes.

It is not for people who want a hosted product. This is plain files you copy into your own machine.

## What you get

| Part | File or folder | What it does |
|------|----------------|--------------|
| Master rules | `CLAUDE.md.template` | Hard bans, the reversibility test, the evidence rule, time limits, plain-English answers, session-end lessons. |
| Session handoff | `skills/session-handoff/` | A state file each seat writes before it stops or compacts. |
| Coordination board | `skills/coordination-board/` | One append-only file. One line per event. Real UTC times only. |
| Inbox and outbox | `skills/inbox-outbox/` | A folder pair per seat, with md5 receipts so nothing gets lost. |
| Worktree hygiene | `skills/worktree-hygiene/` | One worktree per task, caches in a temporary place, clean up after merge. |
| Release gate | `skills/release-gate/` | A non-author pass plus a green type-check and build before any merge. |
| Check rulings first | `skills/check-rulings-first/` | Search past owner decisions before you ask the owner again. |
| Verify before done | `skills/verify-before-done/` | No "done" without a live URL or real test output. |
| Measure and refine | `skills/measure-and-refine/` | A weekly loop: baseline, measure, refine. |
| Search open PRs first | `skills/search-open-prs-first/` | Find work already in flight before you start new work. |
| Safe dry runs | `skills/safe-dry-runs/` | Test a script that sends or posts without it sending anything. |
| Templates | `templates/` | Board, state file, ruling file and a simple Notion layout. |

## Quick start (10 minutes)

1. **Copy the rules (2 min).** Copy `CLAUDE.md.template` to `~/.claude/CLAUDE.md` or to your project root as `CLAUDE.md`. Fill in the `<OWNER>` and `<PROJECT>` placeholders.
2. **Copy the skills (1 min).** Copy the `skills/` folder to `~/.claude/skills/`. Each skill is one folder with a `SKILL.md`.
3. **Make the shared folder (2 min).** Make one folder that every seat can read and write, for example `~/ai-team/`. Inside it, make `board.md`, `rulings/`, `state/`, and one `seat-a-inbox/` and `seat-a-outbox/` per seat.
4. **Name your seats (1 min).** Give each session a short name ("seat A", "seat B") and one lane ("build", "review", "content"). Write the lane list at the top of `board.md`.
5. **Start each session with one line (2 min).** Paste: "You are seat A, lane build. Read CLAUDE.md, the last 30 lines of board.md and your state file. Then pull the next task."
6. **Record your first ruling (2 min).** When you make a decision, save it as a file in `rulings/` with your exact words and the UTC time. Use `templates/ruling-file.md`.

After a week, read `skills/measure-and-refine/` and run the first weekly review.

## What the rules protect

- Money, customers and live data never change without your own typed yes.
- Every claim of "done" has proof.
- Every decision names its evidence, or says it is a judgement call.
- No session runs for hours unwatched.

Join the waitlist: https://github.com/360tft/one-person-ai-company-kit/issues/1
