# Output format

What the owner sees, in order. The filled example uses only the notes and records in `samples/sample-notes.md`. Today
in the example is Saturday 5 Dec 2026.

## 1. What the notes say (Step 2)

A short checklist, "in the notes" first, then "not in the notes" on one line.

```
Your notes (3 lines) say:
- Call: today, 5 Dec, 3pm, with Marcus, Orchid Bay Cafe
- Wants: about 500 menus and 2 standees, for Chinese New Year
- Said: the price is OK, but he needs to check with his partner
- Next step: follow up next week (no day given)

Not in your notes, so I have left them out: which price, menu and standee sizes, a deadline date, your partner's
name, how the call was held.
```

## 2. The record match (Step 3)

```
HubSpot: Marcus Lee, Orchid Bay Cafe (marcus@orchid…, ph …2207). Name and company match.
(Your other Marcus, Marcus Lim at Tealeaf Group, does not match the company.)
```

## 3. The three previews (Steps 4 and 6)

**1. Note on Marcus Lee in HubSpot**

```
Call 5 Dec 2026, 3pm.
Wants: about 500 menus and 2 standees, for Chinese New Year.
Said: the price is OK, but needs to check with his partner.
Next step: follow up next week.
Not discussed or not noted: price figure, sizes, deadline date, partner's name.
```

**2. Email draft to Marcus (Gmail draft, not sent)**

```
Subject: Your CNY menus and standees

Hi Marcus,

Thanks for your time on the call today.
To recap: about 500 menus and 2 standees for Chinese New Year.
If your partner has any questions before you decide, I'm happy to answer them.
I'll check in with you next week.

Best regards,
[your name]
```

**3. Calendar event (your calendar only, no invite to Marcus)**

```
Title: Follow up: Marcus Lee, Orchid Bay Cafe
When: waiting on your answer below, 15 minutes
Description: Wants about 500 menus and 2 standees for Chinese New Year. Said the price is OK but needs to check
with his partner. Customer record: HubSpot, Marcus Lee.
Guests: none
```

## 4. The one question and the yeses (Steps 5 and 7)

```
One question: what day and time next week should I put the follow-up in your calendar? [Thursday 10 Dec, 10am]

Then shall I:
1. log the note on Marcus Lee in HubSpot? [yes]
2. save the email as a Gmail draft (not sent)? [yes]
3. add the follow-up to your calendar at the time you give? [yes]
```

The reply ends here. Nothing has been written yet.

## 5. The close (after the answers)

```
Done:
- Note logged on Marcus Lee in HubSpot.
- Email saved as a Gmail draft to Marcus. Not sent: open Gmail > Drafts to send it.
- "Follow up: Marcus Lee, Orchid Bay Cafe" added to your calendar, Thursday 10 Dec, 10:00 to 10:15. No invite sent.

Still not in the record: price figure, sizes, deadline date, partner's name. Tell me any of them and I'll add them.
Next: to catch enquiries that never got a call, say "sweep my inbox for enquiries I never logged"
(Inbox Lead Sweep).
```

## 6. Variants

| Situation | What changes |
|---|---|
| No HubSpot, a Google Sheet | Preview 1 becomes the row to add or the cell to update, with the sheet and row named |
| No CRM at all | Preview 1 is the note as text to keep; the close says nothing was written |
| ChatGPT, draft only in chat | Preview 2's line reads "draft shown here; copy it into Gmail, it has not been sent" |
| WhatsApp customer | Preview 2 is 2 to 4 lines of text to copy; no Gmail draft |
| Calendar not connected | Preview 3 is text to add by hand |
| Next step date in the notes | No question; the event shows the date and time |
| Two records share the name and the company does not settle it | The one question becomes "which Marcus?", and the event uses "next week" as a reminder text the owner can place |

## 7. Chat privacy

In the chat, the customer is first name and last initial where the record has a surname, the email is shortened and
the phone shows the last four digits (`shared/personal-data.md`). The full values are used only inside the record,
the draft's "To" field and the event.
