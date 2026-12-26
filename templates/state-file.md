# State: seat A (build lane)

Saved: 2027-01-04T15:30Z (from `date -u`)

## Role and goal
Build lane for Example Co. Goal: ship the export feature this week.
Bound by: CLAUDE.md hard bans, release gate.

## In flight
- app-repo #120: export button. Head 3f9c2a1. PASS from seat B. Waiting on merge.
- app-repo #124: CSV column order fix. Draft. Tests not run yet.

## Decided (do not reopen)
- 2027-01-03: Owner: "Export goes to CSV only for now." (rulings/2027-01-03-export-csv.md)

## Waiting on
- Seat B: review of #124, asked 2027-01-04T14:00Z.

## Verification deferred
- #124: no test run yet. Risk: wrong column order in the file.

## Next 3 steps
1. Run the tests on #124.
2. Ask seat B for review on the board.
3. After #120 merges, load the live page and confirm the button shows.

## Files to re-read after restart
- rulings/2027-01-03-export-csv.md
- skills/release-gate/SKILL.md

## Learned
- Worked: one worktree per PR kept builds apart.
- What failed: I ran tests in the wrong worktree once. Check `git branch --show-current` first.
