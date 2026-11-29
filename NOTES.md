# Notes for the next session

## Due by Friday

`src/due-by-friday.ts` lists every open invoice whose due date is on or before a cutoff date, sorted by due date, then prints the count and the total. `py/brightline_ap/due_by_friday.py` is the same script in Python.

Run it with `npm run due -- 2027-03-05`, or `npm run due:py -- 2027-03-05` in Python. The cutoff comes from the command line, never the system clock.

Rules:

- Paid invoices are left out.
- Late invoices are kept. "Due by Friday" includes them.
- When `due_date` is empty, the due date is `invoice_date` plus the days in `terms`. "Net 30" is 30 days. "Due on receipt" is 0 days.

For the cutoff 2027-03-05 the answer is 8 invoices, $19,229.53.

## Rules behind Friday's list

Every rule the Python script uses to decide which invoices are on the list. Line numbers are in `py/brightline_ap/due_by_friday.py`. The examples are from `data/invoices.csv`, with the cutoff 2027-03-05.

| # | Rule | Line of code | Invoice it decides |
| --- | --- | --- | --- |
| 1 | An invoice that is not open is left out. | L39 `if status != "open": continue` | INV-8309 is `paid`. Its due date of 2027-02-28 would otherwise qualify, but it is dropped. |
| 2 | If `due_date` is empty, use the invoice date plus the days in the terms. | L41 `due_date = due or add_days(invoice_date, terms_days(terms))` | INV-8305 has no due date. 2027-02-03 + 30 days is 2027-03-05, so it is on the list. |
| 3 | "Due on receipt" means 0 days, and "Net N" means N days. | L32 `return 0 if terms == "Due on receipt" else int(terms.split(" ")[1])` | INV-8308 has no due date and is Net 15. 2027-02-19 + 15 is 2027-03-06, after the cutoff, so it is left off. |
| 4 | An invoice is included if it is due on or before the cutoff, so the cutoff day itself counts. | L42 `if due_date <= cutoff:` | INV-8312 is due exactly 2027-03-05 and is on the list. INV-8303, due 2027-03-06, is not. |
| 5 | Late invoices are kept, because there is no lower bound on the due date. | L42, the same comparison | INV-8304 was due 2027-02-26 and is on the list. |
| 6 | The list is sorted by due date, then by invoice number. | L46 `sorted(found, key=lambda r: (r["due"], r["number"]))` | INV-8301, INV-8302 and INV-8314 are all due 2027-03-03. They print in invoice-number order. |

### Nobody chose these yet

The script decides each of these, but no rule in AGENTS.md or this file states it.

1. **Any status other than exactly `open` is excluded** (L39). The rule above only says paid invoices are left out. A status like `void`, `disputed`, `Open` or an empty one is also dropped, silently. Example: a row `INV-8316,V001,2027-02-15,2027-03-02,Net 15,150000,Open` would vanish from the list, with no error. The data today only has `open` and `paid`.
2. **The tie-break by invoice number** (L46). The rules only say "sorted by due date".
3. **Terms other than "Due on receipt" or "Net N" crash the script** (L32). Something like "2/10 Net 30", or empty terms, raises an error. The terms are only read when `due_date` is empty.
4. **A filled-in `due_date` is trusted over the terms** (L41). It is never checked against the invoice date and terms.
5. **Dates are compared as plain text** (L42). That only works for valid ISO dates. The cutoff is never validated, so `2027-3-5` would give wrong results without an error.
6. **A vendor missing from `vendors.csv` crashes the run** (L44 `names[vendor_id]`). This only happens for invoices that pass the filters, and it kills the whole list.
7. **Rows must have exactly 7 comma-separated columns** (L23 and L38). There is no handling for quoted commas, blank lines in the middle of the file, or short rows. The first line is always dropped as a header.
8. **Duplicate invoice numbers and negative amounts are kept** (L44). There is no de-duplication, and a credit memo with a negative `amount_cents` would be listed and subtracted from the total.
9. **No whitespace trimming.** `" open"` or `"Net 30 "` would not match.
10. **Lines are split with `splitlines()`, not `\r?\n`** (L23). AGENTS.md says to split on `\r?\n`. Windows line endings work, but `splitlines()` also splits on other characters.
