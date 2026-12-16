# Mini #13 — Python pandas Data Cleaning Pack: Full Documentation

I am Muhammad Hashir. I built this project to show how I clean a messy orders file
with pandas, step by step, with every fix counted and every removed row logged. This
document explains what I built, how each cleaning step works, what the numbers are,
and where the limits are.

All data in this project is SAMPLE / DEMO data. The shop is fictional. The customers
are fictional. The orders are fictional. I do not claim any of it as real client data
or real business data.

## 1. Overview

This is a small, self-contained Python project. It starts from one deliberately messy
orders file. It cleans that file with ten pandas techniques, one technique per defect
type. It ends with one clean orders file, a cleaning log, a machine-readable summary,
and a teaching guide.

The fictional shop is "Noor Electronics" in Lahore. The raw file holds 131 data rows
plus 2 blank lines. Under the mess there are 120 base orders from January to June
2026. Eight of those rows are exact duplicate copies. Three rows are junk rows from a
file export. Six of the base orders have impossible quantities. Cleaning removes 17
rows in total and fixes 73 cells in place. It also drops one mixed-type column. The
clean file has 114 rows.

The ten techniques are:

- Strip leading and trailing whitespace from text cells.
- Standardise category case to one canonical spelling.
- Convert money stored as text into integer PKR.
- Parse mixed date formats and write back one ISO format.
- Turn nulls in disguise into real missing values, then fill them with an explicit
  "Unknown" label.
- Drop exact duplicate rows.
- Drop rows with impossible quantities.
- Standardise city spellings and abbreviations.
- Count the value kinds in a mixed-type column, then drop it.
- Drop junk rows and count the blank lines.

The project is for three kinds of reader. First, a hiring manager who wants to see
careful, provable data cleaning. Second, a small shop owner who wants to know if an
orders file can be trusted. Third, a learner who wants one clear example of each
common defect.

There is no dashboard and no app. The deliverable is the cleaning code itself, the
clean file, the log of what changed, and a guide that shows a real before-and-after
example for every technique.

The money is the proof. The raw file totals PKR 13,119,238. The clean file totals PKR
12,290,259. The difference is exactly the duplicate copies (PKR 1,058,973) plus the
bad-quantity rows (PKR -229,994). No genuine order's total changed by a single rupee.
Section 11 gives the evidence in full.

## 2. Business problem

A shop owner asks a simple question. "Can we trust this orders file enough to report
revenue from it?"

That question comes before any dashboard. It comes before any analysis. If the file is
dirty, every number built on it is wrong. Revenue can be double-counted. A city can
appear three times under three spellings. A price can be stored as text, so it cannot
be summed at all. A missing city can hide behind the word "NA", so a null check
reports that nothing is missing.

So the real problem is not only cleaning. The cleaning also has to be provable. Every
fix should be counted. Every removed row should be logged. The money before and after
should reconcile to the rupee. Only then can the owner trust the revenue figure.

I set myself that problem in a controlled way. I planted ten defect types in a sample
file, each on its own rows, so every count is exact and can be re-counted. Then I
cleaned the file in a fixed order and proved the result with checks that do not use
pandas at all.

The questions this project answers are:

- How many rows and cells were wrong, by defect type?
- Which rows were removed, and why were they removed, not fixed?
- Did any genuine order's value change during cleaning?
- What is the clean revenue, and can it be reconciled to the raw file?
- What is still missing in the clean file, and how is it labelled?

## 3. What it delivers

The project delivers three scripts, two data files, and three output files. The
headline numbers, all verified from the code and the data, are:

- 131 raw data rows, plus 2 blank lines at the end of the file.
- 120 unique base orders under the mess, with order IDs from ORD-1001 to ORD-1120.
- 114 clean rows after cleaning.
- 17 rows removed: 8 exact duplicates, 6 bad-quantity rows, and 3 junk rows.
- 73 cells fixed in place: 12 whitespace, 10 category case, 15 money as text, 18 mixed
  dates, 10 null guises, and 8 city spellings.
- 1 column dropped: `notes`, which held 100 empty values, 12 text values, 5 numeric
  values, and 3 boolean values across the 120 deduplicated orders.
- Raw parseable total of PKR 13,119,238.
- Clean total of PKR 12,290,259.
- Duplicate copies worth PKR 1,058,973 removed.
- Bad-quantity rows worth PKR -229,994 removed.
- 358 units sold in the clean file.
- Average order value of PKR 107,809.29 in the clean file.
- Clean dates from 2026-01-02 to 2026-06-28, all in ISO format.
- 90 checks passing when I run `python3 src/checks.py`.

The three scripts each have one job. `src/generate_data.py` creates the messy sample
file and the defect manifest. `src/clean.py` does the cleaning and writes the clean
file and the outputs. `src/checks.py` verifies everything independently.

