# Gotchas

The mistakes that make an AI search check misleading. Each one either tells the owner something untrue about how
customers see them, or puts an untrue sentence on their website.

---

## Gotcha: calling a snapshot a ranking

**Why it matters:** Answers change with the person, the place, what the assistant remembers and the day. An owner
told "you rank 7th on ChatGPT" will make decisions on a number that does not exist.

### Bad

```
Your AI visibility score: 12/100. You rank below 6 competitors.
```

### Good

```
What this is: the answers I got in this one session, on this assistant, today. ... Tidewell was named in 0 of 14
observed answers.
```

---

## Gotcha: counting a failed capture as absent

**Why it matters:** A timeout or an unavailable search says nothing about the owner. Counting it as "not named"
makes the owner look invisible when nobody looked.

### Bad

```
Named in 0 of 8 questions.   [3 of the 8 timed out]
```

### Good

```
Named in 0 of 5 observed answers. 3 questions could not be captured (search timed out); they are not counted.
```

---

## Gotcha: answers from memory dressed as search results

**Why it matters:** Without web search, the assistant answers from what it learned in training, which may be years
old and was never about this area specifically. Mixing those answers in makes the count meaningless.

### Bad

```
ChatGPT recommends: Harbourline Physio, Eastpoint Rehab.   [no search was run]
```

### Good

```
Web search was not available in this chat, so I could not see live answers. From memory only (weak evidence, not
counted): ...
```

---

## Gotcha: a typical price in an FAQ answer

**Why it matters:** "Sessions cost around S$100" on the owner's site becomes a promise the owner never made, under
their name.

### Bad

```
A session at Tidewell Physio costs around S$90 to S$120, similar to other clinics.
```

### Good

```
A first assessment at Tidewell Physio costs S$[your price] ...
Gaps to fill: your price for a first assessment.
```

---

## Gotcha: promising the FAQ will get them named

**Why it matters:** No one controls which businesses an assistant names. A promise sets up disappointment and
blame.

### Bad

```
Add these FAQs and ChatGPT will start recommending you.
```

### Good

```
These give assistants and Google a clear, true answer to find on your site. Whether they use it is up to them.
Re-ask the questions next month to see what changed.
```

---

## Gotcha: a question without the area

**Why it matters:** "Who is a good physio?" is answered for wherever the assistant guesses the person is, often not
Tampines. The result then measures the wrong place.

### Bad

```
Q: Who is the best physiotherapist for back pain?
```

### Good

```
Q: Who is a good physiotherapist in Tampines for lower back pain?
```

---

## Gotcha: putting the owner's name in the questions

**Why it matters:** "Is Tidewell a good physio in Tampines?" will almost always mention Tidewell. Asked across all
eight questions, it hides the real finding: unprompted, nobody names them.

### Bad

```
Q: Should I go to Tidewell Physio or another clinic in Tampines?
```

### Good

```
Seven questions without your name; one question about you by name.
```

---

## Gotcha: a name the question put there, or a view the session cannot show

**Why it matters:** An answer saying "I found nothing about Tidewell Physio" holds the name only because the question
did. And a search run from another country is not what a customer in Tampines sees.

### Bad

```
Named in 1 of 10 answers (question 8). Here is what Singapore customers see.
```

### Good

```
Named in 0 of 10 observed answers; answer 8 repeated your name only to say nothing was found. My search tool is set
to the US, so this is not a Singapore customer's view.
```

---

## Gotcha: judging the businesses that were named

**Why it matters:** The owner needs to know who customers are being sent to, not an opinion. A sneer in a report
gets repeated, and it is not something this skill observed.

### Bad

```
Harbourline Physio keeps getting named even though their reviews are mixed.
```

### Good

```
Named most often: Harbourline Physio (8 of 14 observed answers).
```

---

## Gotcha: leaving out the limit sentence when the result looks good

**Why it matters:** A good result is as much a snapshot as a bad one. An owner told "you're named everywhere" may
stop paying attention just before it changes.

### Bad

```
Great news: ChatGPT recommends you for physiotherapy in Tampines.
```

### Good

```
What this is: the answers I got in this one session... Tidewell was named in 5 of 12 observed answers today.
```
