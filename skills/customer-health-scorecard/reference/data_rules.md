# Data rules: what the list holds, and the least data needed before judging

Read this at Steps 2 and 3. The rule: **say what the list can support before producing anything that looks like a
score.** A list of names, mobiles and emails supports none.

## 1. Recognising columns

| Taken as | Header words that suggest it | Check |
|---|---|---|
| Name | name, client, customer, full name | Text |
| Phone | mobile, phone, HP, contact, WhatsApp | Digits; tidy per `shared/singapore-formats.md` |
| Email | email, e-mail | Has an @ |
| Last visit | last visit, last appointment, last booking, last purchase, last order, last seen | A date |
| First visit | first visit, client since, joined, created | A date |
| Visits | visits, no. of visits, bookings, appointments, orders | A whole number |
| Spend | total spend, spent, revenue, lifetime value, sales | A number; currency from the header or the owner |
| Services | services, items, products, treatments | Text |
| Last logged activity | Last activity date, Last contacted (HubSpot) | Not a purchase (`data_sources.md`) |

"Created" or "Create date" in a CRM is when the record was made, which may be the day of an import, not the first
visit. Use it as a first visit only if the owner confirms.

If an unclear column would change the level, ask about that one column.

## 2. Dates

- Day first: `03/11/2026` is 3 November 2026 (`shared/singapore-formats.md`).
- If a column holds a date with a day above 12 (`28/11/2026`), the whole column is day first.
- If none settles it, ask once.
- A date in the future, or before the business opened, is flagged, not used.

## 3. The four levels

Count, for the customers after merging duplicates, how many have each kind of fact. Then decide the level:

| Level | Needs | Can say | Cannot say |
|---|---|---|---|
| 0 | No usable last-visit or purchase date for anyone | How many customers, duplicates, rows with no way to reach | Anything about risk or readiness |
| 1 | A last-visit or purchase date for some or all customers | Days since each one last came; who passed the owner's limit | How often anyone usually comes; who is ready for more |
| 2 | Level 1, plus visit count with a first-visit date, or a visit history | Each client's usual gap; who is overdue against their own habit; who comes often | What they have or have not bought |
| 3 | Level 2, plus spend or services bought | What each frequent client has not yet bought from the owner's list | — |

Customers without a date are listed as "cannot be scored". If fewer than half have a date, say so in the first
line: "Only 9 of 40 customers have a last-visit date. The ranking covers those 9; the other 31 cannot be
scored."

A HubSpot "Last activity date" alone gives level 1, labelled "last logged activity". Say once that it measures the
business's activity, not the client's purchases.

## 4. Level 0: what to say and what to give

Say plainly, before anything else:

```
This list has names, mobiles and emails, but no visit or purchase dates, so I cannot tell who is at risk or who
is ready to buy more. Nobody on it has a recorded visit, because the list does not record visits. That says
nothing about whether they still come.
```

Then give what is true:

- the number of customers after duplicates, and which rows were merged (on phone or email);
- rows with no phone and no email (cannot be reached);
- numbers that will not dial, and numbers from another country (flagged, not changed);
- the one column that would unlock a ranking, and where it usually lives: "a last-visit date, from your booking
  system's client export or your POS";
- an offer of a Sheet of the clean list with an empty "Last visit" column to fill in.

Do not ask what "at risk" means at level 0. Do not mark anyone at risk, lapsed or ready. Do not rank by the order of
rows, by the email domain, or by anything else that is not a visit or a purchase.

## 5. What never counts as activity

A blank (`shared/absent-is-not-zero.md`), the row's position in the file, a record's created date, newsletter opens,
and the email domain, name or area of a customer. None of them is a visit or a purchase.

## 6. Thresholds the skill uses

| Threshold | Value | Why |
|---|---|---|
| At-risk limit | The owner's number; 60 days if they say "use defaults" | The owner knows their trade's rhythm |
| Lapsed | More than 365 days since the last visit | After a year, saving becomes winning back |
| Ready for more | 4 or more visits, last visit within the limit | Four visits is a habit, not a trial |
| Usual gap | (last visit − first visit) ÷ (visits − 1), whole days, only with 2 or more visits | One visit has no gap |

They are shown in the Sheet's "How this was worked out" tab.
