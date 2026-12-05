# Field rules: how each field is filled, and when it stays blank

Read this at Step 5. The rule behind every line: **a field is filled only from words in the email**. A blank is "not
in the email", never "unknown, so I guessed" (`shared/absent-is-not-zero.md`).

## The fields

| Field | Filled from | Stays blank when |
|---|---|---|
| Name | The form's name field; the sender's display name; the signature | Only an address is shown (`hello@...`). Use the address in the notes, not as a name |
| Email | The form's email field; the sender's address (not for form notifications) | The form left it empty |
| Phone | The form's phone field; a number in the body or signature | No number is written |
| Company | A form field; the signature; a sentence that names it ("our office at Quayside Capital") | Only the email domain hints at it |
| Role | A form field; the signature; a sentence ("I'm the office manager") | Not written |
| Email domain | The part after @, for business domains only | A free address (gmail.com, outlook.com, yahoo.com, hotmail.com, icloud.com) |
| Enquiry date | The date of the first message in the thread | Never blank: every email has a date |
| Asked about | A short summary in the owner's words, with key numbers kept (size, place, timing) | Never blank: if it is blank, it was not an enquiry |
| Source | "Email" or "Website form" | — |
| Notes | Flags and context: "wrote twice", "phone has 7 digits", "asks for home renovation" | Nothing to note |

## Company and role: the strict rule

Write the company or role only if the email shows the words. Copy them as written, tidying capital letters only.

| The email shows | Company | Role |
|---|---|---|
| Signature: "Rachel Goh, Operations Lead, Brightpath Education Centre" | Brightpath Education Centre | Operations Lead |
| `kevin@northstarlogistics.com.sg`, signed "Thanks, Kevin" | (blank) | (blank) |
| Form field "Company: -" | (blank) | (blank) |
| "I handle admin for our 20-person team" | (blank) | (blank: "handles admin" goes in notes, it is not a title) |
| "Jason Wee, Head of Admin, Quayside Capital" | Quayside Capital | Head of Admin |
| A logo image in the signature with no text | (blank) | (blank) |

Why the domain is not a company: `northstarlogistics.com.sg` may be the company's name, an old brand, a parent
group, or a shared mailbox host. Writing "Northstar Logistics" turns a hint into a fact the owner will later trust.
The domain goes in its own column, so the owner has the hint without the guess.

Never look a person or company up to fill a gap: not on the web, not on LinkedIn, not in a business directory
(`shared/personal-data.md`).

## Names

- Keep the name as written, with tidy capitals (`rachel goh` becomes `Rachel Goh`). Keep `s/o`, `d/o`, `bin`,
  `binte` in lower case.
- Do not split into first and last name unless the log already has separate columns. If it does and the split is
  not obvious (`Nurul Huda binte Ahmad`), put the whole name in the first-name column and flag it.
- A first name only ("Hafiz") stays a first name only. Do not borrow a surname from the email address.

## Phone numbers

Follow `shared/singapore-formats.md`. Tidy to `+65 9345 6603`. A number with the wrong count of digits, or a first
digit other than 3, 6, 8 or 9, is written as given and flagged "will not dial: 7 digits". Never add, drop or change a
digit. A `+60` number is kept and flagged "not a Singapore number".

## Emails

Lower case, spaces removed. A likely typo (`gmial.com`) is flagged, not fixed.

## What they asked about

One line, under 20 words, in plain words, keeping the facts that matter for a quote: size, place, timing, quantity.
"Partition walls, 1,200 sq ft office, Tai Seng." Do not add what they did not say ("urgent", "big budget").

## No way to reach

If an enquiry has neither a valid email nor a valid phone number, it is still listed as new, flagged "no way to
reach yet", and the owner decides whether to log it. The usual case is a form with only a name and a broken number.
The owner may still be able to reply to the form notification itself; say so only if the form tool shows a reply
address in the email.

## When the log has columns this skill does not fill

Leave them empty. Do not set a lead status, a deal stage, an owner or a lifecycle stage in HubSpot. Those are the
owner's decisions, and the email does not say them. The one exception: if the owner tells the skill to set a value
for all new contacts ("set lead status to New"), use exactly that value.
