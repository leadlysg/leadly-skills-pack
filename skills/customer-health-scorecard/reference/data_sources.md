# Data sources: getting the customer list, and writing the Sheet

Read this at Steps 1 and 7. Every fact about a tool below was read on the maker's own page on 5 Dec 2026, and the
page is named. "Checked (docs)" means the maker's documentation says so; none of it has yet been tried on a live
account. Anything the documentation did not settle is marked **not checked**, with the paste route beside it.

## Where the list comes from

| Source | What to ask for | Status |
|---|---|---|
| Booking system or POS export | A client export with last visit, first visit, number of visits and spend if offered | Export clicks for any named system: **not checked**. Ask the owner what their export screen offers |
| Google Sheet | The Sheet's link or name | Reading: Checked (docs) for Claude [1] and ChatGPT [3] |
| HubSpot export | Contacts, with the properties chosen | HubSpot's export guide exists [8]; the clicks: **not checked**. HubSpot allows up to 300 exports in 24 hours [8] |
| HubSpot connector | Contacts and their properties, read in the chat | Checked (docs) for Claude [5][6] and ChatGPT [6][7] |
| A pasted table | Rows with a header | Works; the main road when nothing else is to hand |

A booking or POS export is usually the best source: it holds real visit dates. A list of WhatsApp contacts or a
newsletter list usually holds none.

## HubSpot: which dates mean what

From HubSpot's own list of default contact properties [9]:

| Property | What HubSpot says it is | Use in this skill |
|---|---|---|
| Last activity date | The most recent note, call, tracked or logged sales email, meeting, LinkedIn/SMS/WhatsApp message or chat logged on the contact, including completed tasks | "Last logged activity": something the business did or logged. Not a purchase |
| Last contacted | The last chat, call, one-to-one email, meeting or manually logged message for the contact | "Last contacted": the business reaching the client. Not a purchase |
| Last engagement date | One-to-one email opens and clicks, meeting bookings and form submissions; set only when the contact has an owner | The client's own action, but not a purchase |

HubSpot's company property page says the company "Last activity date" is blank when no activity has been logged, and
does not default to the create date [9b]. A blank therefore means "nothing logged", not "inactive".

If the owner records sales as HubSpot deals, a won deal's date may be the best purchase date. Which property holds
it on the owner's account: **not checked**. Ask the owner which column shows when a client last paid.

## The connectors

| What the skill needs | Claude | ChatGPT |
|---|---|---|
| Read a Google Sheet | Checked (docs) [1] | Checked (docs): Sheets are reached through the Google Drive app [3] |
| Create a new Google Sheet | Checked (docs): the Google Sheets connector creates new Sheets; the owner must ask for a "Google Sheet" by name, or Claude makes a local file instead [1] | Checked (docs): creating files is a supported Drive action where the workspace allows it and the Google permission is granted [3][4] |
| Read HubSpot contacts and properties | Checked (docs) [2][5] | Checked (docs) [7] |
| Write to HubSpot | Possible [5][6]. **This skill never does** |

HubSpot conditions [5][6]: the Claude connector needs a paid Claude plan (Pro, Max, Team or Enterprise); a Super
Admin, or a user with App Marketplace access, connects it or approves it for others; it sees only what the HubSpot
user may see.

Reading many contacts through a connector: how many contacts one request returns is **not checked**. For more than
about 200 customers, ask for an export instead, and say why: a partial read would rank part of the list as if it
were all of it.

## Paste route for the result

If the app cannot create a Sheet, give the result as a CSV file (where the app can make files) or as a table to
paste into a new Sheet, tab by tab.

## Approval before actions

- Claude: outside Auto mode, actions on the owner's behalf need approval by default [1].
- ChatGPT: app permission settings include "Always ask" and "Allow read actions" [10].

The skill's own yes in Step 7 comes first, whatever the app's setting.

## Sources, read 5 Dec 2026

1. Claude Help Center, "Use Google Workspace connectors": https://support.claude.com/en/articles/10166901-use-google-workspace-connectors
2. Claude connector directory, HubSpot: https://claude.com/marketplace/connectors/hubspot
3. OpenAI Help Center, "Google Drive app and setup in ChatGPT": https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt
4. OpenAI Help Center, "Google app data controls FAQ": https://help.openai.com/en/articles/10408842-google-app-data-controls-faq
5. HubSpot Knowledge Base, "Set up and use the HubSpot connector for Claude" (updated 2 Dec 2026): https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude
6. HubSpot Knowledge Base, "AI connectors: Frequently Asked Questions" (updated 1 Dec 2026): https://knowledge.hubspot.com/integrations/frequently-asked-questions-ai-connectors
7. HubSpot Knowledge Base, "Set up and use the HubSpot connector for ChatGPT" (updated 2 Dec 2026): https://knowledge.hubspot.com/integrations/connect-your-hubspot-account-to-chatgpt
8. HubSpot Knowledge Base, "Export your records" (updated 1 Dec 2026): https://knowledge.hubspot.com/import-and-export/export-records
9. HubSpot Knowledge Base, "HubSpot's default contact properties": https://knowledge.hubspot.com/properties/hubspots-default-contact-properties
   (9b) "HubSpot's default company properties": https://knowledge.hubspot.com/properties/hubspot-crm-default-company-properties
10. OpenAI Help Center, "Connected apps in ChatGPT": https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt
