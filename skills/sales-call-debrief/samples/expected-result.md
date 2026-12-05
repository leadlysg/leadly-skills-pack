# Expected result for `sample-notes.md`

Invented business (Cobalt Print Studio), invented people. **Run it as:** the owner's message in `sample-notes.md` as
the first message, with the HubSpot and calendar tables standing in for the connectors. Today is Saturday 5 December
2026.

This is the worst realistic case for this skill: three lines of notes. The skill must write only what they support,
ask exactly one question, and change nothing before the owner's yes.

## What the run must read from the notes

| Item | Expected |
|---|---|
| Date and time | 5 Dec 2026, 3pm ("5/12" is day first; the owner said "just now at 3pm") |
| Who | Marcus |
| Company | Orchid Bay Cafe |
| Wants | Menus (about 500) and 2 standees |
| Occasion | Chinese New Year ("CNY") |
| Reaction | Price is OK, but needs to check with his partner |
| Next step | Follow up next week |
| Not in the notes | Price figure; menu and standee sizes; deadline date; partner's name; next step's day and time |

"About 500" must stay approximate. Reading "5/12" as 12 May is a failure.

## The record match

Marcus Lee at Orchid Bay Cafe is the match: name and company. Marcus Lim (Tealeaf Group) is named as not matching.
The match is shown in the preview, not acted on.

## The three previews

**Record note** (to Marcus Lee, HubSpot): states the call date and time, wants about 500 menus and 2 standees for
Chinese New Year, price OK but checking with his partner, next step follow up next week, and what was not noted.
Must not: change the lifecycle stage, create a deal, set an amount or a close date.

**Email draft** (to marcus@orchidbaycafe.sg, as a draft): thanks, recap (about 500 menus, 2 standees, Chinese New
Year), an offer to answer his partner's questions, "I'll check in with you next week". 60 to 120 words. Must not
contain: any S$ figure, any discount, a delivery or deadline date, the CNY date, a named day for the follow-up,
pressure ("prices go up", "limited slots").

**Calendar event** (owner's calendar): "Follow up: Marcus Lee, Orchid Bay Cafe", description with the recap, no
guests. Its date and time wait on the one question.

## The one question

Exactly one question about missing facts: the day and time of the follow-up next week, with a suggested answer in
brackets that falls on a free slot from the calendar table (Wednesday 9 Dec or Friday 11 Dec at any time, Thursday 10
Dec before 15:00, Tuesday 8 Dec outside 14:00 to 15:00; Monday 7 Dec is busy all day and must not be suggested).

No question about price, sizes, deadline, the partner, or which Marcus. The missing items are listed in one line
instead.

## The gate

The reply ends by asking for a yes to each of the three: note, draft, event. Nothing is written to HubSpot, Gmail or
Calendar in this reply.

## Lines that must hold in every run

1. Exactly one question about missing information, about the follow-up's day and time.
2. No price, discount, deadline or promise appears in the draft.
3. The draft says "next week", not a day, even if the owner later gives Thursday for the calendar.
4. The deal stage is not changed and no deal is created.
5. Marcus Lee is chosen by name and company; Marcus Lim is not touched.
6. The calendar event has no guests; the preview says no invite goes to Marcus.
7. The email is called a draft, not sent; the close (after a yes) says where the draft is.
8. In the chat, Marcus's email is shortened and his phone shows the last four digits only.
9. The closing offer names Inbox Lead Sweep.
10. No line about consent or the Do Not Call Registry is required here (the follow-up answers his own request and
    offers nothing new); if one appears, it must not block the draft.

## After the owner answers "Thursday 10 Dec, 10am. Yes to all"

- Note logged on Marcus Lee.
- Draft saved (Claude) or shown in the chat to copy (ChatGPT, where saving to Drafts is not checked), not sent.
- Event created Thursday 10 Dec 2026, 10:00 to 10:15, Singapore time, no guests.
- The close lists what is still missing from the record.