The main teaching output is `outputs/cleaning_guide.md`. It shows the problem, the
pandas pattern, a real before-and-after row, and the exact count fixed for each of the
ten techniques. `outputs/cleaning_log.json` holds the same counts in machine-readable
form, with one example per technique. `outputs/summary.json` holds every verified
headline number, including revenue by category and by city.

## 4. Data

The data is SAMPLE / DEMO data. I generated it with `src/generate_data.py`. It is not
taken from any real shop.

The generator uses seed 137. It is fully deterministic. Running it again reproduces
the same raw file byte for byte. The checks prove this by hashing the file before and
after a re-run.

The base data covers:

- 120 orders, one row per order, from January to June 2026.
- Order IDs ORD-1001 to ORD-1120, unique per order.
- Five delivery cities: Lahore, Karachi, Islamabad, Rawalpindi, and Faisalabad.
- Five product categories: Mobiles, Laptops, Accessories, Audio, and Home Appliances.
- 17 products in total across those categories. Each product has one fixed unit price
  in the generator.
- Quantities of 1 to 5 units on genuine orders.
- Unit prices from PKR 999 to PKR 162,000 in the clean file.
- All money in PKR. All amounts are whole rupees.

The raw file, `data/raw/orders_messy_SAMPLE.csv`, has 10 columns:

| Column | Meaning |
|---|---|
| `order_id` | Order number, for example `ORD-1001` |
| `order_date` | Order date, ISO on clean rows, three other formats planted |
| `customer_name` | Customer name, fictional |
| `city` | Delivery city |
| `category` | Product category |
| `product` | Product name |
| `quantity` | Units ordered |
| `unit_price_pkr` | Price per unit in PKR, sometimes stored as text |
| `total_pkr` | Line total, quantity times unit price |
| `notes` | Free-text column with mixed value kinds, dropped in cleaning |

The clean file, `data/processed/orders_clean_SAMPLE.csv`, has the same columns except
`notes`. It has 9 columns and 114 rows. It is sorted by `order_date`, then by
`order_id`.

The grain is one row per order. There is no separate order-lines table. Each row is
one product bought in one quantity. So the order total and the line total are the same
number in this project.

The defects were planted on separate row ranges, so the counts do not overlap.
Whitespace sits on the first 12 base rows. Category case sits on the next 10. Money as
text sits on the next 15. Mixed dates sit on the next 18. Null guises, bad quantities,
and city spellings follow in their own ranges. The duplicate copies are copies of
clean rows only, so duplication does not inflate any other defect count. The junk rows
use `---` in every field except `order_id`, so they carry no other defect. This design
is what makes every count exact.

`data/defect_manifest.json` records the planted counts. It also records the seed, the
120 base rows, the 131 raw data rows, the 2 blank lines, and the expected 114 clean
rows. `data/README.md` is the data dictionary. It explains each column, how each
defect was planted, and the known quirks.

## 5. Architecture/pipeline

The pipeline has three stages. Each stage is one script. Each script can be run on its
own from the project root.

Stage one is generation. `src/generate_data.py` builds 120 base orders with a seeded
random generator. It plants the ten defect types. It appends 8 duplicate copies and 3
junk rows. It writes the raw CSV with 2 blank lines at the end. It writes the defect
manifest. It also asserts the three money totals before it finishes: the clean total,
the raw total, and the base-row total. If any total drifts, the script fails instead
of writing a quiet wrong file. In fact the assertions run after the files are written,
so a failure would still leave files on disk. The totals are fixed by the seed, so
this does not happen in practice. I note it plainly in section 12.

Stage two is cleaning. `src/clean.py` reads the raw CSV as text. It uses `dtype=str`
and `keep_default_na=False`. That matters. It stops pandas from silently converting
values on read. The strings `""`, `"NA"`, `"null"`, and `"N/A"` stay visible as
literal strings, so the null technique can see and count them. The script counts blank
lines from the raw text first, because pandas skips blank lines when it reads a CSV.
Then it applies the ten techniques in order. Then it validates the result. Then it
writes four files: the clean CSV, the cleaning log, the summary, and the guide.

The order of the techniques is deliberate. First I fix values: whitespace, category
case, money, dates, and nulls. Then I fix rows: duplicates and bad quantities. Then I
fix the remaining column and file problems: the mixed-type column and the junk rows.
Junk rows go last on purpose. That way every earlier count is taken over the full file
and matches the planted manifest exactly.

Stage three is checking. `src/checks.py` re-counts every defect from the raw file
using only the Python standard library. It does not use pandas, so it stays
independent of the code it verifies. It compares the counts against the manifest, the
summary, and the log. It re-scans the clean file for zero remaining defects. It
reconciles the rows and the money. It re-runs the generator and the cleaner and
hash-checks that nothing changed. Section 9 explains the checks in full.

