# A simple Notion layout for an AI team

Four parts. Seats write to them. The owner reads them.
If a seat cannot reach Notion, it writes the change as one line in its outbox for another seat to apply.

## 1. To-do database

One row per task or question.

| Property | Type | Values |
|----------|------|--------|
| Task | Title | Short name of the task |
| Status | Select | Not started, In progress, Blocked, Needs owner, Done |
| Owner | Select | Seat A, Seat B, Seat C, Owner |
| Needs owner | Checkbox | Yes only for a real owner decision or a hard-ban item |
| Source | Text or URL | Evidence: PR number, board line, file, measured number |
| Notes | Text | For owner rows: the exact reply the owner can type, with a default |

Views: "Needs owner" (Needs owner = yes), "By seat" (grouped by Owner), "Blocked".
Search the database before you add a row. Do not make duplicates.

## 2. Rulings page

One entry per owner decision. Copy the fields from `templates/ruling-file.md`:
ruling id, UTC time, the owner's exact words, scope, status (In force or Replaced).
Seats search this page before they ask the owner anything.

## 3. Lessons Learned page

One entry per lesson, newest first.
Fields: date, seat, what happened, the cause, the check that would have caught it.
Lessons that repeat become a skill file.

## 4. Proven Baselines register

One row per output, page or flow that works.

| Property | Type | Values |
|----------|------|--------|
| Item | Title | Name of the page, template or flow |
| Baseline file or link | Text | The pinned version to start from |
| Number | Number | The measured result |
| Measured on | Date | When it was measured |
| How measured | Text | Source and filters |

Read the row before you change the item. Update it the same day a change proves better.
