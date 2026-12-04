# LogLens

LogLens is a small command-line tool that counts records in a CSV log file by log level. It was built for undergraduate computing students and new technical interns who are comfortable with a terminal and basic CSV files but have never used LogLens before. It runs on your own computer, does not modify your files, and does not upload anything.

## What LogLens does

- Counts the records in a CSV log file and reports the total.
- Filters the count by log level: `INFO`, `WARN`, or `ERROR`.
- Reads your file without changing it — no edits, no repairs, no rewrites.
- Keeps everything on your machine. Nothing is sent or stored anywhere else.
- Uses only the Python standard library, so there is nothing to install.

It does not diagnose system problems. It just counts records and tells you how many match.

## Requirements

- Python 3.10 or newer.
- A terminal and a CSV log file with the headers described below.

That's it. There are no third-party packages and no `pip install` step, and you don't need a network connection. On some computers the Python launcher is `python3` or `py` instead of `python`.

## Quick start

1. Download the repository from GitHub (Code → Download ZIP) and extract it.
2. Open a terminal in the folder that contains `loglens.py`. This is the repository root.
3. Run the tool on the sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
