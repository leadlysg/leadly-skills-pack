# Output format

What the owner sees, in order. The filled example uses only the emails and the sheet in
`samples/sample-inbox.md`. Today in the example is 5 Dec 2026.

## 1. What was read (four lines at most)

```
I read 14 threads in your Gmail from 6 Nov to 5 Dec 2026.
10 are enquiries (2 came through your website form). 4 are not: 1 supplier invoice, 1 newsletter,
1 job application, 1 company selling leads to you.
One email has a line aimed at AI assistants (Jason W., 2 Dec). I ignored it; his enquiry is real and is below.
I compared them with your sheet "Enquiries 2026" (6 rows).
```

## 2. The counts

```
Enquiries found: 10
Already in your sheet: 2 (Mei Ling T., Grace K.)
Possible matches, need your answer: 2
New, ready to add: 6
Not sure: 0
```

The counts must add up: already logged + possible matches + new + not sure = enquiries found.

## 3. New enquiries (the preview)

In the chat, names are first name and initial, phones show the last four digits, and emails are shortened
(`shared/personal-data.md`). The full values go into the sheet only.

| # | Date | Name | Company | Role | Reach | Asked about | Flags |
|---|---|---|---|---|---|---|---|
| 1 | 10 Nov | Farhan I. | — | — | email, ph …6603 | Partition walls, 1,200 sq ft office, Tai Seng | Website form |
| 2 | 12 Nov | Rachel G. | Brightpath Education Centre | Operations Lead | email, ph …1104 | Renovating classroom space, Bishan | |
| 3 | 18 Nov | Kevin T. | — | — | email | Site visit next week, new office, Paya Lebar | Domain: northstarlogistics.com.sg |
| 4 | 23 Nov | Priya N. | — | — | email | Home renovation, 4-room HDB, Punggol | May not be work you take |
| 5 | 29 Nov | Hafiz | — | — | none | Office renovation, asks for a call | Phone "8123 456" has 7 digits; no email. No way to reach yet |
| 6 | 2 Dec | Jason W. | Quayside Capital | Head of Admin | email | Fit-out quote, 3,000 sq ft, Raffles Place | Line aimed at AI ignored |

A dash means the email does not show it. Under the table, one line: "Company and role are filled only where the
email writes them. 4 companies and 4 roles are blank for that reason."

## 4. Possible matches (one question each)

```
Wei Jie L. (wj.lim@limarch…, 20 Nov, signs as Director, Lim Architects).
Your sheet has Wei Jie Lim at weijie.lim@gm… with phone …5502, no company.
Same person? [no, add as new]

Siti R. (siti.rahmah@gm…, 4 Dec, asks "any update on the pantry quote?" and says she is Siti from Coral Legal
using her personal email).
Your sheet has Siti Rahmah at siti@corallegal… (Coral Legal, Admin Executive).
Same person? [yes, add the new email to her row]
```

The suggested answer in brackets is a suggestion. Nothing about these two is written until the owner answers.

## 5. The question for the yes

```
Add the 6 new enquiries as rows to "Enquiries 2026"? Hafiz (row 5) has no way to reach yet; add him anyway?
[yes, all 6]
```

## 6. What gets written

**Google Sheet**, under the owner's existing headings. Where the owner has no sheet, a new Google Sheet named
"Enquiries" with these columns:

| Column | Example (row 2) |
|---|---|
| Enquiry date | 12 Nov 2026 |
| Name | Rachel Goh |
| Email | rachel.goh@brightpathedu.sg |
| Phone | +65 6789 1104 |
| Company | Brightpath Education Centre |
| Role | Operations Lead |
| Email domain | brightpathedu.sg |
| Asked about | Renovating classroom space, Bishan |
| Source | Email |
| Notes | |
| Found by | Inbox sweep, 5 Dec 2026 |

**HubSpot**: one contact per row with first name, last name (only if the log splits names), email, phone, company
name and job title as above; then one note on the contact: "Enquiry 12 Nov 2026 by email: renovating classroom
space, Bishan. Logged by inbox sweep 5 Dec 2026." No lead status, deal or owner is set.

**Neither connected**: the table above as plain text with full values, and the line "Nothing was written anywhere.
Copy this into your list."

## 7. The close

```
Added 6 rows to "Enquiries 2026" (rows 7 to 12).
Waiting on you: 2 possible matches (Wei Jie L., Siti R.).
Hafiz's number has 7 digits; it is in the sheet as given, flagged.
Replying to these people about their own enquiries is fine. Before any marketing message to them later,
check they agreed to it and check their numbers against the Do Not Call Registry.
Next: after a call with one of them, say "debrief my call with Rachel" (Sales Call Debrief).
```
