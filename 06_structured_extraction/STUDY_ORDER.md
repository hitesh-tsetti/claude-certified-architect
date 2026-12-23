# Lab 06 study order

This page tells you what to read and in which order to finish Lab 06. The full guide is [README.md](README.md). It has Steps 0 to 9. You only edit two code files, `schema.py` and `main.py`. You go back and forth between them as the steps go.

## Before you start: read these once

1. [README.md](README.md): read the Objective and the Exam coverage table (tasks 4.2, 4.3, 4.4, 4.5 and 5.5).
2. [CLAUDE.md](CLAUDE.md): the coding rules your code must follow. For example:
   - Do not use f-strings to build prompts.
   - Put constants in `config.py`.
   - Assign a value to a variable before you return it.
3. README Steps 0 to 2:
   1. Open the `06_structured_extraction/` folder.
   2. Make a virtual environment: `python -m venv .venv`, then `.venv\Scripts\activate` (Windows).
   3. Copy the env file: `cp .env.example .env`. Add your Anthropic API key to `.env`.
   4. Install the packages: `pip install -r requirements.txt`.

## Step 3: look around the code (no changes yet)

Read these files in this order:

1. [schema.py](schema.py): the tool schema. Look at which fields are required and which are nullable.
2. [main.py](main.py): find `extract_invoice()` and the forced `tool_choice`.
3. [prompts/extraction_prompt.txt](prompts/extraction_prompt.txt): the prompt rules and the `{few_shot_examples}` slot.

Then run `python main.py` and try invoices `1` and `2`. In invoice 2, `vendor_phone` and `purchase_order` must come back as `null`.

## Steps 4 to 9: the TODOs

| Step | File to edit | What you add | Invoices to test |
|---|---|---|---|
| 4 | `schema.py` (TODOs near lines 55 and 128) | An `"unclear"` enum for payment terms, and an `"other"` category with a detail field | 4, 5 |
| 5 | `schema.py` (near lines 115 and 122), then `main.py` (near line 116) | `calculated_total`, `conflict_detected`, and the total check | 3 |
| 6 | `main.py` (near lines 130 and 163) | More validation checks, and a retry loop that sends the errors back to the model | 3 (retryable), 7 (not retryable) |
| 7 | `main.py` (near line 56), with the examples in [data.py](data.py) | Format the few-shot examples | Compare the output before and after |
| 8 | [batch.py](batch.py), read only | Preview the Message Batches API. Submitting is optional and costs money. | None |
| 9 | `schema.py` (near line 152), then `main.py` (near line 224) | A confidence object, then human-review routing | `a` (all invoices), then `v` (accuracy check) |

The line numbers are from the starter files. They move as you add code. To find each one, search for `TODO (Step N)`.

## How to do each step

1. Read the "Test" or "Problem" part of the step in the README.
2. Run the invoice and look at the bad output.
3. Write the fix.
4. Run the invoice again. Compare the result with "What to observe".
5. Read the "Exam concept" box. This part counts for the exam.

## If you get stuck

- [_manage/solved/](_manage/solved/) has the finished `main.py` and `schema.py`. Compare your code with them, but try each step on your own first.
- `python manage.py restart` puts all the TODOs back. It keeps your `.env` file.
- `python manage.py solve` fills in every TODO.
