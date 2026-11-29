# LLM + Google Sheets: Customer Feedback Auto-Tagger

An LLM reads customer feedback rows from a Google Sheet, tags every row (sentiment, category, priority and a short summary), and writes the tags back into the same sheet. The tags are checked against my own hand labels, and questions about the sheet are answered with row citations.

> Data note: the 30 feedback rows are hand-written by me and labelled by me. This is not real customer data.

## Problem (STAR)

- **Situation:** Customer comments pile up in a spreadsheet and somebody has to tag them by hand.
- **Task:** Tag sentiment, category and priority automatically inside the sheet, and measure how correct the tags are.
- **Action:** Used gspread to create, read and write a Google Sheet. Used Groq (gpt-oss-120b) with a JSON-only prompt, a list of allowed labels and a "Needs Review" fallback. Added question answering over the sheet where every answer must cite row numbers and the code checks that the rows exist. Compared the tags with my hand labels and tracked cost and latency.
- **Result:** 30 of 30 categories correct, 26 of 30 sentiments correct (86.7%), 0 rows sent to Needs Review, 8 rows cited with 0 wrong citations, and 1 question correctly answered with "I could not find this in the sheet".

## Results (from the executed run file)

| Check | Result |
|---|---|
| Rows tagged | 30 |
| Category accuracy | 100.0% (30/30) |
| Sentiment accuracy | 86.7% (26/30) |
| Rows marked Needs Review | 0 |
| Questions asked about the sheet | 4 |
| Answers with row citations | 3 |
| Rows cited / wrong citations | 8 / 0 |
| Fallback used (answer not in sheet) | 1 |

### Where the LLM was different from my labels

All 4 mistakes were rows I labelled Neutral. The LLM pushed them to Positive or Negative.

| Row | Feedback | My label | LLM label |
|---|---|---|---|
| 16 | Package arrived on the expected date. | Neutral | Positive |
| 24 | Subscription fee is fine, no surprise charges. | Neutral | Positive |
| 29 | Support gave me a basic answer, not much detail. | Neutral | Negative |
| 30 | Payment page loaded fine and the bill matched my cart. | Neutral | Positive |

### Questions asked about the sheet

| Question | Answer |
|---|---|
| Which rows are about late or damaged deliveries? | Rows 1 and 26 |
| What are the main complaints about the app or website? | Crashing at payment (Row 6), bad search (Row 15), cannot find invoice download (Row 23), OTP on every login (Row 28) |
| Which customers were happy with customer support? | Rows 5 and 25 |
| What is the average order value in the sheet? | I could not find this in the sheet. |

## Project update checklist

| Item | Done in this project |
|---|---|
| Evaluation and accuracy | Tags compared with hand labels, confusion tables and list of mistakes |
| Source citations | Every answer cites row numbers and the code checks that each cited row exists |
| Cost and latency tracking | Every LLM call is logged (seconds and tokens) |
| Fallbacks when the model does not know | Labels outside the allowed list become "Needs Review", and unknown questions get "I could not find this in the sheet" |

## Cost and latency (main run, 35 LLM calls)

- Average latency per call: 0.68 sec, slowest call: 3.41 sec
- Tokens: 8,085 in and 2,624 out
- Estimated cost at paid rates: about $0.0028 in total (about $0.00009 per feedback row). Free tier cost is $0. Prices in the notebook are assumed rates, so check the Groq pricing page.

## Things to know

- Only 30 rows, so one wrong row moves sentiment accuracy by about 3 points.
- The LLM was weakest on mild, factual Neutral comments.
- The LLM sometimes writes a special no-break space between "Row" and the number. A normal-space search found no citations, so the citation parser now uses `\s`.

## How to run

1. Open `llm_google_sheets.ipynb` in Google Colab.
2. Get a free Groq API key from console.groq.com.
3. Run all cells in order. Allow the Google sign-in popup (it is needed to create the sheet) and paste the Groq key when asked.
4. A sheet called "LLM Feedback Tagger Demo" is created in your Google Drive with the LLM columns and a Metrics tab.

## Files

- `llm_google_sheets.ipynb` - executed notebook
- `requirements.txt` - libraries used

## Tech stack

Python, pandas, gspread, OpenAI Python client pointed at Groq, gpt-oss-120b, Google Colab

## About me

Akshat Kesharwani - Data Analyst and Data Scientist (fresher)

- Portfolio: https://akshatkesharwani-info.github.io/
- GitHub: https://github.com/akshatkesharwani-info
