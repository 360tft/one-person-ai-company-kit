---
name: verify-before-done
description: Use before you say any work is done, fixed, passing or live. A claim needs fresh proof from this session.
---
# Verify before you say done

## The rule
No "done" without fresh proof. Proof is one of these:
- A live URL that you loaded after the change, with what you saw.
- Test or build output from a command you ran in this session, with the exit code.
- A diff or commit sha that shows the change exists.

## Steps
1. Name the command or page that proves the claim.
2. Run it now. Not an hour ago.
3. Read the full output. Count the failures.
4. If it confirms the claim, state the claim with the proof.
5. If it does not, state the real status with the output.

## Not proof
| Claim | Not enough |
|-------|------------|
| Tests pass | An earlier run, "should pass" |
| Build works | Lint passed |
| Bug fixed | Code changed |
| Agent finished | The agent said "success" |
| Live | The merge went through |

## Words that mean stop and check
"should", "probably", "seems to", "looks good".

## What failed
- A merge showed success but the deploy was paused. Nothing went live for two days. Load the live page after every deploy.
