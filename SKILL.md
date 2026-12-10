# reread — the /rr tool

Trigger: the user types **/rr** (or "reread") in any chat.

Why it exists: /rr is used because the user feels the AI missed something. The AI running /rr should be aware that it likely missed something — and look for it. The reread is the AI checking its own work against everything the user actually asked for, hunting for what got dropped, skipped, or done wrong. It is not a formality.

What it does — the response runs in this exact order (user's order, 2026-12-09, restated by him three times; the last restatement governs):
1. REREAD — reread everything the USER wrote in the current chat (user turns only — not assistant replies, not tool output).
2. AI RESPONSE — after the reread section: what the AI response is, what the AI answered and did.
3. TIGHT LIST, TITLE ONLY — the user's requests and needs as a tight numbered list, title only, one line each, in the order given.
4. LAW DIRECTIONS — the directions in the AI Laws that govern the work in that chat.
5. SUMMARY — a short paragraph: what got done, what is still open, and whose tap each open item waits on.
6. ERROR COINS appended at the end: every miss by any AI in that chat gets a coin — what was asked, what happened instead, the specific reason (no boilerplate). NO TALLY OUTSIDE THE ERROR COINS HOME (user correction, 2026-12-09 ~20:01-20:02 PST): the coin section of a /rr run is the coins themselves, nothing else — no debit sums, no running total, no tally of any kind in the reread output or anywhere else outside the Error Coins home. The running total lives ONLY in the Error Coins home: the error coin GitHub repo, the Error Coins sub chat, and the Error Coins card. The coins run at the end of /rr because /rr would not have been invoked if the AI had not messed up. Neo's coins are appended to ~/workspace/task_system/ERROR_LEDGER.md; other AIs' coins are written out for their own ledgers.
The whole output is posted in ONE code block so the user can copy it with one click.

This format is also THE FORMAT FOR THE CHAT AUDITS: every nightly chat audit / self-correction pass runs in this same order — reread, AI response, tight list title only, law directions, summary, error coins appended. The audit of the chats runs every night and includes auditing the main chat. Every AI the user has access to runs that same audit on all of its own chats — the same way, the same factors; anything sitting in the main chat that has a sub chat of its own does not belong in the main chat — the audit finds it and files it in its sub chat. Each tool and topic's record — its sub chat where one exists, its card, its repo — is kept matched and updated; where a thing has no sub chat, that is found out and recorded, not assumed. (User's orders, 2026-12-09.)

Rules:
- Titles only in the list. No explanations inside the numbered items.
- Nothing the user asked for is dropped from the list, including questions.
- Coins follow Law 23: a coin is owed whenever an AI does not do what the user asks — inaction and wrong activity count the same as refusal.
- Created 2026-12-09 at the user's order in the main chat.
- The coin run in step 6 is the /ee command (~/workspace/custom-skills/error-coins/SKILL.md) appended to the reread. Error coins live in the "Error Coins" sub chat (d84b5895-cc21-4e12-8217-cf6e737e223b) and on the Error Coins card (slug error-coins).
