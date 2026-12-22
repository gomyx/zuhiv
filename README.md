# pahow

CSV numeric sorting tool: pahow, a modest Python utility, takes a file, tells you what it noticed about ordering numbers there, and finishes with an unambiguous status.

pahow, a small Python helper for putting numbers in CSV data into order.


## Reading list

- how to call it, what each switch does and what each status means, in USAGE.md
- DESIGN.md sets out its boundaries and why reports are formatted as they are
- FAQ.md answers typical doubts about ordering numbers
- CHANGELOG.md summarises differences among versions
- EXAMPLES.md shows input rows together with resulting output
- releases and a wiki are kept under the fehoz/pahow project

## Setup

```sh
cd pahow && python3 -m pip install .
```

Nothing extra has to be present while it runs. Python 3.10 and later versions are what it was tried on.

## Running it

```sh
python3 -m pahow ledger.csv
```

Embedding in a program works too:

```python
import main

outcome = main.run(["ledger.csv", "--fix"])
print("status", outcome)
```

A result of 0 means all rows are fine, 1 flags rows needing a look, and 4 signals unusable input.

## Switches

| Flag | Purpose |
|---|---|
| `--report json` | emit every finding as its own JSON record |
| `--max N` | quit once N rows have been handled |
| `--stdin` | take data from the pipe and not a named file |

## Motivation

The difficulty hides in corners that projects seldom visit, so mistakes slip in: two column titles may differ by nothing more than capitalisation, spacing or a comma, and gluing files together can leave a mixture of newline styles.

## Awkward inputs covered

- Real data honours the RFC 4180 format only approximately, and fields that contain line breaks inside quotes turn up a lot.
- A blank column at the far right alters how many fields each line has.
- Spreadsheet exports from Excel may start with a byte order mark and, in certain regions, separate values with semicolons.
- Identifiers made of digits have their initial zeros stripped by spreadsheet programs.

## Questions people ask

**Will my original CSV be altered?**
It is changed only when you pass `--fix`, and even then the corrected data goes to another file while the source stays untouched.

**How does it cope with huge files?**
Rows are processed as a stream whenever the layout permits, keeping memory use about level.

**Is it suitable for continuous integration?**
It is. Build on the status values, and use `--report json` if a machine needs the details.

**Would a full library not be better?**
If your project already has one, go with that. The point here is small automation, where one file is simpler to review.


## Sending changes

The reports that help most come with the smallest file that still breaks.

## Why CSV is slippery

Headings can look distinct to a program while differing only by case, blanks or punctuation. Concatenation is a common source of files that mix CRLF and LF. The published standard is treated as a suggestion, with multi line quoted values appearing regularly. Trailing blank columns make field totals vary from line to line. Some locales get semicolon delimiters out of Excel, plus an invisible BOM at the start. Open a code such as 00712 in a spreadsheet and the zeros vanish.

## Sample findings

```
record 1 [caution] pahow noticed headings can look distinct to a program while differing only by case, blanks or punctuation
record 2 [repairable] pahow noticed concatenation is a common source of files that mix CRLF and LF
record 3 [caution] pahow noticed the published standard is treated as a suggestion, with multi line quoted values appearing regularly
record 4 [caution] pahow noticed trailing blank columns make field totals vary from line to line
```

## Verification

Each awkward input listed earlier is pushed through main.py, and the output must equal a saved copy down to the last byte. When you repair a defect, contribute the input that showed it along with the report it should give.

## Principles

Findings appear on standard output, and failures of the program itself appear on standard error. Switches are the only means of configuring it. It begins strict, leaving you to relax it from the command line.

## Version history

- Release 0.1.0 was the debut.
