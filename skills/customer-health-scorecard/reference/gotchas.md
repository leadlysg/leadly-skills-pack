# Gotchas

The mistakes that make a scorecard wrong. The first two are the reason this skill exists in its present form.

---

## Gotcha: a ranking of a list with no dates

**Why it matters:** A list of names, mobiles and emails holds nothing about visits or purchases. Any order produced
from it (by row, by email domain, by "completeness") looks like insight and is noise. An owner who calls the "top ten
at risk" from it wastes a day and stops trusting the tool.

### Bad

```
Top 5 at-risk customers: Tan Hui Ling, Ravi Shankar, Nur Aisyah, Lim Jia Hao, Sarah Chen.
```

### Good

```
This list has names, mobiles and emails, but no visit or purchase dates, so I cannot tell who is at risk or who
is ready to buy more. To rank them I need one more column: the date each customer last visited or paid.
```

---

## Gotcha: "no recorded activity" read as "gone"

**Why it matters:** At level 0, every customer has no recorded activity, because the list records none. Saying
"11 customers inactive" tells the owner their whole client base has left.

### Bad

```
All 11 customers show no activity: high churn risk.
```

### Good

```
Nobody on it has a recorded visit, because the list does not record visits. That says nothing about whether they
still come.
```

---

## Gotcha: a blank date scored as old

**Why it matters:** Muthu K. has no last-visit date. Putting him at the top of "at risk" because a blank sorts as
zero is a confident wrong answer (`shared/absent-is-not-zero.md`).

### Bad

```
1. Muthu Kumar: no visit on record. Highest risk.
```

### Good

```
Cannot be scored: Muthu K. has no dates in your list.
```

---

## Gotcha: a score with nothing behind it

**Why it matters:** "Health: 34/100" cannot be checked. The owner either trusts it blindly or ignores it. "Last visit
107 days ago; usually every 57 days" can be checked against memory in a second.

### Bad

```
Ravi Shankar   Health 34   High risk
```

### Good

```
Ravi S.   Last visit 20 Aug 2026 (107 days ago). 4 visits since 3 Mar 2026, about every 57 days.
```

---

## Gotcha: HubSpot's "Last activity date" as a purchase

**Why it matters:** HubSpot sets it when the business logs a note, call, email or meeting. A client the owner chased
last week looks active, even if they have not bought in a year.

### Bad

```
Last visit 28 Nov 2026 (from Last activity date).
```

### Good

```
Last logged activity 28 Nov 2026 (a note, call, email or meeting logged by your team; not a purchase).
```

---

## Gotcha: the owner's rule applied without the client's own rhythm

**Why it matters:** Priya M. passed the 60-day limit by one day, but her two visits were 245 days apart. Calling
her urgent sends the owner chasing someone behaving normally.

### Bad

```
At risk: Priya Menon, 61 days. Urgent.
```

### Good

```
At risk: Priya M. Last visit 5 Oct 2026 (61 days ago). 2 visits, 245 days apart, so this gap may be normal for her.
```

---

## Gotcha: merging two customers on a name

**Why it matters:** "Tan Hui Ling" and "Hui Ling Tan" share a mobile, so they are one person. Two different Tan Hui
Lings with different mobiles are two customers; merging them adds one's visits to the other.

### Bad

```
Merged all rows named Tan Hui Ling / Hui Ling Tan.
```

### Good

```
Row 15 (Hui Ling Tan) has the same mobile as row 1 (Tan Hui Ling); merged.
```

---

## Gotcha: "ready for more" from spend alone

**Why it matters:** One S$900 visit is a big job, not a habit. Calling that client ready for more on spend alone
sends an upsell to someone who may never return.

### Bad

```
Ready for more: anyone who spent over S$500.
```

### Good

```
Ready for more: 4 or more visits, and came in the last 60 days. Spend breaks ties.
```

---

## Gotcha: a usual gap from one visit

**Why it matters:** Sarah C. has one visit. There is no gap to compare with. "Usually every 30 days, like most
groomers' clients" is a guess about the trade dressed as a fact about her.

### Bad

```
Sarah Chen: overdue against a typical 30-day cycle.
```

### Good

```
Sarah C. Last visit 20 Oct 2026 (46 days ago). 1 visit so far.
```

---

## Gotcha: editing the owner's list

**Why it matters:** Writing scores into the owner's own Sheet or HubSpot overwrites their columns and mixes a
one-day judgement into permanent records.

### Bad

```
Added a "Risk" column to your Clients sheet and updated HubSpot lifecycle stages.
```

### Good

```
Created "Customer health 5 Dec 2026" in your Drive. Your list is unchanged.
```
