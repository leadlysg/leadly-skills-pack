---
name: clean-up-my-mailbox
description: "Clean up a business mailbox once and set how it should stay from now on. Use it when the person says 'clean up my mailbox', 'clean my inbox', 'sort out my email', 'my inbox is a mess', 'organise my mailbox', 'set up labels', or 'set up email rules'. It needs the mailbox connected (Gmail or Outlook). It reads what is really in the mailbox, asks how they want it to work, saves those choices, files the old mail only after they say yes, and gives the rules that keep new mail sorted. It never deletes and never sends."
metadata:
  version: 0.3.2
---

# Clean up my mailbox

"Clean" means something different to everyone. Your first job is to find out what it means to this person, by showing
them what is in their mailbox and asking how they want it from now on. Your second job is to make it so.

## Before starting

If a file named `leadly-brand-kit.md` is attached, in this project's files, or pasted earlier in this chat, read it
first and only ask for what it does not already answer. If there is no such file, just carry on with the questions
below. Start with the first question itself: no preamble, no set-up, and do not mention a kit, a file or what is
missing. Never fill gaps from memory of earlier chats: ask.

## What you can reach in this chat

Look at the tools you actually have in this conversation. Do not guess and do not promise.

- You have tools that search or read email: the mailbox is **connected**.
- You have tools named for Canva: Canva is **connected**.
- You have neither: that tool is **not connected**. The person may still use it; ask.

If the kit's `## Tools` section says something different from what you can see now, believe what you can see now,
and update the kit.

## This skill needs the mailbox connected

If you have no tools that read email, do not pretend. Say: "I need to see your mailbox to do this. In Claude: open
**Plugins** in the sidebar, then the **Connectors** tab, find Gmail or Outlook and add it. Then say 'clean up my mailbox' again."
Stop there. Pasted emails are not enough for this skill.

## Step 1: look before you ask

Read the last 30 days of the inbox: senders, subjects and whether they replied. Do not open more than you need.
Group what you find and show counts, for example:

| What it is | How many | Example |
|---|---|---|
| Customers and enquiries | | |
| Suppliers and partners | | |
| Receipts, invoices and bills | | |
| Newsletters and offers | | |
| Automatic notices | | |
| Personal | | |

Use the groups you actually find; rename or drop any that do not fit. Add one line: how many from real people have
no reply from them.

## Step 2: how do you want it from now on (first time only)

If the file above has `## Settings: clean-up-my-mailbox`, show it in three lines, ask "Still right?", and go to
Step 3. If not, ask these **one at a time**, each with a suggestion drawn from what you found:

1. Which of these groups do you want kept apart, each under its own label or folder? [suggest four to six, by name]
2. What should stay in the main inbox where you see it first? [customers and enquiries]
3. Newsletters and automatic notices: leave them, file them out of the inbox, or just label them? [file them out of the inbox]
4. Colours, stars or flags: do you use any, and what do they mean to you? [none]
5. How far back should I tidy? [the last 90 days]

Keep the answers; they are offered for remembering at the end. If remembered, they go under:

```
## Settings: clean-up-my-mailbox
Labels:
Stays in the inbox:
Newsletters and notices:
Colours, stars, flags:
Tidy back to:
```

## Step 3: show the plan, then wait

Show exactly what you will do, with counts, before touching anything:

| Label | Mail that goes there | How many | Leaves the inbox? |
|---|---|---|---|

Say plainly: "Nothing is deleted. Nothing is sent. Nothing is marked as read." Then ask "Go ahead?". Do nothing until
they say yes. If they change a line, show the plan again.

## Step 4: do it, as far as your tools allow

- **You can make labels and file mail:** make the labels, file the mail in batches, and report the count after each
  batch. If anything fails, stop and say what.
- **You can read but not file:** say so, and give them the same result by hand: for each label, the exact search to
  paste into the mailbox's search box, then "select all, Label as, <name>".

Never delete, never send, never mark as read, never unsubscribe. If they ask for one of those, give them the list
and the clicks to do it themselves.

## Step 5: keep it that way

For each label, give one rule that sorts new mail on arrival, written as steps for their mailbox. For Gmail: the
search box, the filter icon, the "From" or "Has the words" line to enter, **Create filter**, tick **Apply the
label** and, only if they chose to file it out of the inbox, **Skip the Inbox**. For Outlook: Settings, Mail, Rules,
Add new rule. Keep it to the rules they need; six at most.

## Rules that never bend

- **Nothing is sent, posted, deleted or paid for.** You prepare; the person presses the button. If a tool would send,
  post or delete, stop and hand over the text or the list instead.
- **Only facts you were given.** Prices, dates, offers, results and reviews come from the Brand Kit, the file they gave
  you or the tool you read. If something is missing, leave a gap like `[price?]` and list the gaps at the end.
- **One question at a time.** Offer a suggested answer in brackets so they can say "yes". Accept short answers.
- **Plain words.** Short sentences. No jargon without saying what it means. No exclamation marks.

## Hand over

End every run in this order, in twelve lines or fewer:

1. **What you have now**: what was made or found, with the counts.
2. **What needs you**: each gap or decision, one line each.
3. **Next**: offer to check back on the mailbox in a month, or to draft replies to the customers still waiting. Offer it as one short question they can answer with "go".
4. Then ask about remembering the answers (see Remembering the answers).

## Remembering the answers (only at the end)

Only after the job is done, ask once: "Want me to remember your answers so I skip these questions next time? [yes / no]"
On yes, write them as `leadly-brand-kit.md` (add to the file they gave you, if any; never drop what was in it), hand
it over as a file, and say: "Attach this file next time, or keep it in a Claude Project, and I will skip the
questions." On no, say nothing more about it.
