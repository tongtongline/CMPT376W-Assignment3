# Installation and setup

This guide walks you through getting LogLens onto your computer, running it for the first time, and fixing the problems people usually run into. It assumes you're okay with a terminal and have seen a CSV file before. If you just want to know what LogLens is, start with the [README](README.md).

## 1. Before you start

You only need two things:

- **Python 3.10 or newer.** To check what you have, run:

  ```bash
  python --version
  ```

  Some computers call it something else. If `python` doesn't work, try:

  ```bash
  python3 --version
  ```

- **A CSV log file.** There's a sample one in the repo, so you can try things out before using your own.

You do **not** need `pip`, any extra packages, or an internet connection. LogLens uses only the Python standard library and runs entirely on your computer — nothing is uploaded or sent anywhere.

## 2. Get the files

1. Go to the LogLens repository on GitHub.
2. Click **Code → Download ZIP**.
3. Extract the ZIP somewhere you can find it again.
4. Open a terminal and move into that folder. This is the *repository root*, and it's where `loglens.py` lives:

   ```bash
   cd path/to/extracted-folder
   ls
   ```

   You should see `loglens.py` and a `data` folder in the list.

## 3. Make sure it runs

From the repository root, ask LogLens for its help text:

```bash
python loglens.py --help
```

If you get usage information back, you're good to go. If you get an error instead, jump to [Troubleshooting](#5-troubleshooting).

## 4. Run your first check

Try it on the sample file first:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

You should see:

```text
Records matching ERROR: 2
```

If you leave off `--level`, it counts everything:

```bash
python loglens.py --file data/sample_logs.csv
```

```text
Records matching ALL: 6
```

When you're ready to use your own file, just point `--file` at it:

```bash
python loglens.py --file path/to/your-log.csv --level WARN
```

### What your CSV needs

Your file needs three column headers, spelled exactly like this:

```csv
timestamp,level,message
2026-11-01T09:00:00,INFO,Service started
2026-11-01T09:01:12,ERROR,Connection timeout
```

A couple of things to watch for:

- Levels have to be uppercase: `INFO`, `WARN`, or `ERROR`.
- LogLens only reads the file. It never changes it.

## 5. Troubleshooting

If something goes wrong, find your symptom in the table below.

| What you see | Why it happens | What to do |
| --- | --- | --- |
| `python: command not found` | Python isn't installed, or your computer uses a different name for it. | Install Python 3.10+ or try `python3` / `py`. |
| `can't open file 'loglens.py'` | You're not in the repository root. | `cd` into the folder with `loglens.py` and check with `ls`. |
| `FileNotFoundError` for your CSV | The `--file` path points somewhere else. | Use a full path, or a path relative to the repository root. |
| Missing column or key error | The headers aren't exactly `timestamp`, `level`, `message`. | Rename the headers in your CSV. |
| A level filter returns 0 records | The levels are lowercase or misspelled. | Use uppercase `INFO`, `WARN`, or `ERROR`. |

## 6. Still stuck?

If the table didn't help, open an issue on the repository and include:

- your operating system and what `python --version` prints;
- the exact command you ran;
- the full error message;
- a small, cleaned-up example of your CSV, if the problem is about the input.

Please don't attach your full original log file or anything private or sensitive. A short description plus a sanitized, minimal example is enough for someone to help you.