The only dependencies are pandas and numpy. They are pinned in `requirements.txt` as
`pandas==2.2.3` and `numpy==1.26.4`. The cleaner imports both directly. The checks
script itself needs only the standard library, but it re-runs the cleaner for the
determinism check, so pandas must be installed for a full check run.

There is no database, no server, and no scheduled job. Files go in. Files come out.
Every path in the scripts is built from the script's own location, so the scripts work
from any working directory as long as the project folders stay together.

## 6. Database design

There is no database in this project. The data lives in flat CSV files. I state that
plainly because the design choices still matter, even without tables.

The raw file is the source. It has 10 columns and 131 data rows. The clean file is the
result. It has 9 columns and 114 rows. The only structural change is the dropped
`notes` column.

The key is `order_id`. On genuine orders it follows the pattern `ORD-` plus digits. It
is unique per order in the clean file. The cleaner checks this before writing. If two
different rows shared one `order_id`, the cleaner would stop with an error and write
no outputs. Exact duplicate copies are removed earlier, so they do not trip this
check.

There are no foreign keys. City, category, and product are plain text values on the
order row. There is no customer table, no product table, and no city table. For 114
rows that is fine. It also means there is no referential integrity to enforce. The
control instead is the canonical value lists in the cleaner: five categories and five
cities, each with one correct spelling.

The types in the clean file are simple. `order_id`, `order_date`, `customer_name`,
`city`, `category`, and `product` are text. Dates are ISO text in `yyyy-mm-dd` form,
which sorts correctly as text. `quantity`, `unit_price_pkr`, and `total_pkr` are
integers. The cleaner checks that none of the three is missing or fractional before it
writes the file.

One rule ties the numbers together. On every clean row, `total_pkr = quantity x
unit_price_pkr`. The cleaner checks this on all rows before writing. The checks script
re-checks it from the saved file. This rule is the guard that proves the money
conversion changed formats, not values.

Missing values have an explicit design too. A missing customer name becomes `Unknown
Customer`. A missing city or category becomes `Unknown`. No row is dropped for a
missing name, city, or category. No value is invented. The label says plainly that the
data is not there. Three names, four cities, and three categories carry these labels
in the clean file.

## 7. Transformation & analysis logic

This section explains each of the ten techniques in the order the cleaner runs them.
The counts are the verified counts from the log.

### Technique 1: strip whitespace — 12 cells

Eight customer names and four product names carry leading or trailing spaces. For
example, ORD-1001 has the name `"  Maryam Malik "` with two leading spaces and one
trailing space. A value like that looks fine in a spreadsheet. It will not match
`"Maryam Malik"` in a join, a filter, or a group-by.

The cleaner runs `str.strip()` on the text columns, plus `order_date` and
`unit_price_pkr`. It counts every cell the strip changes. That count is 12. This step
runs first because every later step depends on clean edges. A city of `" Lahore "`
would not match the city map. A null guise with spaces would not match the guise list.

### Technique 2: standardise category case — 10 cells

Ten category cells are in the wrong case. The planted variants are `mobiles`,
`MOBILES`, `laptops`, `LAPTOPS`, `accessories`, `ACCESSORIES`, `audio`, `AUDIO`, `home
appliances`, and `HOME APPLIANCES`. Left alone, a group-by would report extra
categories that do not exist.

The cleaner lower-cases the category, then maps it to the one canonical spelling. For
example, ORD-1013 changes from `mobiles` to `Mobiles`. A value that is not a known
category maps to missing and is left alone. That protects the null guises and the junk
rows for their own techniques. The map never invents a category. An unknown non-empty
category would be title-cased instead of left in raw case, but no such value exists in
this file.

### Technique 3: money stored as text — 15 cells

Fifteen unit prices are stored as text. The five planted styles cycle through `Rs.
45,000`, `Rs.45000`, `45,000`, `Rs. 45000`, and `PKR 45,000` shapes, with the real
price in place of 45,000. For example, ORD-1023 has the price `Rs. 1,499`. Strings
cannot be summed, and a plain numeric conversion fails on `Rs.` and commas.

The cleaner counts a cell as money-as-text if it contains `Rs`, `PKR`, or a comma.
That count is 15. Then a small parser converts every price. It strips the currency
mark and the commas. It keeps a leading minus sign. It accepts a decimal part only if
the amount is whole rupees, so `45,000.00` becomes 45000. A value like `45,000.50`
becomes missing instead of a wrong number. Junk values such as `---` also become
missing instead of crashing the run. That lets the junk rows survive until technique
10 removes them.

In the same step, `total_pkr` and `quantity` are converted to numbers, with
unparseable values becoming missing. The totals were never planted as text. Only the
unit prices were.

