---
name: safe-dry-runs
description: Use before you test any script that sends messages, posts, emails or writes data, including with a --dry-run flag.
---
# Test a script without it sending anything

## Steps
1. Do not trust a `--dry-run` flag on its own.
2. Search the script for every outside call: `grep -nE "fetch\(|spawn|exec|send|post|notify" <script>`.
3. Check that the flag guards each one. If one is not guarded, fix that first.
4. Run it with a fake home folder, so reports and state go to a sandbox: `HOME=$(mktemp -d) <command>`.
5. Put stub commands first in `PATH` for any tool that could send.
6. Read the output and the sandbox folder. Confirm nothing went out.

## Rules
- A message that went out cannot be unsent. Treat a send as a reversibility-test failure.
- Data APIs often cap rows per request. Page through results; do not trust a single call.
- Never run a sending script against real customers to test it.

## What failed
- Two dry runs of a report script each sent a real alert. The flag did not guard the alert call.
