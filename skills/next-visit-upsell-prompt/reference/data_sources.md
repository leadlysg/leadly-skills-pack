# Data sources: the price list, the bookings and the drafts

Read this at Steps 1, 2 and 7. Every fact about a tool below was read on the maker's own page on 5 Dec 2026, and the
page is named. "Checked (docs)" means the maker's documentation says so; none of it has yet been tried on a live
account. Anything the documentation did not settle is marked **not checked**, with the paste route beside it.

## The price list

Always from the owner, in the chat: one line is enough ("Gel removal S$10, nail art S$5 per nail, hand paraffin
S$15, brow tint S$18"). It may also be a photo of the price board or a Google Doc or Sheet the owner names.

| Form | How the skill takes it |
|---|---|
| A line in the chat | Read directly. The main road |
| A photo of the price board | Read it, then show the owner the add-ons and prices read, before using them |
| A Google Doc or Sheet | Through Google Drive: Checked (docs) for Claude [1] and ChatGPT [4] |
| The owner's website | Not used. Website prices are often out of date; ask the owner instead |

Prices are copied exactly. If the line says "with GST", the messages say nothing more about GST
(`shared/singapore-formats.md`).

## The bookings: Google Calendar

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Read events for a set of days | Checked (docs): "View events and calendars, including shared calendars you have access to" [1] | Checked (docs): "Look up events and availability" [3] |
| Read an event's guests | Checked (docs): "Manage attendee lists" [1] | **not checked** |
| Read an event's description | **not checked** as a named action; expected with "view events" | **not checked** |
| Change or add events | Possible [1][3]. **This skill never does** |

Paste route (always works, and the main road for owners who use a booking app instead of Google Calendar): the owner
copies the week's bookings from their booking app or calendar, or sends a screenshot of each day's list. Ask for
date, time, client name, service, and the phone or email if the app shows it.

Booking apps: whether a given booking app syncs to Google Calendar, and what it writes into the event, is
**not checked** for any app. Read what the event says; never assume a field exists.

## The drafts: Gmail

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Write a draft | Checked (docs): "Draft emails" and "List saved drafts" [1] | Checked (docs): ChatGPT creates a draft in the chat and the owner can choose to send it (release note, 8 Jun 2026, web; Plus, Pro, Business and Enterprise) [5] |
| Draft saved in the Gmail Drafts folder | Checked (docs) as far as "list saved drafts" shows drafts live in Gmail [1]; the exact save step: **not checked** | **not checked**. Treat the draft as text in the chat to copy |
| Send | The app can send, after approval by default outside Auto mode [1]. **This skill never sends** | The app can send from the chat [5]. **This skill never sends** |

WhatsApp: no connector is used. Each message is text for the owner to copy into WhatsApp.

## Approval before actions

- Claude: outside Auto mode, each action Claude takes on the owner's behalf needs approval by default; sends, replies
  and forwards in Gmail ask first [1].
- ChatGPT: app permission settings include "Always ask" and "Allow read actions" [2]. Suggest "Always ask" while the
  skill is new.

The skill's own yes in Step 7 comes first, whatever the app's setting.

## Rules the messages rely on

- Marketing messages need the person's consent, and phone numbers must be checked against Singapore's Do Not Call
  Registry before a marketing message is sent. An add-on offer is a marketing message. The skill states this; it
  does not decide who has agreed (`shared/personal-data.md`).
- Regulated trades: the skill tells owners to check their regulator's rules and states none of them.

## Sources, read 5 Dec 2026

1. Claude Help Center, "Use Google Workspace connectors": https://support.claude.com/en/articles/10166901-use-google-workspace-connectors
2. OpenAI Help Center, "Connected apps in ChatGPT": https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt
3. OpenAI, Google Calendar plugin page ("Look up events and availability"; "Capabilities: Interactive, Write"): https://openai.com/business/plugins/google-calendar/
4. OpenAI Help Center, "Google Drive app and setup in ChatGPT": https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt
5. OpenAI Help Center, ChatGPT release notes, 8 Jun 2026 ("Send an email directly from within a chat"): https://help.openai.com/en/articles/6825453-chatgpt-release-notes
6. OpenAI Help Center, "Google app data controls FAQ" (Gmail scope `gmail.modify`; Calendar scope `calendar.events`): https://help.openai.com/en/articles/10408842-google-app-data-controls-faq

## Summary

| Fact | Status |
|---|---|
| Both apps read Google Calendar events | Checked (docs) |
| Claude reads event guests | Checked (docs) |
| ChatGPT reads event guests and descriptions | **not checked** |
| Claude writes Gmail drafts | Checked (docs) |
| ChatGPT drafts in the chat | Checked (docs); saving to Gmail Drafts **not checked** |
| Booking apps' calendar sync | **not checked** |