### Technique 4: mixed date formats — 18 cells

Eighteen order dates are in non-ISO formats. Three formats cycle: `DD/MM/YYYY` such as
`25/03/2026`, `DD-MM-YYYY`, and a written month such as `Jan 5, 2026`. The rest are
already ISO. Sorting mixed formats as text puts January after June, so month grouping
breaks.

The cleaner tries four formats in turn: `%Y-%m-%d`, `%d/%m/%Y`, `%d-%m-%Y`, and `%b
%d, %Y`. The first format that parses wins. A value that parses in none of them
becomes a missing date instead of crashing the run. A row counts as fixed only if it
parses and was not already ISO. That keeps the junk rows out of the count. The count
is 18. For example, ORD-1038 changes from `25/03/2026` to `2026-03-25`. Every date is
then written back as ISO `yyyy-mm-dd`.

The day-first convention is stated, not guessed. All planted days are 1 to 28. No date
is ambiguous between day-first and month-first reading in a way that changes the
planted value. In a real file I would confirm the convention with the source before
parsing.

### Technique 5: nulls in disguise — 10 cells

Ten cells are missing values wearing four different spellings: empty string, `NA`,
`null`, and `N/A`. They sit in three columns: four cities, three categories, and three
customer names. A standard null check finds none of them, because the file was read as
text and they are ordinary strings.

The cleaner compares each of the three columns, lower-cased, against the guise set.
The set also includes a single dash, although no dash guise is planted in these
columns. Matching cells become real missing values. Then each column gets its explicit
fill: `Unknown Customer` for names, `Unknown` for cities and categories. For example,
ORD-1063 has an empty customer name and becomes `Unknown Customer`. The count is 10
cells: 3 names, 4 cities, and 3 categories.

A missing product would become `Unknown Product` by the same idea. No product is
missing in this file, and that fill is not part of the count of 10. I note this in
section 12 so the count is not misread.

### Technique 6: exact duplicate rows — 8 rows

Eight orders appear twice. The duplicated order IDs are ORD-1101 to ORD-1108. Each
second copy is identical to the first across all columns. Left in, they would
double-count PKR 1,058,973 of revenue.

The cleaner runs `drop_duplicates(keep="first")` over all columns. It removes 8 rows.
This step runs after the value fixes on purpose. A duplicate of a defective row only
becomes identical to its original once both rows are fixed. Fixing values first is
what makes such a duplicate catchable. In this file the copies are of clean rows, so
they are exact from the start. The order still teaches the right habit.

Before the next step, the cleaner also captures the `notes` column breakdown. It
counts over the 120 deduplicated real orders. That timing matters. Counting before
deduplication would include the 8 copies. Counting after the bad-quantity removal
would lose 6 rows. The breakdown is 100 empty, 12 text, 5 numeric, and 3 boolean.

### Technique 7: impossible quantities — 6 rows

Six rows have quantity less than or equal to zero. The planted quantities are -2, 0,
-1, -3, 0, and -1, on orders ORD-1066 to ORD-1071. Their totals follow the quantity,
so the combined total is PKR -229,994. For example, ORD-1066 has quantity -2 and total
PKR -77,998.

These rows are removed, never fixed. A negative quantity has no true value to recover.
Inventing a correction would create data. The cleaner drops every row where quantity
is less than or equal to zero, and logs the count and the removed total. Junk rows
have missing quantity. A missing value does not compare as less than or equal to zero,
so junk rows survive this step and are removed by technique 10, as planned.

### Technique 8: city spellings — 8 cells

Eight city cells use a non-canonical spelling: `LHR`, `lahore`, `KHI`, `Isb`, `RWP`,
`FSD`, `karachi`, and `faisalabad`. Left alone, one city becomes several groups in any
city report.

The cleaner lower-cases the city and maps it through a dictionary that covers both
abbreviations and lower-case full names. For example, ORD-1072 changes from `LHR` to
`Lahore`. The `Unknown` label from technique 5 is not in the map and stays `Unknown`.
An unmapped city other than `Unknown` would be title-cased. No such value remains in
this file. The count is 8 cells.

This step runs after the bad-quantity removal. The planted city rows are separate from
the bad-quantity rows, so the count is still the full 8. On a real file, the order
would matter for the count, and the log would show the count at the step where it was
taken.

### Technique 9: mixed-type column — 1 column dropped

The `notes` column holds four kinds of value at once. Across the 120 deduplicated
orders there are 100 empty values, 12 text values such as `COD` and `urgent`, 5
numbers stored as text such as `42`, and 3 boolean values, all `TRUE`. There is no
single type for the column and no consistent meaning to standardise it into.

