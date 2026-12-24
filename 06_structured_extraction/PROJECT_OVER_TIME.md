# Lab 06: project over time

This lab uses Claude to turn invoices into structured data. It started with 7 text invoices. I then added 2 utility bills as PDF files (Consumers Energy and DTE Energy), and they showed problems that the text invoices did not show.

The two bills are not in this repository because they hold account details.

## Timeline

| Order | Date | What happened | Commit |
|---|---|---|---|
| 1 | 2026-03-30 | Starter code with TODOs | `7fe8f04` |
| 2 | 2026-12-23 | Completed the lab: schema, validation, retry, examples and review routing | `ff543b3` |
| 3 | 2026-12-24 | Added PDF support and let `invoice_date` be `null` | `b0813bc` |
| 4 | 2026-12-24 | Ran the 2 PDF bills and compared the results with the bills | none |
| 5 | 2026-12-24 | Fixed the invented invoice date | `425d782` |
| 6 | 2026-12-24 | Added this project log | `0fd242c` |
| 7 | 2026-12-24 | Merged the lab work into `main` through a pull request | none |

## Problems from the 2 PDF bills

The rows are in the order in which the problems came up.

| # | Problem | What it showed | Status |
|---|---|---|---|
| 1 | The program listed and read only `.txt` files. | The code assumed one input format. | Fixed with `pypdf`. It reads the text layer only, so a scanned bill still needs OCR. |
| 2 | `pypdf` was not installed. | A new dependency must be installed, not only added to `requirements.txt`. | Fixed with `pip install -r requirements.txt`. |
| 3 | The API returned `401 invalid x-api-key`, although the key in `.env` worked. | An old `ANTHROPIC_API_KEY` in the terminal overrode `.env`, because `load_dotenv()` does not replace existing variables. | Worked around by removing the variable. The code is unchanged. |
| 4 | Claude returned `2026-12-26` as the Consumers invoice date. The bill prints no such date, only the code `12/26`. | A correct format does not prove a correct value. The validation checks only the format. | Fixed. The prompt and the schema now require a printed day, month and year. |
| 5 | A credit of `-1.03` has a positive unit price (`0.1245`). | No check compares quantity × unit price with the line amount. | Open |
| 6 | In some runs, sales tax is a line item and is also in `tax_amount`. | The schema does not say where tax belongs, so a program can count it twice. | Open |
| 7 | The DTE `invoice_number` is a reference number with no label. | The schema does not say what to do with an unlabeled number. | Open |
| 8 | The DTE `subtotal` is calculated, not printed on the bill. | The model can fill a field with its own arithmetic. | Open |
| 9 | Both bills are on automatic payment, and `payment_terms` has no value for that. Both got `unclear`. | The list of allowed values came from business invoices and does not fit utility bills well. | Open |
| 10 | Both bills went to `human_review`, partly because of minor notes in `flags`. | The routing counts flags and ignores how serious they are. It also ignores validation errors. | Open |
| 11 | The `v` option does not check the 2 bills. | They have no entry in the answer key (`LABELED_VALIDATIONS`). | Open |
| 12 | The "anonymized" bills still held account details. | A number that looks masked on screen can still be in the PDF text. | Bills kept out of the repository. The files still need proper redaction. |

## The invoice date fix

Before the fix, Claude built a full date from a month and a year.

1. One new sentence in the prompt did not help: 3 of 3 runs still returned `2026-12-26`.
2. A clearer field description in [schema.py](schema.py), together with that sentence, returned `null` in 3 of 3 runs.
3. The DTE bill kept its date (`2026-12-21`) in 3 of 3 runs.

The program now reports the missing date, does not retry and sends the bill to `human_review`.
