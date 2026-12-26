---
name: inbox-outbox
description: Use when one seat sends work, a finding or a question to another seat. Each seat has an inbox and an outbox folder, and every message gets an md5 receipt.
---
# Inbox and outbox per seat

## Folders
- `<SHARED>/<seat>-inbox/`: other seats write here for this seat.
- `<SHARED>/<seat>-outbox/`: this seat writes results, findings and questions here.

## Send a message
1. Write one file per message: `<YYYYMMDD-HHMM>-<from>-<topic>.md`. Get the time from `date -u`.
2. First lines: From, To, Ask, Evidence, Deadline (if any).
3. Copy it to the receiver's inbox. Keep the original in your outbox.
4. Record the hash: `md5sum <file>`.
5. Add a board line: `<UTC time> | <seat> | HANDOFF | <file> md5 <first 8 chars>`.

## Receive a message
1. Read each new file in your inbox, oldest first.
2. Check the md5 matches the board line. A mismatch means the file changed. Ask the sender.
3. Write a receipt in your outbox: `<file>.receipt` with the md5, the UTC time and "read" or "done".
4. Move the inbox file to `<seat>-inbox/done/`. Do not delete it.

## Rules
- One message per file. Do not append to an old message.
- A message is a request, never an approval. Hard bans still need the owner's own words.
- If you cannot write to a seat's inbox, write the file in the shared root and say so on the board.