The cleaner documents the breakdown in the log, then drops the column. Dropping is the
honest fix here. Forcing everything to text would only hide the mess. The clean file
therefore has 9 columns instead of 10.

### Technique 10: junk rows and blank lines — 3 rows, 2 lines

The file ends with three junk rows. Their order IDs are `TOTAL`, `---`, and `END OF
FILE`. Every other field is `---`. These are file furniture from an export, not
orders. Two blank lines follow them.

The cleaner drops every row whose `order_id` does not match the pattern `ORD-` plus
digits. That removes exactly the 3 junk rows. The blank lines never reach pandas,
because the CSV reader skips them. They were counted from the raw text at the start: 2
blank lines. The raw file has 134 lines in total including the header.

### Final validation and outputs

After technique 10, the cleaner validates before writing anything. It fails with an
error and writes no outputs if any of these hold: no clean rows remain; a valid order
has an unparseable date; an `order_id` is duplicated with differing rows; quantity,
unit price, or total is missing or fractional; or any row breaks `total_pkr = quantity
x unit_price_pkr`. Only then does it sort by date and order ID, cast the three numeric
columns to integers, and write the outputs.

The summary's revenue by category and by city come from a group-by on the clean data.
The average order value is the clean total divided by 114 orders, rounded to two
decimals: PKR 107,809.29.

## 8. Outputs

The cleaner writes four files. The generator writes two files. All of them are saved
in the project, so a reader can see the results without running anything.

`data/processed/orders_clean_SAMPLE.csv` is the clean data. It has 114 rows and 9
columns. It is sorted by `order_date`, then `order_id`. The first row is ORD-1101 on
2026-01-02. The last row is ORD-1013 on 2026-06-28. Every date is ISO. Every
`order_id` is unique. No cell is empty. Missing names, cities, and categories carry
the `Unknown` labels described in section 6.

`outputs/cleaning_guide.md` is the teaching write-up. For each technique it gives the
problem, the pandas pattern, a real before-and-after example from the data, and the
exact count fixed or removed. It opens with a scoreboard of rows and money. It closes
with the clean totals, revenue by category and by city, the five lessons, and the
limits. Every number in the guide is computed by the cleaner from the raw file. The
guide is generated, not typed by hand, so it cannot drift from the data.

`outputs/cleaning_log.json` is the audit log. It has three parts. The `techniques`
part records, for each of the ten techniques, a short description, the count fixed or
removed, and one example. The `row_counts` part records 131 raw data rows, 2 blank
lines, 134 raw file lines including the header, 114 clean rows, and 17 rows removed in
total. The `money` part records the four reconciliation figures and a true/false flag
that the reconciliation holds.

`outputs/summary.json` is the machine-readable summary. It records the pack name, the
fictional shop, the period 2026-01 to 2026-06, and seed 137. It records the row
counts, every defect count, the money block, and the clean totals. The clean totals
include orders, units, average order value, and the by-category and by-city
breakdowns. It also records six clean-file checks as true/false values, including all
dates ISO, no nulls in required columns, and the total rule holding on every row.
Three notes at the end state the reconciliation and the Unknown fills in plain words.

The generator writes `data/raw/orders_messy_SAMPLE.csv` and
`data/defect_manifest.json`. The manifest is the planted-count record that the checks
compare against. It is an input to the verification, not just documentation.

When the cleaner runs, it also prints a short report to the screen: the clean row
count and total, the files written, whether the money reconciled, and one line per
technique. When the generator runs, it prints the row counts and the two money totals.

## 9. Data-quality checks

The checks live in `src/checks.py`. I run them with `python3 src/checks.py`. The
result is 90 checks passed, 0 failed.

The design point is independence. The counting code uses only the Python standard
library: `csv`, `re`, and `json`. It does not use pandas. So the checks re-count the
defects with different tools from the ones that fixed them. A bug in the pandas
cleaning cannot quietly agree with itself.

The checks cover these groups:

- Raw file shape. The header is the 10 expected columns. There are 131 data rows, 134
  lines including the header, and 2 blank lines. There are 128 rows with a valid order
  ID pattern, 120 unique valid orders, and 3 junk rows.
- Manifest agreement. The seed is 137, base rows 120, raw data rows 131, blank lines
  2, and expected clean rows 114.
- Each planted defect. All ten counts are re-counted from the raw file and compared to
  the manifest: 12 whitespace, 10 category case, 15 money as text, 18 mixed dates, 10
  null guises, 8 duplicates, 6 bad quantities, 8 city spellings, the notes breakdown
  of 100, 12, 5, and 3, and 3 junk rows.
