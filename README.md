# CSV Doctor

Diagnose and clean a messy CSV in seconds, entirely in your browser.

**Live demo: [csv-doctor-eight.vercel.app](https://csv-doctor-eight.vercel.app)**

![CSV Doctor: a health score of 37 out of 100 for a messy sample file](og.png)

Drop in a CSV and CSV Doctor gives you:

- **A health score (0–100)** with every issue ranked High, Medium or Low, filterable by severity or by column
- **Column profiles**: inferred type, missing values, distinct counts, histograms for numeric columns and top values for text
- **A before-and-after view** of your data, with every changed, blanked or flagged cell highlighted and removed duplicates struck through
- **A ready-to-run pandas script** written for *your* file's problems, with syntax highlighting
- **A cleaned CSV** and the script, to copy or download
- **A Markdown report** to paste into a ticket, email or pull request

No data is uploaded. Parsing, profiling and cleaning all happen client-side in plain JavaScript, so it's safe to use with files you can't share.

## What it detects

| Problem | Example | What the fix does |
|---|---|---|
| Disguised missing values | `N/A`, `null`, `-`, `?` | Turns them into real missing values |
| Numbers stored as text | `₹1,250`, `12%`, `Rs. 900` | Strips symbols and commas, converts to numbers |
| Non-numeric junk in number columns | `two thousand` | Blanks it and reports it |
| Mixed date formats | `2026-11-02`, `03/11/2026`, `5 Nov 2026` | Converts all to ISO `YYYY-MM-DD` (day-first or month-first toggle) |
| Inconsistent casing | `Delhi` / `DELHI` / `delhi` | Maps each to its most common spelling |
| Stray whitespace | `" Rohan Das "` | Trims and collapses spaces |
| Exact duplicate rows | | Drops them, keeping the first |
| Duplicate IDs on different rows | `order_id` 1010 twice | Reports them for review before joins |
| Outliers (1.5 × IQR) | `999999` in an amount column | Adds a `<column>_outlier` flag, never deletes |
| Empty and constant columns | `notes`, `currency = INR` | Drops empty columns, flags constant ones |
| Messy headers, ragged rows | `" City "`, extra fields | snake_case names, padded or trimmed rows |

The delimiter (comma, semicolon, tab or pipe) is detected automatically, and quoted fields with commas or line breaks are handled.

## Run it

It's a single static file with no build step and no dependencies.

```bash
git clone https://github.com/J0yprajwith/csv-doctor.git
cd csv-doctor
python -m http.server 8000
```

Then open http://localhost:8000 and click **Load messy sample**, or try `sample/messy_orders.csv`.

### Deploy to Vercel

Import the repo in Vercel and choose the **Other** framework preset. Leave the build command empty and the output directory as the root.

## How the cleaning stays trustworthy

The generated pandas script and the in-browser cleaner apply the same rules in the same order:

1. Read everything as text (`dtype=str`) so nothing is silently mis-typed
2. snake_case the headers
3. Trim whitespace and convert placeholder text to missing values
4. Drop fully empty columns
5. Convert numbers, dates and yes/no columns
6. Unify casing
7. Drop exact duplicates
8. Flag outliers

Running the script on `sample/messy_orders.csv` produces exactly the same cleaned file as the page.

One pandas gotcha the script avoids: `pd.to_datetime(..., format="mixed", dayfirst=True)` also swaps day and month in ISO dates, reading `2026-11-02` as 11 February. The script parses ISO dates on their own first, then parses the remaining formats with `dayfirst`.

The script needs pandas 2.0 or newer.

## Tech

Vanilla HTML, CSS and JavaScript in a single `index.html`, with a hand-written CSV parser and no frameworks or libraries.
