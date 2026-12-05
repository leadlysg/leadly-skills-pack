# Data sources: Gmail, the review link, and Google's rules

Read this at Steps 1, 3 and 6. Every fact below comes from the maker's own page, with the address and the day it was
read. "Documented" means the maker's page says it; none of it has yet been run on a live account. What the pages do
not confirm is marked **not checked**.

## What the Gmail connectors can do

| Action | Claude | ChatGPT |
|---|---|---|
| Search and read emails | Documented (sources 1, 2) | Documented (source 4, 28 Aug 2026: "find emails across your connected inboxes") |
| Create a draft | **Not checked**: the pages disagree. Source 1 says Claude can "Draft emails" and "List saved drafts"; source 2 says "Claude reads and searches email only; it can't create, send, or modify messages" | Source 4, 8 Jun 2026: "ChatGPT will create a draft and you can choose to send it", web only, Plus, Pro, Business and Enterprise. Whether the draft is saved in Gmail's Drafts folder: **not checked** |
| Send, reply, forward | Source 1 says yes, with approval outside Auto mode. **This skill never uses it** | Source 4 says yes from the draft. **This skill never uses it** |

Because the draft action is not certain, the skill looks at what the session actually offers. A draft action
present: use it after the owner's yes. None: say so, and give the emails as text to copy. Both roads end the same
way: the owner sends.

## Sources

1. Anthropic, "Use Google Workspace connectors",
   `https://support.claude.com/en/articles/10166901-use-google-workspace-connectors`, read 5 Dec 2026.
2. Anthropic, "Gmail" connector page, `https://claude.com/docs/connectors/google/gmail.md`, read 5 Dec 2026.
3. OpenAI, "Connected apps in ChatGPT", `https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt`,
   read 5 Dec 2026: ChatGPT "may ask for approval before reading information or completing an action".
4. OpenAI, "ChatGPT release notes", `https://help.openai.com/en/articles/6825453-chatgpt-release-notes`, read 5 Dec
   2026.
5. Google, "Maps user contributed content policy",
   `https://support.google.com/contributionpolicy/answer/7400114`, read 5 Dec 2026.
6. Google, "Create a Google link or QR code to request reviews",
   `https://support.google.com/business/answer/16816815`, read 5 Dec 2026.
7. Google, "Tips to get more Google reviews", `https://support.google.com/business/answer/7035772`, read 5 Dec 2026.
8. Google, "Refine searches in Gmail", `https://support.google.com/mail/answer/7190`, read 5 Dec 2026.

## Google's rules this skill relies on

From source 5 (re-read 5 Dec 2026; the same rules Review Sentiment Radar records). Businesses must not:

- "Offer incentives – such as payment, discounts, free goods and/or services" in exchange for posting a review, or
  for changing or removing a negative one;
- "Discourage or prohibit negative reviews, or selectively solicit positive reviews from customers";
- "require or pressure users to leave ratings or write reviews while on the premises";
- ask staff to solicit "reviews that include specific content".

Content "based on a conflict of interest" is not allowed. Asking for content that "does represent a genuine
experience" is allowed.

Sources 6 and 7 repeat that incentives are "strictly prohibited", and list thank-you emails, the end of a chat, and
WhatsApp among ways to share the review link.

**What the skill takes from this:** ask every recent customer, in the same words, for an honest review; never pick
by mood; never reward; never steer stars or words; never ask staff, family or friends. The policy page does not use
the term "review gating"; the skill's rule follows the words "selectively solicit positive reviews".

## The review link

Source 6, documented: in the Business Profile, select **Read Reviews**, then **Get more reviews**; "To copy the
review link, select Copy." A QR code can be made only on a computer browser, not on mobile. Source 7 does not give
the link's format, so the skill never builds one; it uses the link the owner pastes, and asks the owner to open it
once to check it lands on their review form.

## The searches to run

Gmail operators from source 8: `newer_than:60d`, `from:me`, `OR`, `-`. Whether a connector passes them through is
**not checked**; if a search errors, use plain words.

1. `newer_than:60d from:me (invoice OR receipt OR "booking confirmed" OR "payment received")`: jobs the owner billed
   or confirmed.
2. `newer_than:60d (thank OR thanks OR done OR completed OR received) -category:promotions`: messages after a job.
3. `newer_than:60d (complaint OR unhappy OR late OR damaged OR refund) -category:promotions`: complaints. These are
   searched so they are **included**, not to leave anyone out.

Read up to 50 of the newest threads. Say how many matched and how many were read.

## The paste road

Without Gmail: the owner pastes recent customer emails, or a list with first name, email (or "WhatsApp"), what they
bought and the date it was done. The rules are the same. If the list holds only names and phone numbers, give
WhatsApp texts only.

## Summary

| Fact | Status |
|---|---|
| Google: no incentives, no selective asking, no steering content, no conflict of interest | Checked on Google's page, 5 Dec 2026 |
| Google: how to copy the review link | Documented, 5 Dec 2026 |
| Claude and ChatGPT Gmail: search and read | Documented, 5 Dec 2026 |
| Claude Gmail: create a draft | **Not checked** (Anthropic's pages disagree) |
| ChatGPT: draft saved to Gmail Drafts | **Not checked** |
| Search operators through the connector | **Not checked** |