- Clean file cleanliness. The clean file has 114 rows and the 9 expected columns.
  Order IDs are unique. Each defect type is re-scanned and must count zero: no
  whitespace defects, no category-case defects, no money as text, no mixed dates, no
  null guises, no duplicates, no bad quantities, no city misspellings, and no junk
  rows. No cell is empty. All dates are ISO and within January to June 2026. The date
  range is exactly 2026-01-02 to 2026-06-28. All quantities are positive. The total
  rule holds on every row. Categories and cities are canonical or `Unknown`. Exactly 3
  categories, 4 cities, and 3 customer names are Unknown.
- Row and money reconciliation. The row identity holds: 131 minus 3 junk minus 8
  duplicates minus 6 bad equals 114. The clean total is PKR 12,290,259. The raw
  parseable total is PKR 13,119,238. Duplicate copies total PKR 1,058,973.
  Bad-quantity rows total PKR -229,994. Raw equals clean plus duplicates plus bad. The
  cells fixed in place total 73. Clean units total 358. Average order value is PKR
  107,809.29.
- Summary agreement. Every number in `outputs/summary.json` is compared to an
  independent recompute, including the by-category and by-city breakdowns. The summary
  must label the data as SAMPLE.
- Log and guide agreement. The cleaning log counts match the independent counts,
  including the null fills by column: 3 names, 4 cities, 3 categories. The guide must
  contain all ten fixed or removed counts, both money totals, the duplicate and
  bad-row totals, and three before-and-after examples: `Rs. 1,499` becoming 1499,
  `25/03/2026` becoming `2026-03-25`, and `LHR` becoming `Lahore`. The guide must
  state the reconciliation and label the data SAMPLE.
- Labels and files. The README must label the data SAMPLE, state it is never real
  client work, and contain the clean total, the raw total, the clean row count, the 17
  rows and 73 cells figures, the 358 units, the average order value, and all ten
  technique names. The data README must exist and document all 10 columns.
  `requirements.txt` must name pandas. The `.gitignore` must exclude database files
  with no exception line. The LICENSE file must match the proprietary licence text
  exactly. The guide, summary, log, and manifest files must exist.
- Determinism. The checks hash the raw CSV, re-run the generator, and require the same
  hash. They hash the clean CSV and the summary, re-run the cleaner, and require the
  same hashes. So the whole pipeline reproduces byte for byte.
- Parser safety. The money parser is imported and tested directly: `Rs. -5,000` parses
  to -5000, `45,000.00` parses to 45000, and `45,000.50` does not parse to 4500050.
  The requirements file must pin both pandas and numpy with exact versions.
- Suite floor. The last check requires that at least 89 checks ran before it. It is
  itself the 90th check. This locks the suite size so checks cannot silently go
  missing.

A failed check stops the run with an error naming the check. The pass count prints
only when every check passes.

One honest note on the count. The README's file table says 90 checks, which matches
the run. Two other places in the README say 88 checks passing. That number is stale.
The true count today is
90. I have left the README as it is in this documentation pass and recorded the
    mismatch in section 12.

Adding this DOCUMENTATION.md file does not break any check. No check counts the files
in the project or compares them to a list. I ran the full suite with this file present
and all 90 checks passed.

## 10. How to run/reproduce

From a fresh clone of the repository, five steps reproduce everything:

1. Install the dependencies: `pip install -r requirements.txt`. This installs the
   pinned pandas and numpy versions.
2. Read `outputs/cleaning_guide.md`. That is the deliverable, and it is already saved
   in the project.
3. Regenerate the messy sample data: `python3 src/generate_data.py`. This rewrites the
   raw CSV and the defect manifest. Because the seed is fixed, the files come back
   identical.
4. Re-run the cleaning: `python3 src/clean.py`. This rewrites the clean CSV, the
   cleaning log, the summary, and the guide.
5. Check everything: `python3 src/checks.py`. The expected result is 90 checks passed,
   0 failed.

Two warnings matter. First, step 3 regenerates the sample data. If you want to
practise on your own file, replace the raw CSV with your own file using the same
columns, then run steps 4 and 5 only. Do not run step 3, because it would overwrite
your file with the sample. Second, the checks in step 5 re-run the generator and the
cleaner themselves for the determinism checks. That is safe here because both scripts
are deterministic. On your own data, that part of the suite would regenerate the
sample over your file, so use the checks as a pattern to adapt, not as a tool for
other data.

Python 3.12 is the tested version, as noted in `requirements.txt`. The scripts find
their files relative to their own location, so they can be run from the project root
or by full path.

## 11. Results

The cleaning result in one table:

| Measure | Value |
|---|---|
| Raw data rows | 131 |
| Blank lines | 2 |
| Unique base orders | 120 |
| Duplicate rows removed | 8 |
| Bad-quantity rows removed | 6 |
| Junk rows removed | 3 |
| Clean rows | 114 |
| Cells fixed in place | 73 |
| Columns dropped | 1 (`notes`) |
| Raw parseable total | PKR 13,119,238 |
| Clean total | PKR 12,290,259 |
| Units sold, clean | 358 |
| Average order value | PKR 107,809.29 |
| Checks | 90 passed, 0 failed |

