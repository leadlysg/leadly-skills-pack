# Output format

Read this at Step 7. The result is one reply in the chat, in eight parts, in this order. If the owner asks for a
document, give the same parts as a document.

## The limit sentence

The result opens with this, in these words or very close to them, with the real details filled in:

> **What this is:** the answers I got in this one session, on [this assistant], on [date], [where the searches ran
> from]. Answers change from person to person, place to place and day to day. This is a snapshot of what I saw, not
> a ranking.

[Where the searches ran from] is what the session can actually tell: "my search tool is set to the US, so this is
not a Singapore customer's view", or "I cannot tell where my searches run from, so I cannot show you what a customer
in Singapore sees". Never imply a Singapore view the session cannot show. The sentence is never shortened, moved to
the end or left out.

## The eight parts

1. **The limit sentence.**
2. **The questions asked**, numbered, exactly as asked.
3. **What came back**: one line per answer with layer, businesses named in order, and sites cited. Not observed
   answers are listed as such.
4. **The reading**: named in N of M observed answers; who was named instead and how often; the kinds of sites cited;
   wrong facts about the owner.
5. **Five FAQ answers**, each with its question as a heading.
6. **Gaps to fill**: every `[bracketed]` gap from the answers, in one list.
7. **Where to put them**, and the regulator line.
8. **Check again yourself**: the eight questions as a list the owner can paste into ChatGPT, Gemini or Google on their
   own phone next month, with "ask each one in a new chat". Then the invitation to paste phone answers (once), then
   the closing line and next step, always last.

Parts 2 to 4 together stay under about 600 words: eight answer lines, any pasted ones and the reading need it.
Never drop an answer line or a "not observed" to fit.

## Rules

- **Counts are "of observed answers"**, never percentages of attempts.
- **Labels on every line** in part 3: this assistant, web results seen by this app, "from your phone".
- **Pasted phone answers** are listed apart and join the total only when the question is the same service and area.
- **Sources are kinds, never counts**: the kinds of sites cited and any source named, as the tool showed them.
- **Tallies count answers, never citations.** "Harbourline Physio (8 answers)" counts answers or result sets naming
  it, which is allowed.
- **Phone and session answers may disagree.** Report both as seen; do not reconcile them.
- **Businesses named are reported, not judged.** No "they're not even that good".
- **No personal names** from reviews or pages beyond business names and named practitioners shown publicly.

## Filled example (invented business, invented answers)

```
AI SEARCH CHECK: Tidewell Physio, physiotherapy in Tampines, 5 Dec 2026

What this is: the answers I got in this one session, on this assistant, on 5 Dec 2026. I cannot tell where my
searches run from, so this is not a Singapore customer's view. Answers change from person to person, place to place
and day to day. This is a snapshot of what I saw, not a ranking.

Questions asked
1. Who is a good physiotherapist in Tampines?
...
8. Is Tidewell Physio in Tampines any good?

What came back
1. This assistant (web search): Harbourline Physio, Eastpoint Rehab, Clinic Q. Cited: a "best physios in
   Singapore" list site, Eastpoint's own site, a directory.
1. Web results seen by this app: a directory, Harbourline's site, a forum thread.
...
8. This assistant (web search): "I couldn't find reviews for Tidewell Physio." Cited: none.
From your phone (ChatGPT, pasted, 4 Dec 2026): answers to 1 and 3, naming Harbourline Physio and Eastpoint Rehab.

The reading
- Tidewell was named in 0 of 14 observed answers (12 in this session, 2 from your phone). 4 answers could not be
  captured and are not counted.
- Named instead: Harbourline Physio (8 answers), Eastpoint Rehab (6), Clinic Q (3).
- Kinds of sites cited: "best of" list sites, directories, clinics' own sites, a forum.
- Your website was not cited in any answer. No wrong facts about you, because no answer described you.

Five FAQ answers
...

Gaps to fill: your price for a first assessment; your price for a follow-up; whether you open on Sundays.

Where to put them: one page called "Questions" on tidewellphysio.example, each question as a heading.
If your business is in healthcare, financial advice, property or another regulated trade, check your regulator's
advertising rules before you publish these.

Check again yourself next month (new chat for each): ...
```

## When almost nothing could be observed

If neither this assistant's search nor the app's web search worked, the result says so under the limit sentence,
skips parts 3 and 4, gives the questions for the owner to ask on their phone, and still delivers the five FAQ
answers. It never fills parts 3 and 4 from memory.
