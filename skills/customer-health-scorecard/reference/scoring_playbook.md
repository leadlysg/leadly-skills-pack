# Scoring playbook: groups, ranking and the "Based on" line

Read this at Step 5. Every customer gets exactly one group, one rank within it (where the group is ranked) and one
"Based on" line. Work it out with code, so the same list always gives the same result.

## 1. The groups, in the order they are decided

Let `days` be today's date minus the last-visit date, and `limit` the owner's at-risk number.

| Order | Group | Rule |
|---|---|---|
| 1 | Cannot be scored | No usable last-visit date |
| 2 | Lapsed | `days` > 365 |
| 3 | At risk | `days` > `limit` |
| 4 | Ready for more | `days` ≤ `limit` and visits ≥ 4 (level 2 and up) |
| 5 | Steady | Everyone else with a date |

At level 1 there is no visit count, so group 4 does not exist: everyone within the limit is "steady", and the summary
says "ready for more needs a visit count; your list has none".

## 2. Ranking within a group

| Group | Ranked by | Ties |
|---|---|---|
| At risk | `days`, longest first | More visits first, then name A to Z |
| Lapsed | `days`, longest first | Name A to Z |
| Ready for more | Visits, most first | Higher spend first, then name A to Z |
| Steady | Not ranked; listed by `days`, shortest first | Name A to Z |
| Cannot be scored | Not ranked; listed in file order | — |

No points and no weights. The rank must be checkable by reading two numbers.

## 3. The "Based on" line

Every customer has one, built only from columns in the list. Templates:

**At risk, with a usual gap**

```
Last visit 20 Aug 2026 (107 days ago). 4 visits since 3 Mar 2026, about every 57 days.
```

**At risk, usual gap longer than the limit**

```
Last visit 5 Oct 2026 (61 days ago). 2 visits, 245 days apart, so this gap may be normal for her.
```

**At risk, last date only**

```
Last visit 30 Sep 2026 (66 days ago). No visit count, so no usual gap.
```

**Lapsed**

```
Last visit 15 Mar 2025 (630 days ago). Over a year: a win-back, not a save.
```

**Ready for more (level 3)**

```
9 visits since 10 Jan 2026, last on 28 Nov 2026 (7 days ago). S$810 spent. Has not had: Teeth cleaning add-on.
```

**Steady**

```
Last visit 20 Oct 2026 (46 days ago). 1 visit so far.
```

**Cannot be scored**

```
No last-visit date in your list.
```

Rules for the line:

- Dates as `20 Aug 2026`; money as `S$810` (`shared/singapore-formats.md`).
- "About every N days" is rounded to whole days and only given with 2 or more visits.
- Spend is shown as written in the list. Never estimate it from visits.
- "Has not had" lists only items from the owner's own list of what they sell, and only at level 3. If the client has
  had everything listed, write "Has had everything on your list."

## 4. Notes the skill adds

| Situation | Note |
|---|---|
| Usual gap is longer than the limit | "By your rule at risk; her own gap is longer, so this may be normal for her." The client stays in the at-risk group; the owner decides |
| Last visit date in the future | "Date is after today; not used." Client goes to cannot be scored |
| Merged duplicate | "Merged with row 15 (same mobile)." |
| No phone and no email | "No way to reach in this list." |
| HubSpot "Last activity date" used | Every line says "last logged activity" instead of "last visit" |

## 5. The wording of the summary

```
14 customers (15 rows; 1 duplicate merged).
At risk (no visit in over 60 days): 4. Lapsed (over a year): 1.
Ready for more (4+ visits, came in the last 60 days): 4. Steady: 3.
Cannot be scored (no last-visit date): 2.
```

Never use "churn score", "health score 72", percentages of risk, or colours without the facts beside them. Never say
"will leave" or "is about to leave": the list shows a gap, not an intention.

## 6. What the skill does not suggest

The scorecard ranks; it does not message anyone. It may say in one line what each group is for ("At risk: worth a
call or a personal message this week"), and nothing more specific. Any message to these clients is the owner's, and
if it carries an offer it is marketing: consent first, and a Do Not Call Registry check before sending.

## 7. Checking the result before showing it

- The groups add up to the customer count after merging.
- Every "Based on" date appears in the source row.
- No customer without a date is in a ranked group.
- No one is "ready for more" at level 1.