The money reconciliation is exact:

PKR 13,119,238 = PKR 12,290,259 + PKR 1,058,973 + PKR (-229,994)

In words: raw total equals clean total, plus the duplicate copies removed, plus the
bad-quantity rows removed. The junk rows carry no parseable total, so they do not
enter the money identity. The format fixes changed no value. Only removed rows explain
the difference between raw and clean.

The defect scoreboard is:

| # | Defect | Fixed or removed |
|---|---|---|
| 1 | Whitespace cells | 12 cells fixed |
| 2 | Category case cells | 10 cells fixed |
| 3 | Money-as-text cells | 15 cells fixed |
| 4 | Mixed date format cells | 18 cells fixed |
| 5 | Null guise cells | 10 cells fixed |
| 6 | Exact duplicate rows | 8 rows removed |
| 7 | Bad quantity rows | 6 rows removed |
| 8 | City spelling cells | 8 cells fixed |
| 9 | Mixed-type `notes` column | 1 column dropped |
| 10 | Junk rows and blank lines | 3 rows and 2 lines removed |

Clean revenue by category:

| Category | Orders | Revenue (PKR) |
|---|---|---|
| Accessories | 14 | 251,451 |
| Audio | 23 | 478,427 |
| Home Appliances | 27 | 479,975 |
| Laptops | 19 | 7,766,996 |
| Mobiles | 28 | 3,049,922 |
| Unknown | 3 | 263,488 |
| Total | 114 | 12,290,259 |

Laptops are the largest revenue category by far, with PKR 7,766,996 from 19 orders.
That is more than half of clean revenue. Mobiles follow with PKR 3,049,922 from 28
orders, the most orders of any category. The three Unknown-category orders still carry
PKR 263,488 of real revenue. Their category is missing, not their money.

Clean revenue by city:

| City | Orders | Revenue (PKR) |
|---|---|---|
| Faisalabad | 15 | 1,027,465 |
| Islamabad | 17 | 1,475,953 |
| Karachi | 28 | 4,984,440 |
| Lahore | 26 | 2,107,461 |
| Rawalpindi | 24 | 2,259,953 |
| Unknown | 4 | 434,987 |
| Total | 114 | 12,290,259 |

Karachi is the largest city by orders and by revenue, with 28 orders and PKR
4,984,440. Lahore, the shop's home city in the story, has 26 orders and PKR 2,107,461.
The four Unknown-city orders carry PKR 434,987. They count in total revenue. They must
be excluded from any per-city comparison, because Unknown is a label, not a place.

Clean orders by month run from 16 to 22 orders. January has 17 orders, February 16,
March 19, April 22, May 19, and June 21. The clean date range is 2026-01-02 to
2026-06-28. Quantities in the clean file run from 1 to 5 units. The smallest clean
order total is PKR 1,499. The largest is PKR 810,000.

The five lessons I take from this pack are:

1. Clean in order: values, then rows, then columns. Stripping first makes every later
   fix work. Duplicates are caught only after the values match. Junk rows go last so
   every count stays exact.
2. A null is a value with many spellings. Empty, `NA`, `null`, and `N/A` are the same
   missing value. Normalise them to real missing values before counting or filling
   anything.
3. Format fixes must not change values. The proof is the reconciliation. Only removed
   rows explain the money difference.
4. Some rows are removed, never fixed. A negative quantity has no true value to
   recover. A junk row is not an order. Log the removal and move on.
5. A column with no consistent meaning gets dropped, not standardised. The four value
   kinds in `notes` are documented in the log, then the column goes.

Two traps are worth naming. First, "no nulls" does not mean clean. A standard null
check finds none of the 10 disguised nulls. Count the guises first. Second, duplicates
hide behind defects. A duplicate of a misspelled row is not an exact duplicate until
the spelling is fixed. Fix values first, deduplicate second.

## 12. Limitations & honest notes

The data is SAMPLE / DEMO data. Noor Electronics is fictional. The orders, customers,
and numbers are invented. The defects are planted by the seeded generator so the
techniques can be taught and counted exactly. The methods are real. The business is
not. Nothing here is real client work.

The fixes are the ones this file needs. Real messy files carry defects this pack does
not plant. Examples are fuzzy duplicates where two rows describe the same order with
small differences, wrong currencies, time zones, encoding errors, merged cells, and
totals that do not equal quantity times price. The ten patterns here are a starting
set, not the whole job.

