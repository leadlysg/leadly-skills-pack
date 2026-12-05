# Data sources: reading customer emails

Read this at Step 1. Every fact about a connector comes from the maker's own help page, with the address and the day
it was read. "Documented" means the maker's page says it; none of it has yet been run on a live account. What the
pages do not confirm is marked **not checked**.

## What the Gmail connectors can do

| Action | Claude | ChatGPT |
|---|---|---|
| Search and read emails | Documented (sources 1, 2) | Documented (source 4: "find emails across your connected inboxes", 28 Aug 2026) |
| Read attachments | Documented, up to about 12 MB each (source 1) | **Not checked** |
| Gmail search operators (`newer_than:`, `-`, `OR`) passed through | **Not checked**; source 1 says "some advanced Gmail filters may not be supported" | **Not checked** |
| See images inside emails | No (source 2: "can't see images embedded in emails") | **Not checked** |
| Plans | Claude: source 2 lists Pro, Max, Ultra, Team and Enterprise; on Team and Enterprise an Owner enables it first | Source 3: depends on the app, plan, region, workspace, role and model |

This skill needs only search and read. It never uses a send, reply, forward, label, archive or delete action, even
where the app offers one.

Two of Anthropic's pages disagree about Gmail writing: source 1 says Claude can draft and send, source 2 says Claude
"reads and searches email only". It does not matter here, since this skill only reads.

Claude may ask the owner to approve before it uses a connector action (source 2). ChatGPT "may ask for approval
before reading information" (source 3). That is expected.

## Sources

1. Anthropic, "Use Google Workspace connectors",
   `https://support.claude.com/en/articles/10166901-use-google-workspace-connectors`, read 5 Dec 2026.
2. Anthropic, "Gmail" connector page, `https://claude.com/docs/connectors/google/gmail.md`, read 5 Dec 2026.
3. OpenAI, "Connected apps in ChatGPT", `https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt`,
   read 5 Dec 2026.
4. OpenAI, "ChatGPT release notes", `https://help.openai.com/en/articles/6825453-chatgpt-release-notes`, read 5 Dec
   2026.
5. Google, "Refine searches in Gmail", `https://support.google.com/mail/answer/7190`, read 5 Dec 2026, for the
   search operators below.

## The searches to run

Gmail's own search operators (source 5): `OR` between terms, `-` to exclude, `newer_than:12m` for the last 12 months,
`category:promotions` and `category:social` for those tabs, `from:me` for the owner's own sent mail. Whether a
connector passes them through is **not checked**; if a search returns nothing or errors, try plain words instead.

Run, in order, and merge the results (one thread counted once):

1. `newer_than:12m (enquiry OR enquire OR quote OR quotation OR price OR booking OR appointment) -category:promotions -category:social`
2. `newer_than:12m (thank OR thanks OR "thank you" OR appreciate) -category:promotions -category:social`
3. `newer_than:12m (unhappy OR disappointed OR complaint OR refund OR late OR wrong) -category:promotions`
4. `newer_than:12m ("new submission" OR "new enquiry" OR "contact form" OR "form submission")` for website form
   notifications that carry the customer's message.

Then read up to 50 of the newest threads. Report: "Searched the last 12 months; N threads matched; read the newest
50" (or all, if fewer). If the owner names a different window, use theirs.

## Reading a thread

- Use only the customer's own messages for words. A reply quotes earlier messages below it ("On 3 Nov, ... wrote:");
  read only the new text at the top of each message.
- Leave out signatures, disclaimers and legal footers.
- The owner's replies give context ("yes we do eggless") and may confirm a fact for a hook, but are never customer
  words.
- A form notification: the customer's words are the message field only.
- An email in Malay, Chinese or Tamil: read it, give its words in the original with an English meaning, and say so.

## The paste road

When Gmail is not connected, or the owner prefers it:

- **Emails**: open each customer email in Gmail, select the text, copy, paste into the chat. Ten or more customers,
  newest first.
- **WhatsApp chats**: in WhatsApp, open a chat, then use the chat's menu to export it without media; open the file
  and paste the text. Where that menu is on each phone: **not checked**. Copying a few messages by long-press and
  **Copy** also works.
- Tell the owner they can delete phone numbers and names before pasting. The skill does not need them.

Never ask for a Gmail password, an app password or a key.

## How to connect Gmail

- **Claude** (source 2, documented): open the Connectors directory in claude.ai, find **Gmail**, select **Connect**
  (or **Connect to Claude**, or **Add**), sign in to Google and grant the permissions. Then turn it on in the chat from
  **+** at the lower left of the message box.
- **ChatGPT**: the exact clicks are **not checked**. Tell the owner to look for Gmail among the apps in ChatGPT's
  settings, and to ask their workspace admin if it is missing.

## Summary

| Fact | Status |
|---|---|
| Claude Gmail: search and read | Documented, 5 Dec 2026 |
| ChatGPT Gmail: search and read | Documented, 5 Dec 2026 |
| Search operators work through the connector | **Not checked** |
| ChatGPT: attachments, images, clicks to connect | **Not checked** |
| WhatsApp export menu location | **Not checked** |
| Gmail search operators themselves | Documented by Google, 5 Dec 2026 |
