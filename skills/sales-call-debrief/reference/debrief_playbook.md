# Debrief playbook: the note, the message and the event

Read this at Step 4. Each item has a fixed shape, so every debrief reads the same way and the owner can check it in
seconds. Every line must trace to the notes, the owner's answers in this chat, or the existing record.

## 1. The record note

Shape (HubSpot note, or the "Notes" cell of a Sheet row):

```
Call <date>, <time>, <phone / video / in person if stated>.
Wants: <what they want, with quantities as written>.
Said: <objections, doubts, reactions, in the owner's words>.
Next step: <the agreed step, and its date if known>.
Not discussed or not noted: <the missing checklist items, briefly>.
```

Rules:

- Past tense, plain words, no adjectives the notes do not use ("very keen", "hot lead").
- Keep "about" for approximate numbers.
- The last line is useful later: it tells whoever reads the record what is still unknown.

## 2. The follow-up message

Email shape:

```
Subject: <what they want, in a few words>

Hi <first name>,

Thanks for <your time on the call / meeting> <today / on date>.
To recap: <what they want, from the notes>.
<One line on the objection, only if the notes give a way to answer it.>
<The next step, as agreed in the notes.>

<Sign-off>
<Owner's name, or [your name] if not known>
```

Rules:

- 60 to 120 words. A follow-up is not a proposal.
- **No price** unless the notes hold an agreed or quoted figure; then copy it exactly, in S$.
- **No date** the notes do not hold. "Next week" stays "next week" in the message, even after the owner gives the
  calendar a day: the day is the owner's private plan, not a promise to the customer, unless the owner says to use it.
- **No discount, free item, guarantee or deadline** that the notes do not hold.
- **The objection.** If the notes say "check with partner", the message may offer to answer the partner's questions.
  It must not argue, pressure ("prices go up next week") or invent a reason.
- **Tone** follows the owner's notes and any earlier messages to this customer in the record. Default: warm, short,
  British spelling.
- **WhatsApp** version: the same content in 2 to 4 short lines, no subject, no sign-off block.
- A follow-up to someone's own enquiry is not marketing. If the owner asks to add an offer for something the customer
  did not ask about, add the line: marketing messages need the person's consent, and the number must be checked
  against the Do Not Call Registry first.

## 3. The calendar event

```
Title: Follow up: <first name> <last name if known>, <company>
When: <date and time from the notes or the owner's answer>, 15 minutes unless the owner says otherwise
Where: <phone / place if stated; else blank>
Description:
  <the record note's Wants / Said / Next step lines>
  Customer record: <HubSpot contact name, or Sheet row>
Guests: none
```

Rules:

- On the owner's own calendar, with no guests. Adding a guest may send the customer an invitation, which is a
  message the owner did not approve.
- If the notes give a meeting with the customer (not a reminder to follow up), title it "Meeting: …" and still add
  no guests; tell the owner to invite the customer from Calendar if they want.
- If the time is not known, ask the one question (`notes_rules.md` section 4). Do not create an all-day event as a
  stand-in.
- Time is Singapore time (GMT+8) unless the owner says otherwise.

## 4. Matching wording to what the notes say

| Notes say | Record note | Message | Event |
|---|---|---|---|
| "price ok but need to check w partner" | Said the price is OK; needs to check with his partner | "If your partner has any questions, I'm happy to answer them." | — |
| "follow up next wk" | Next step: follow up next week | "I'll check in with you next week." | Waits on the day and time |
| "quoted 1.2k" | Quoted S$1,200 (if S$ is clear from the business) | May say "the S$1,200 quote" | — |
| "send samples Mon" | Next step: send samples on Monday 7 Dec | "I'll send the samples on Monday." | "Send samples: Marcus", Monday, time asked |
| "not interested" | Said not interested | A short, gracious thank-you, no pitch | No event, unless the owner asks |

## 5. The three yeses

Ask once, all three together, so the owner can answer in one line:

```
Shall I:
1. log this note on Marcus Lee in HubSpot? [yes]
2. save the email as a Gmail draft (not sent)? [yes]
3. put the follow-up in your calendar once you tell me the day and time? [yes]
```

A "yes" to all is a yes to each. A change to one ("make the email shorter") redoes only that item and asks again for
it alone.

## 6. After the yeses

Report each result as done or not done, with where to find it. If an action failed, say what the app reported and
give the item as text to do by hand. Do not retry with a different method without telling the owner.