Exact duplicates are the only duplicates caught. Two rows for the same order with one
different cell would survive technique 6. They would then fail the cleaner's unique
`order_id` validation, and the cleaner would stop with an error instead of guessing.
That is a safe failure, but it is still a failure a human would have to resolve.

The category and city maps only know the values in this file: five categories and five
cities, with the spellings listed in section 7. A new city or a new misspelling would
not be mapped. It would be title-cased and left as its own value. On a real file, the
maps must be built from the real value list and reviewed by a person.

The date parser only knows four formats, all day-first where the order is ambiguous. A
month-first date would be read as day-first and silently become a different date, as
long as the day number is 12 or below. The planted days run to 28, and the convention
is documented. On a real file I would confirm the convention with the source first.

The money parser only handles `Rs` and `PKR` marks, commas, an optional minus sign,
and whole rupees. A price with paise, such as `45,000.50`, becomes missing and then
fails validation. That is deliberate. I would rather stop than round someone's money
without being told to. Other currencies are not handled.

"Unknown" is a label, not data. Three names, four cities, and three categories are
missing. Any analysis that needs real names, cities, or categories must exclude those
rows. Treating Unknown as a real city or category would create a fake group with real
revenue in it.

Dropping `notes` loses information. Twelve text notes, such as `COD` and `urgent`,
might mean something to a real shop. In this pack the column has no consistent
meaning, so dropping it is the honest fix. In a real job I would ask the owner what
the notes mean before dropping the column.

The product fill is not counted. If a product cell held a null guise, the cleaner
would fill it with `Unknown Product`. That fill is not part of the 10 counted null
fixes, which cover name, city, and category only. No product is missing in this file,
so the count is exact here. On other data the log would understate the fills.

The generator asserts its money totals after writing its files. If a future edit broke
a total, the script would fail but the wrong files would already be on disk. The seed
makes the totals stable today. Moving the assertions before the writes would be
cleaner.

The README check count is stale in two places. The file table says 90 checks, which is
correct. The key-numbers table and the verified numbers table say 88 checks passing.
The suite has grown since those lines were written. The true result today is 90 checks
passed, 0 failed. I did not edit the README in this documentation pass. I am recording
the mismatch here so it is not hidden.

The checks are written for this exact dataset. They pin exact row counts, exact
totals, exact examples, and the exact licence text. That is right for proving this
pack. It also means the suite cannot be pointed at a different file without editing
it. The counting methods inside it are reusable. The pinned numbers are not.

Finally, the clean file is only as true as the rules I chose. I chose to remove
bad-quantity rows, to label missing values Unknown, and to drop `notes`. Another
analyst could choose differently and defend it. What this pack proves is that my
choices were applied exactly, counted exactly, and reconciled to the rupee.

## 13. File structure

```text
mini13-python-pandas-data-cleaning/
├── README.md
├── DOCUMENTATION.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md
│   ├── defect_manifest.json
│   ├── raw/
│   │   └── orders_messy_SAMPLE.csv
│   └── processed/
│       └── orders_clean_SAMPLE.csv
├── outputs/
│   ├── cleaning_guide.md
│   ├── cleaning_log.json
│   └── summary.json
└── src/
    ├── generate_data.py
    ├── clean.py
    └── checks.py
```

What each file is for:

- `README.md` — the project overview, key numbers, the ten techniques, and how to run
  it.
- `DOCUMENTATION.md` — this full documentation.
- `LICENSE` — the proprietary licence. The repository is public for viewing only.
- `requirements.txt` — the pinned pandas and numpy versions.
- `.gitignore` — excludes database files, Python caches, virtual environments, and
  environment files.
- `data/README.md` — the data dictionary, how each defect was planted, the verified
  totals, and the known quirks.
- `data/defect_manifest.json` — the exact planted defect counts, written by the
  generator and read by the checks.
- `data/raw/orders_messy_SAMPLE.csv` — the 131-row messy SAMPLE file plus 2 blank
  lines. This is the cleaner's input.
- `data/processed/orders_clean_SAMPLE.csv` — the 114-row clean file with 9 columns,
  sorted by date and order ID.
- `outputs/cleaning_guide.md` — the teaching guide: ten techniques with problem,
  pattern, before-and-after example, and count.
- `outputs/cleaning_log.json` — what each technique fixed, with counts, examples, row
  counts, and the money reconciliation.
- `outputs/summary.json` — every verified headline number in machine-readable form.
- `src/generate_data.py` — regenerates the messy CSV and the manifest. Seed 137,
  deterministic.
- `src/clean.py` — the ten pandas cleaning techniques in order. Writes the clean CSV,
  log, summary, and guide.
- `src/checks.py` — the 90 checks. Standard-library counting, independent of the
  pandas code it verifies.

That is the whole project. One messy file in, one clean file out, every fix counted,
every removal logged, and the money reconciled to the rupee.
