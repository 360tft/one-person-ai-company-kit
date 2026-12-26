---
name: release-gate
description: Use before you merge any PR. A merge needs a PASS from a seat that did not write the change, plus a green type-check and build on the exact head commit.
---
# Release gate

## A PR merges only when all of these hold
1. **Non-author PASS.** A seat that did not write the change reviews the diff and writes PASS on the board.
2. **Exact head.** The PASS names the full commit sha. A new push voids every earlier PASS.
3. **Type-check green.** For example `npx tsc --noEmit` exits 0 on that sha.
4. **Build green.** The production build command exits 0 on that sha, after a merge with the current main.
5. **User flow walked.** For a user-facing change, someone walks the real flow before and after merge. Record the steps and the result.
6. **No hard-ban file.** The diff touches no payment, customer email or destructive data code. If it does, hold for the owner.

## Board lines
`<UTC time> | seat-b | PASS | repo-x #120 <full sha> tsc 0, build 0`
`<UTC time> | seat-a | MERGED | repo-x #120 <full sha>`

## Rules
- The author never merges their own PR on their own PASS.
- Fix a small comment in the next commit, not by moving a head that already has a PASS.
- Do not close a PR because it is old. Close only with a reason, for example "superseded by #130".
- Never skip commit hooks. If a hook blocks, fix the cause.

## What failed
- A held PR merged a week later on an old PASS. Main had moved, and the build broke. Re-test on the tree you merge into.
