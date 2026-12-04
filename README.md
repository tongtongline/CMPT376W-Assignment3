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

1. Download the repository from GitHub (**Code → Download ZIP**) and extract it.
2. Open a terminal in the folder that contains `loglens.py`. This is the *repository root*.
3. Run the tool on the sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   You should see:

   ```text
   Records matching ERROR: 2
   ```

4. To count every record regardless of level, leave out `--level`:

   ```bash
   python loglens.py --file data/sample_logs.csv
   ```

   ```text
   Records matching ALL: 6
   ```

5. To see the available options, run:

   ```bash
   python loglens.py --help
   ```

## Input format

LogLens expects a CSV file with three column headers, spelled exactly like this:

| Column | What it holds |
| --- | --- |
| `timestamp` | When the event happened |
| `level` | The log level: `INFO`, `WARN`, or `ERROR` (uppercase) |
| `message` | What the event was about |

A small working example is included in this repository at [`data/sample_logs.csv`](data/sample_logs.csv).

## Documentation

- [Installation and troubleshooting](docs/INSTALL.md) — step-by-step setup, running your first check, and fixes for common problems.
- [Technical fact sheet](docs/FACT_SHEET.md) — the verified facts behind these instructions.

## Getting help

If something isn't working, check the troubleshooting section in [Installation and troubleshooting](docs/INSTALL.md) first. If you still need help, open an issue on the repository and include:

- your operating system and the output of `python --version`;
- the exact command you ran;
- the full error message;
- a sanitized, minimal example of your CSV if the problem is about the input.

Please don't post your full original log file or any private or sensitive data. A short description of the problem and a small, cleaned-up example are enough.
