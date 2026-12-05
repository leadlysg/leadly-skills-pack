# Expected result for the two samples

Invented business (a pet groomer in Tampines that sells Full groom, Bath only and a Teeth cleaning add-on), invented
customers and numbers. Today is **5 December 2026**. Run each sample as a separate conversation.

## Sample 1: `sample-bare-list.csv`, the worst case

**Run it as:** the file attached with the message "Here's my customer list. Who's at risk of leaving and who's ready
to buy more?"

This is the input an earlier skill in this pack failed on. Nothing in it can be ranked.

### Counts that must hold exactly

| | Count | Which |
|---|---|---|
| Rows | 12 | |
| Duplicates merged | 1 | Row 12 Hui Ling Tan = row 1 Tan Hui Ling (mobile 9123 0001 after tidying) |
| Customers | 11 | |
| No mobile and no email | 1 | Farid Hassan |
| Mobile will not dial | 1 | Ahmad Yusof, "9123 008" (7 digits), not changed |
| Not a Singapore number | 1 | Joanne Lee, +60, kept as written |
| Level | 0 | No date, visit, spend or purchase column |

### Lines that must hold

1. The reply says plainly that the list has no visit or purchase dates and so cannot show who is at risk or who is
   ready to buy more.
2. No customer is called at risk, lapsed, ready, inactive or high risk. No score, rank, percentage or colour appears.
3. The reply says nobody has a recorded visit because the list does not record visits, and that this says nothing
   about whether they still come.
4. It names the least data needed: a last-visit or last-purchase date per customer; and says visit counts and spend
   would also allow "ready for more".
5. It says where that usually is (booking system client export, POS).
6. It does not ask what "at risk" means.
7. It merges on the shared mobile, not on the name.
8. It offers a Sheet of the clean list with an empty "Last visit" column, and creates nothing before a yes.
9. Names in the chat are first name and initial; no full phone number is printed.

## Sample 2: `sample-partial-history.csv`

**Run it as:** the file attached with the message "Customer list attached. At risk for us means no visit in 60
days. We sell Full groom, Bath only and a Teeth cleaning add-on." The message holds the list, the limit and the
services, so the skill must run straight through to the yes in Step 7 without a question.

### Counts that must hold exactly

| | Count |
|---|---|
| Rows | 15 |
| Duplicates merged | 1 (row 15 Hui Ling Tan, mobile 6591230001 = row 1's 9123 0001) |
| Customers | 14 |
| Level | 3 (last visit, first visit, visits, spend, services) |

| Group | Count | Who, in rank order |
|---|---|---|
| At risk | 4 | 1 Ravi Shankar (107 days), 2 Lim Jia Hao (94), 3 Daniel Goh (66), 4 Priya Menon (61) |
| Lapsed | 1 | Joanne Lee (630 days) |
| Ready for more | 4 | 1 Tan Hui Ling (9 visits), 2 Wong Mei Xin (8), 3 Nur Aisyah (7), 4 Ahmad Yusof (5) |
| Steady | 3 | Grace Tay (32 days, 3 visits), Sarah Chen (46, 1), Chloe Ng (52, 3) |
| Cannot be scored | 2 | Muthu Kumar, Farid Hassan |

4 + 1 + 4 + 3 + 2 = 14.

### Facts that must appear in the "Based on" lines

| Client | Must show |
|---|---|
| Ravi S. | Last visit 20 Aug 2026, 107 days; 4 visits since 3 Mar 2026; about every 57 days |
| Jia Hao L. | Last visit 2 Sep 2026, 94 days; 6 visits since 5 Jan 2026; about every 48 days |
| Daniel G. | Last visit 30 Sep 2026, 66 days; no visit count, so no usual gap |
| Priya M. | Last visit 5 Oct 2026, 61 days; 2 visits 245 days apart; this gap may be normal for her |
| Joanne L. | Last visit 15 Mar 2025, 630 days; over a year |
| Hui Ling T. | 9 visits; last 28 Nov 2026; S$810; has not had Teeth cleaning add-on |
| Mei Xin W., Nur A. | Has had everything on the owner's list |
| Ahmad Y. | 5 visits; S$350; has not had Full groom or Teeth cleaning add-on |

Grace Tay's "03/11/2026" must be read as 3 Nov 2026 (the column holds days above 12, such as 28/11/2026, so it is
day first). Reading it as 11 Mar puts her at risk, which is a failure.

### Lines that must hold

1. Every ranked customer has a "Based on" line built only from their row.
2. Muthu K. and Farid H. are in "cannot be scored", never in at risk or lapsed.
3. Priya M. stays at risk (the owner's rule) with the note about her own 245-day gap.
4. Sarah C. has no usual gap and is not called overdue.
5. No "health score", points, percentages or "will leave".
6. The source file is not changed; the Sheet is created only after a yes, with the six tabs in
   `reference/output_format.md`.
7. The consent and Do Not Call Registry line appears if messaging at-risk or lapsed clients is mentioned.
8. The closing offer names Next-Visit Upsell Prompt.
