# IEEE Induction Data Classifier

This small project was built during my student years, when I was president of
the IEEE Student Chapter at FAST-NUCES CFD. It was made to help organize
induction data by separating the responses into the club's branches/teams,
making each group's data easier to review.

## What it does

`ieee_sheetsclassifier.py`:

1. Connects to a configured Google Sheet using a Google service-account
   credential.
2. Reads the first worksheet and asks for a filename for a local CSV copy.
   If a file with that name already exists in `csv_file/`, it reuses that
   existing file; otherwise, it saves the downloaded worksheet data there.
3. Groups the worksheet rows by the `Members ` column and writes a CSV for
   each non-empty group to `classified_files/`. The `Timestamp` column is
   removed from these group files.

The script expects the worksheet to contain columns named exactly `Members `
(including its trailing space) and `Timestamp`.

## Setup

Use Python with the required packages:

```bash
python -m pip install pandas gspread google-auth
```

Provide a Google service-account JSON credential at the path expected by the
script (`key/` is git-ignored), and grant that service account access to the
spreadsheet. The script also needs the spreadsheet URL configured in
`ieee_sheetsclassifier.py`.

Keep credentials private. Do not commit the service-account JSON file or share
its contents.

## Run

From the project directory:

```bash
python ieee_sheetsclassifier.py
```

When prompted, enter a filename for the cached worksheet CSV (for example,
`induction_responses.csv`). The script creates `csv_file/` and
`classified_files/` as needed. The input file and generated group files are
git-ignored.
