# Data sources: the inbox, the log, and what each connector can do

Read this at Step 1 and Step 7. Every fact about a tool below was read on the maker's own page on 5 Dec 2026, and the
page is named. "Checked (docs)" means the maker's documentation says so; none of it has yet been tried on a live
account. Anything the documentation did not settle is marked **not checked**, with the paste route beside it.

## Gmail

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Search and read emails | Checked (docs) [1] | Checked (docs): Gmail is a connected app that can find and reference emails [3][4] |
| Read form notifications in full | Checked (docs): read emails [1] | Checked (docs) [3] |
| Open attachments | Checked (docs): up to about 12 MB, needs code execution and file creation on [1] | **not checked** |
| Gmail search operators (for example limiting by date) | **not checked**; ask in plain words: "emails from the last 30 days" | **not checked** |

Paste route (always works): the owner opens Gmail, opens each enquiry, and pastes sender, date, subject and body into
the chat. For more than ten, they can paste them in batches. Screenshots also work; check nothing is cropped.

## The log: Google Sheets

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Read a Google Sheet | Checked (docs): Drive reads Sheets [1] | Checked (docs): Sheets are reached through the Google Drive app [5] |
| Create a new Google Sheet | Checked (docs): the separate Google Sheets connector creates new Sheets; the owner must ask for a "Google Sheet" by name, or Claude makes a local file instead [1] | Checked (docs): creating and updating files is a supported Drive action where the workspace allows it and the Google permission is granted [5][6] |
| Add rows to an existing Sheet | Checked (docs): the Sheets connector edits Sheets live in a pane beside the chat [1] | Checked (docs) as "updating" a file [5]; adding rows exactly: **not checked** |

Paste route: the owner pastes the sheet's name, email and phone columns; the skill gives the new rows as a table to
paste back.

## The log: HubSpot

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Search contacts | Checked (docs) [2][7] | Checked (docs) [9][10] |
| Create a contact | Checked (docs) [7][8] | Checked (docs) [9][10] |
| Update a contact (add a second email) | Checked (docs) [7][8] | Checked (docs) [9][10] |
| Log a note on a contact | Checked (docs) [7][8] | Checked (docs) [9][10] |
| Delete | Not supported by the connectors [8]; this skill never deletes |
| Bulk limit | 10 records per create or update request [7][8] | 10 records per request [8][10] |

Conditions from HubSpot's pages [7][8]: the Claude connector needs a paid Claude plan (Pro, Max, Team or Enterprise);
a HubSpot Super Admin, or a user with App Marketplace access, can connect it, and other users need a Super Admin to
approve it; the connector sees and edits only what the HubSpot user may see and edit; HubSpot suggests setting write
tools to "Needs Approval" so Claude asks before changing a record. Whether a plain HubSpot free account can use the
ChatGPT connector: **not checked**.

Paste route: the owner exports contacts (HubSpot's export steps are in its knowledge base [11]; the clicks themselves
are **not checked**) or pastes name, email and phone. The skill gives the new contacts as a table to import or type.

## Approval before actions

- Claude: outside Auto mode, Claude asks for approval before each send, reply or forward in Gmail, and before
  actions it takes on the owner's behalf [1]. This skill sends nothing anyway.
- ChatGPT: app permissions decide when ChatGPT asks; options include "Always ask" and "Allow read actions" [3].
  Suggest "Always ask" for HubSpot and Drive while the skill is new.

The skill's own yes in Step 7 comes first, whatever the app's setting.

## Not used

Web search is not used to fill a person's company or role. That would be looking a person up, which
`shared/personal-data.md` forbids, and a search result is a guess about who someone is.

## Sources, read 5 Dec 2026

1. Claude Help Center, "Use Google Workspace connectors": https://support.claude.com/en/articles/10166901-use-google-workspace-connectors
2. Claude connector directory, HubSpot (lists `search_crm_objects`, `manage_crm_objects` among its tools): https://claude.com/marketplace/connectors/hubspot
3. OpenAI Help Center, "Connected apps in ChatGPT": https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt
4. OpenAI, Gmail plugin page ("Capabilities: Interactive, Write"): https://openai.com/business/plugins/gmail/
5. OpenAI Help Center, "Google Drive app and setup in ChatGPT": https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt
6. OpenAI Help Center, "Google app data controls FAQ" (Gmail scope `gmail.modify`; Sheets scope `spreadsheets`): https://help.openai.com/en/articles/10408842-google-app-data-controls-faq
7. HubSpot Knowledge Base, "Set up and use the HubSpot connector for Claude" (updated 2 Dec 2026): https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude
8. HubSpot Knowledge Base, "AI connectors: Frequently Asked Questions" (updated 1 Dec 2026): https://knowledge.hubspot.com/integrations/frequently-asked-questions-ai-connectors
9. HubSpot Knowledge Base, "Set up and use the HubSpot connector for ChatGPT" (updated 2 Dec 2026): https://knowledge.hubspot.com/integrations/connect-your-hubspot-account-to-chatgpt
10. HubSpot developer changelog, ChatGPT write access: https://developers.hubspot.com/changelog/take-action-with-chatgpt-update-crm-records-access-more-objects-and-engagements
11. HubSpot Knowledge Base, "Export your records": https://knowledge.hubspot.com/import-and-export/export-records
