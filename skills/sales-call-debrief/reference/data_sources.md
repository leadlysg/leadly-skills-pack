# Data sources: the notes, the record, the draft and the calendar

Read this at Steps 1, 3 and 7. Every fact about a tool below was read on the maker's own page on 5 Dec 2026, and the
page is named. "Checked (docs)" means the maker's documentation says so; none of it has yet been tried on a live
account. Anything the documentation did not settle is marked **not checked**, with the paste route beside it.

## The notes

| Form | How the skill takes it |
|---|---|
| Typed or pasted text | Read directly. The main road |
| A transcript file | Attached to the chat |
| A photo of handwritten notes | The app reads the image. Show the owner the words read, line by line, before using them |
| A Google Doc of notes | Through Google Drive: Checked (docs) for Claude [1] and ChatGPT [4] |

## The customer record: HubSpot

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Search contacts and companies | Checked (docs) [6][7] | Checked (docs) [8][9] |
| Read engagement history (emails, calls, notes) | Checked (docs) [6] | Checked (docs) [9] |
| Log a note on a contact | Checked (docs) [6][7] | Checked (docs) [7][9] |
| Create a contact | Checked (docs) [6][7] | Checked (docs) [7][9] |
| Update a deal stage or property | Checked (docs) [6][7] | Checked (docs) [7][9] |
| Create a task | Checked (docs) [6][7] | Checked (docs) [7] |
| Delete anything | Not supported by the connectors [7] |

Conditions from HubSpot's pages [6][7]: the Claude connector needs a paid Claude plan (Pro, Max, Team or Enterprise);
a Super Admin (or a user with App Marketplace access) connects it or approves it for others; it changes only what
the HubSpot user may; HubSpot suggests setting write tools to "Needs Approval". Pipeline stage rules set in HubSpot still apply when the
connector updates a record [6].

## The customer record: Google Sheets

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Read a Sheet | Checked (docs) [1] | Checked (docs) [4] |
| Add a row to an existing Sheet | Checked (docs): the Sheets connector edits Sheets live [1] | Checked (docs) as "updating" a file [4]; adding a row exactly: **not checked** |

## The follow-up message: Gmail

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Write a draft | Checked (docs): "Draft emails" and "List saved drafts" [1] | Checked (docs): ChatGPT creates a draft in the chat and the owner can choose to send it (release note, 8 Jun 2026, web; Plus, Pro, Business and Enterprise) [5] |
| Draft saved in the Gmail Drafts folder | Checked (docs) as far as "list saved drafts" shows drafts live in Gmail [1]; the exact save step: **not checked** | **not checked**. Treat the draft as text in the chat to copy |
| Send | The app can send, after approval by default outside Auto mode [1]. **This skill never sends** | The app can send from the chat [5]. **This skill never sends** |

WhatsApp: no connector is used. The message is text for the owner to copy.

## The next step: Google Calendar

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Read events and free time | Checked (docs) [1] | Checked (docs): "Look up events and availability" [3] |
| Create an event | Checked (docs): "Create, update, and delete events" [1] | Checked (docs): the Calendar plugin lists "Write" capability [3]; the scope `calendar.events` is requested [4b]; OpenAI's Enterprise and Edu release notes (13 Mar 2026) describe setting up meetings with calendar apps [10]. On a personal Plus plan: **not checked** |
| An event with no guests sends no invitation | **not checked**; the skill adds no guests, so nothing is sent either way |

Paste route: the event's title, date, time and description as text to add by hand.

## Approval before actions

- Claude: outside Auto mode, each action Claude takes on the owner's behalf needs approval by default [1]. HubSpot
  suggests "Needs Approval" for its write tools [6].
- ChatGPT: app permission settings include "Always ask" and "Allow read actions" [2]. Suggest "Always ask" while the
  skill is new.

The skill's own yes in Step 7 comes first, whatever the app's setting.

## Sources, read 5 Dec 2026

1. Claude Help Center, "Use Google Workspace connectors": https://support.claude.com/en/articles/10166901-use-google-workspace-connectors
2. OpenAI Help Center, "Connected apps in ChatGPT": https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt
3. OpenAI, Google Calendar plugin page ("Capabilities: Interactive, Write"): https://openai.com/business/plugins/google-calendar/
4. OpenAI Help Center, "Google Drive app and setup in ChatGPT": https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt
   (4b) OpenAI Help Center, "Google app data controls FAQ": https://help.openai.com/en/articles/10408842-google-app-data-controls-faq
5. OpenAI Help Center, ChatGPT release notes, 8 Jun 2026 ("Send an email directly from within a chat"): https://help.openai.com/en/articles/6825453-chatgpt-release-notes
6. HubSpot Knowledge Base, "Set up and use the HubSpot connector for Claude" (updated 2 Dec 2026): https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude
7. HubSpot Knowledge Base, "AI connectors: Frequently Asked Questions" (updated 1 Dec 2026): https://knowledge.hubspot.com/integrations/frequently-asked-questions-ai-connectors
8. HubSpot Knowledge Base, "Set up and use the HubSpot connector for ChatGPT" (updated 2 Dec 2026): https://knowledge.hubspot.com/integrations/connect-your-hubspot-account-to-chatgpt
9. HubSpot developer changelog, ChatGPT write access: https://developers.hubspot.com/changelog/take-action-with-chatgpt-update-crm-records-access-more-objects-and-engagements
10. OpenAI Help Center, ChatGPT Enterprise and Edu release notes, 13 Mar 2026 ("Write actions for Google and Microsoft Apps"): https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes
