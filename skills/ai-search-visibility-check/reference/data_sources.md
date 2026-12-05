# Data sources: capturing answers and labelling them

Read this at Steps 2 and 4. Each tool fact carries its page and the day it was read; anything else is **not
checked**.

## The owner's website

Open with the app's page reader. If it returns only a menu or a cookie notice, the page builds itself with scripts;
say so and ask the owner to paste the homepage text. If the owner has no website, note it and continue.

## Layer 1: this assistant, with web search

**What ChatGPT says about its own search. Checked**, `https://help.openai.com/en/articles/9237897`, read 5 Dec 2026:

- ChatGPT can search the web and give links to sources. It may search on its own, or the person can pick **Web
  search** from the **+** menu in the message box (or type **@** and choose Web search).
- Answers that use search may include citations; **View sources** (in the ••• menu of a reply on the web) lists them.
- ChatGPT may use an approximate location from the person's IP address for local questions, and saved memories can
  shape the search. The help page itself advises putting the city, neighbourhood or postal code in the question when
  local results look wrong.
- Search results and citations can be incomplete, outdated or wrong.

So: two people asking the same question can get different answers, because of where they are and what the assistant
remembers about them. This is why the result is a snapshot. The session's own search may run from another country:
say where it ran from if the tool shows it, and say plainly when it cannot show a Singapore customer's view.

The same page says a website must allow OpenAI's search crawler (OAI-SearchBot) to be eligible to appear, and that
placement is not guaranteed. Mention this only if the owner's site seems to block crawlers; do not diagnose it from a
failed fetch.

**Claude's web search**: how it is switched on and how it shows sources is **not checked**. If you are Claude and
web search is not available in this chat, say so and continue with layer 2 and pasted answers.

**Gemini, Perplexity and other assistants**: **not checked**. Use them only through answers the owner pastes.

### Recording each answer

One line per answer, kept for the result:

`question | layer (this assistant / Google / from your phone: app name) | date | businesses named, in order | kinds of sites cited, and any named | owner's state | wrong facts`

A search tool that hands back a summary does not show every citation. Record what is observable; never count
citations.

## Layer 2: Google

**What Google says about AI Overviews. Checked**, `https://support.google.com/websearch/answer/14901683`, read
5 Dec 2026:

- AI Overviews appear when Google's systems decide generative AI will be especially helpful, so not on every search.
- They give an AI-written snapshot with links to dig deeper.
- They are available in Singapore, in English among other languages.
- They can and will make mistakes; Google advises checking important information in more than one place.

What this means for the skill:

- The app's web search tool returns results, but whether it shows the AI Overview a customer would see is **not
  checked** and usually it does not. Record the top results and label them "web results seen by this app".
- If the tool does return an AI Overview, record its text and links, labelled "AI Overview as returned to this app".
- Map results (the businesses on a map) depend on where the searcher stands and are not seen by a web search tool.
  Do not claim to have seen them.

## Layer 3: the owner's phone

The truest view of what a customer sees is a real person asking on a real phone in Singapore. Invite it once:

> "If you have a minute, ask two or three of these questions in ChatGPT, Gemini or Google on your phone and paste
> or screenshot the answers. I will add them, labelled as from your phone."

Do not wait for them. Add them when they arrive and update the counts.

## Labels used in the result

| Label | Means |
|---|---|
| This assistant (web search on) | Asked in this chat with search; sources listed |
| This assistant (no search) | Answered from what the model already knows; weakest evidence, shown apart |
| Web results seen by this app | The top links the app's search returned for the question |
| AI Overview as returned to this app | Only if the tool really returned one |
| Owner's phone: ChatGPT / Gemini / Google | Pasted or screenshotted by the owner, with the date |
| Not observed | The answer could not be captured |

## Summary of what is checked

| Fact | Status |
|---|---|
| ChatGPT search: citations, View sources, location from IP, memory, can be wrong | **Checked**, OpenAI help, 5 Dec 2026 |
| AI Overviews: not on every search, links, available in Singapore, can be wrong | **Checked**, Google help, 5 Dec 2026 |
| Claude's web search controls and source display | **Not checked** |
| Whether the app's search tool shows Google's AI Overview | **Not checked** |
| Gemini and Perplexity behaviour | **Not checked** |
