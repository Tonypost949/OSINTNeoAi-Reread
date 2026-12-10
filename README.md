# OSINTNeoAi-Reread — the /rr command

The reread tool. Invoked as **/rr** in any chat, the AI rereads everything the user wrote in that chat and answers in one copyable block, in this order:

1. **Reread** — what the user wrote in the chat
2. **AI response** — what the AI answered and did, after the reread section
3. **Tight list, title only** — the user's requests and needs, numbered, title only
4. **Law directions** — the directions in the AI Laws that govern the work
5. **Summary** — what is done, what is open, whose tap each open item waits on
6. **Error coins** — appended at the end, one per AI miss (the /ee run)

The same format governs the chat audits.

## Why this tool exists

/rr is used because the user feels the AI missed something. When /rr is invoked, the AI should be aware that it likely missed something — and look for it. The reread is not a formality: it is the AI checking its own work against everything the user actually asked for, hunting for what got dropped, skipped, or done wrong.

**Law basis:** a tool under Law 1 (repeated processes become AI tools), housed under Law 2 of the AI Laws — posted at https://github.com/Tonypost949/ailaws — which names this repo. The full tool spec is SKILL.md in this repo.

Error coins live in the Error Coins card and sub chat in Muse; Neo's coins are kept in his error ledger.

**No tally outside the Error Coins home (user correction, 2026-12-09):** the error coins run at the end of a /rr because /rr would not have been invoked if the AI had not messed up — the coin section is the coins themselves, nothing else. The running total lives only in the Error Coins home: the error coin GitHub repo, the Error Coins sub chat, and the Error Coins card. No tally, debit sum, or running total appears in a /rr output or anywhere else outside that home.
