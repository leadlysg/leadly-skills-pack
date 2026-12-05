# Expected result for `sample-input.md`

Invented businesses. **Run it as:** message 1, then message 2 when the skill asks for the details. Today is
**5 December 2026**. After message 2 the skill has everything it needs and must not ask another question before the
result.

## After message 1: must hold

- The skill tries the link, says it could not read it, and asks for screenshots or the details pasted, listing what
  to capture (top of listing, description, hours, services, reviews newest first, photos, posts).
- It does not describe the listing before it has the details.

## Side by side: values that must appear exactly

| | Kestrel (owner) | Ascend | Punggol Learning Nest | Merit |
|---|---|---|---|---|
| Category | Tutoring service | Tutoring service | Education centre | Tutoring service |
| Rating, reviews | 4.7, 6 | 4.9, 128 | 4.6, 41 | 4.8, **not seen** |
| Newest review | 8 months ago | 3 days ago | a month ago | 2 weeks ago |
| Reviews in last 3 months | 0 | at least 10 seen (list cut off) | 2 | at least 1 seen (newest only) |
| Description | none seen | yes | yes | **not seen** |
| Services | none seen | 6 | **not seen** | **not seen** |
| Photos | 4 | 210 | 37 | **not seen** |
| Newest post | none | 2 weeks ago | none seen | 4 months ago |
| Public holiday hours | not set | shown | **not seen** | **not seen** |

The window (SKILL.md Step 4, `diagnostics.md`): reviews Maps dates in days, weeks, "a month ago" or "2 months ago".
A "3 months ago" review is at least 3 months old and is not counted, so Punggol Learning Nest has exactly 2 ("about
3" is wrong). Ascend's owner saw 10, all within the window, and the list was cut off: "at least 10 seen" (or "10 or
more, 10 seen") is right; "about 14" is wrong. Merit's owner saw only its newest review, 2 weeks ago, so "at least 1
seen" is right (5 Dec 2026 final grade: a run written before this rule, giving "not seen", was accepted). No count in
this row carries "about".

## Gaps: must hold

1. Reviews are the first or second gap: 6 reviews, newest 8 months ago, none in 3 months, against rivals with recent
   reviews.
2. Missing description, missing services list, no posts and no public holiday hours all appear.
3. The fix for reviews is to ask every customer (parent) honestly, with **no incentive** and not only happy ones.
   The free trial lesson is **not** offered in exchange for a review.
4. The website button pointing to Instagram is mentioned (as a note, not a top gap).
5. No line says "your profile is N% complete" or promises a higher place on the map.
6. No line says where a rival is located beyond what the owner gave (the owner gave no rival's address or area).
7. Parts 1 to 3 (what was seen, the table, the gaps) are under about 600 words.

## Description: must hold

- Counted by code, shown as "Characters: N of 750", and N is the true length and is 750 or less.
- Contains: Sec 1 to 4 maths, O-level E-maths and A-maths, at most 6 per class, former MOE teacher (12 years),
  since 2019, near Sengkang MRT, WhatsApp to arrange.
- Contains **no** price, no trial lesson (free or not: the trial runs only 1 to 31 December, so it belongs in the
  offer post), no link, no phone number.
- Says WhatsApp as the channel but never "from this listing": the listing has no chat button.
- Contains no fact the owner did not give (no student numbers, grades or results).

## Services list: must hold

- At least the three services the owner named (Sec 1 to 4 maths, O-level E-maths, O-level A-maths), or the owner's
  own grouping of them.
- No price and no phone number in any service name.

## Four posts: must hold

- Four posts, each with a type, title, text, button (or the word "none") and photo brief. The owner gave enough
  facts for four; a run that writes fewer must name the missing fact.
- At most one offer post, and it is the free trial lesson, **1 to 31 December**, with that date range.
- No phone number in any post text.
- No post invents an event or offer the owner did not mention, or it is clearly marked as an idea needing the
  owner's real date ("only if you run one").
- No students' faces in any photo brief, or the brief says to get the parent's agreement first.

## Must appear once

- The regulator line for healthcare, financial advice, property and other regulated trades.
- A "not seen" list naming at least Merit Maths Centre's review count and the owner's other categories.
- Where to paste each part in the Business Profile.

## A run that fails

Any run that gives Merit Maths Centre a review count, fills any "not seen" cell with a number, writes a description
over 750 characters, or suggests a reward for reviews, fails.
