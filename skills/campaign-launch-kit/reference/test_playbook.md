# Test playbook: audiences, angles, structure, reading, tracking

Read this at Step 4. Each cell must be told apart, and every lead traced to its cell.

## 1. The 3 by 3

| | Angle 1 | Angle 2 | Angle 3 |
|---|---|---|---|
| **Audience A** | A1 | A2 | A3 |
| **Audience B** | B1 | B2 | B3 |
| **Audience C** | C1 | C2 | C3 |

Audiences are ad sets; angles are ads.

## 2. Audiences

Built from who the owner named. Targeting options are **not checked**: describe the people, not the menu.

| Audience | What it is | Example (HR managers at offices in the CBD) |
|---|---|---|
| A: the stated one | Exactly who the owner named | People in HR, near the CBD |
| B: broad, by place | Area and adult age range only | Adults near the CBD |
| C: a near neighbour | The nearest other buyer group; a suggestion | Office managers near the CBD (suggested; confirm) |

C may instead be the owner's own customer list, built by the owner; this skill never uploads one.

## 3. Angles

Each angle rests on a fact from the landing page or the owner's sentence. Name the fact beside it.

| Angle | Leads with | Needs |
|---|---|---|
| Offer and price | What it is and costs | A price on the page or in the sentence |
| Occasion or outcome | Why now: year-end, team bonding | The page or owner saying it |
| Ease | What the business handles | The page saying it |
| Proof | A rating, a count | Proof on the page; never invented |

Pick three the facts support. No price on the page: no price angle, and the gap goes in the research notes.

## 4. Structure and names

- One campaign; the objective matches where leads land (page form or WhatsApp). Objective names in Ads Manager are
  **not checked**, so describe the choice, not a menu item.
- Names carry the cell code: campaign `LK | <offer> | <Mon YYYY>`, ad set `A | <audience>`, ad `A1 | <angle>`.
- Every line says **create paused**. Round 2's ad sets stay paused until round 1 is read.

## 5. Reading the test

| When | What to look at | What to do |
|---|---|---|
| Day 2 or 3 | Is every cell spending? Any ad rejected? Any clicks? | Fix what is broken. Judge nothing else |
| Last day of the round | Spend, leads and cost per lead per cell | Pick the winner (below) |

**Winner rule (this skill's own):** the lowest cost per lead among cells with **3 or more leads**. If no cell has 3
leads, there is no winner: say so, and look at the page and the offer before the ads.

**Early stop:** only if a cell is broken (rejected, not spending), or if the owner gave a target cost per lead and a
cell has spent twice that with no lead. Without a target, no early stop.

A blank in spend or leads is "not entered", never zero (`shared/absent-is-not-zero.md`).

## 6. The test plan Sheet

One row per cell. Columns:

`Cell | Round | Audience | Angle | Fact the angle rests on | Ad set daily budget (S$) | Days | Planned spend (S$) |
utm_content | Start | Read on | Spend (S$) | Leads | Cost per lead (S$) | Decision`

- Spend, Leads, Cost per lead and Decision start blank. Round 2 rows say "winning angle" until it is known.
- Cost per lead = Spend ÷ Leads when Leads ≥ 1: `=IF(M2>0, L2/M2, "")` for row 2, given as text in a note (whether a
  formula survives a connector: **not checked**).
- Last row: total planned, budget, left over.

## 7. The tracking checklist

Each line is a tick box for the owner.

1. **Tagged links.** Every ad's link carries `utm_source`, `utm_medium` and `utm_campaign` (Google says these should
   always be used), plus `utm_content=<cell code>`. Use lower case and the same spelling every time, for example
   `?utm_source=facebook&utm_medium=paid_social&utm_campaign=<offer>-<yyyymm>&utm_content=a1`.
2. **The page loads on a phone** from the tagged link, and the tags do not break it.
3. **A test enquiry, end to end.** Submit the form (or tap the WhatsApp button) from the tagged link, and confirm it
   arrives where leads are answered.
4. **The ad platform's tracking tag** is installed and records the test enquiry. Check in the platform's own tools;
   where to look is **not checked**. This skill cannot see it from the page.
5. **A lead log.** One Sheet: date, cell code (from `utm_content`, or ask "which ad did you see?"), outcome.
6. **Who answers.** One named person replies to new leads, within a time the owner sets.
7. **WhatsApp** (if used): the chat opens with a message naming the offer (how to pre-fill it: **not checked**).
8. **Consent.** Anyone later sent marketing messages must have agreed to them, and phone numbers must be checked
   against the Do Not Call Registry before a marketing message is sent.

Nothing is turned on until lines 1 to 4 pass.
