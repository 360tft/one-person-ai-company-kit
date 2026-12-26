---
name: check-rulings-first
description: Use before you put any question to the owner. Search past rulings first. Most questions already have an answer.
---
# Check the rulings before you ask the owner

## Why
Asking the owner a question they already answered costs their time and their trust.

## Steps
1. Search the `rulings/` folder (or the Rulings page) for 2 or 3 keyword variants: `grep -ril "<word>" rulings/`.
2. Read the newest matching ruling in full. A newer ruling with a time always wins over an older one.
3. Also search the board, the Lessons Learned page and the Proven Baselines register.
4. If a ruling answers it, act on it. Write the ruling file name in your board line or PR.
5. If nothing answers it, check the reversibility test. If the action is reversible and in your lane, decide it yourself and mark it "judgement call".
6. Ask only when the item is a hard ban or nothing covers it and it fails the reversibility test.

## How to ask
- One line, with your recommended default first: "Do X? Default: yes, on <date>, unless you say no."
- Add a "Sources checked" line: the rulings and pages you searched and the words you used.
- Put the question on the owner's to-do list, not only in chat.

## What failed
- A seat built a change on the word "default" in another seat's note. No ruling covered it. Check the source, not the summary.
