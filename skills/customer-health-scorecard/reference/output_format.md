# Output format

Both examples use only the files in `samples/`. Today is 5 Dec 2026; the business is an invented pet groomer in
Tampines selling Full groom, Bath only and a Teeth cleaning add-on.

## A. Level 0: a bare list (`sample-bare-list.txt`)

The whole chat reply:

```
I read your list: 12 rows, with Name, Mobile and Email.

This list has names, mobiles and emails, but no visit or purchase dates, so I cannot tell who is at risk or who is
ready to buy more. Nobody on it has a recorded visit, because the list does not record visits. That says nothing
about whether they still come.

What I can tell you:
- 11 customers. Row 12 (Hui Ling Tan) has the same mobile as row 1 (Tan Hui Ling); I merged them.
- 1 has no mobile and no email (Farid H.), so cannot be reached from this list.
- 1 mobile has 7 digits and will not dial (Ahmad Y., "9123 008"). Not changed.
- 1 mobile is a Malaysian number (Joanne L., +60). Kept as written.

To rank them, I need one more column: the date each customer last visited or paid. It is usually in your booking
system's client export or your POS. Visit counts and spend as well would let me find who is ready to buy more.

Shall I make a Google Sheet of the 11 customers with an empty "Last visit" column, so you can fill it in for your
regulars? Your own list will not be changed. [yes]
```

No at-risk or ready list, no "at risk" question, no score.

## B. Level 3: dates, visits, spend and services (`sample-partial-history.txt`)

The owner said: at risk means no visit in 60 days.

### Chat summary (ten lines at most)

```
I read your list: 15 rows with first visit, last visit, visits, spend and services. Dates run from 12 Jan 2025
to 1 Dec 2026. 1 duplicate merged (Hui Ling Tan, same mobile as Tan Hui Ling): 14 customers.
2 have no last-visit date and cannot be scored.

At risk (no visit in over 60 days): 4. Lapsed (over a year): 1.
Ready for more (4+ visits, came in the last 60 days): 4. Steady: 3. Cannot be scored: 2.
```

### At risk, top of the list

| Rank | Client | Mobile | Based on |
|---|---|---|---|
| 1 | Ravi S. | …0002 | Last visit 20 Aug 2026 (107 days ago). 4 visits since 3 Mar 2026, about every 57 days |
| 2 | Jia Hao L. | …0004 | Last visit 2 Sep 2026 (94 days ago). 6 visits since 5 Jan 2026, about every 48 days |
| 3 | Daniel G. | …0010 | Last visit 30 Sep 2026 (66 days ago). No visit count, so no usual gap |
| 4 | Priya M. | …0011 | Last visit 5 Oct 2026 (61 days ago). 2 visits, 245 days apart, so this gap may be normal for her |

### Ready for more

| Rank | Client | Mobile | Based on |
|---|---|---|---|
| 1 | Hui Ling T. | …0001 | 9 visits since 10 Jan 2026, last 28 Nov 2026 (7 days ago). S$810 spent. Has not had: Teeth cleaning add-on |
| 2 | Mei Xin W. | …0012 | 8 visits since 10 Mar 2026, last 30 Nov 2026 (5 days ago). S$720 spent. Has had everything on your list |
| 3 | Nur A. | …0003 | 7 visits since 15 Feb 2026, last 1 Dec 2026 (4 days ago). S$630 spent. Has had everything on your list |
| 4 | Ahmad Y. | …0008 | 5 visits since 8 Apr 2026, last 25 Nov 2026 (10 days ago). S$350 spent. Has not had: Full groom, Teeth cleaning add-on |

Then one line each for lapsed (Joanne L., 630 days) and cannot be scored (Muthu K., Farid H.: no dates), and the
question for the yes (Step 7).

## C. The Google Sheet (after the yes)

Name: `Customer health 5 Dec 2026`. The owner's own list is never edited.

| Tab | Columns |
|---|---|
| At risk | Rank, Name, Mobile, Email (if any), Last visit, Days since, Visits, Usual gap (days), Based on, Note |
| Ready for more | Rank, Name, Mobile, Email, Visits, Last visit, Spend (S$), Has not had, Based on |
| Lapsed | Name, Mobile, Last visit, Days since, Based on |
| Steady | Name, Mobile, Last visit, Days since, Visits, Based on |
| Cannot be scored | Name, Mobile, Email, Why |
| How this was worked out | Today's date, the limit and who set it, the rules, the list's level, duplicates merged, the source file |


## D. The close

```
Created "Customer health 5 Dec 2026" in your Drive (link). Your list is unchanged.
4 at risk, 4 ready for more, 1 lapsed, 3 steady, 2 cannot be scored.
If you message at-risk or lapsed clients with an offer, that is marketing: send only to people who agreed to hear
from you, and check numbers against the Do Not Call Registry first.
Next: for ready clients with bookings this week, say "suggest add-ons for my booked clients"
(Next-Visit Upsell Prompt).
```
