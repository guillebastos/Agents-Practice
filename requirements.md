# Expense Tracker - Requirements

## 1. User, Environment, and Storage

Single-user CLI app for a student tracking daily expenses and monthly category budgets from the terminal without external services.
- **Language and interface**: Python 3.13 (standard library only), invoked as `python -m expense_tracker <subcommand> [options]`.
- **Test command**: `python -m unittest discover -s tests -v`.
- **Persistence**: single local JSON file with `expenses` and `budgets` lists. Path priority: `--storage <path>` (before or after the subcommand), `EXPENSE_TRACKER_STORAGE`, or `data/store.json`. Write commands create folders as needed and only save after validation; read commands treat a missing file as empty without creating it. Corrupted JSON exits with code `1` and `Error:` on `stderr`.

## 2. Functional Requirements

- **R1 (Add expense)**: `add --date --category --amount --description` assigns a sequential ID (`1`, `2`, ...), trims and lowercases `category`, stores `amount` rounded/represented to 2 decimal places, and prints `Added expense #<id>: <date> | <category> | <amount> | <description>`.
- **R2 (Set monthly budget)**: `budget --month --category --limit` creates or updates the limit for `(month, category)` and prints `Set budget for <month> [<category>]: <limit>`.
- **R3 (List expenses)**: `list [--month] [--category] [--min-amount]` filters matching records, sorts by `(date, id)`, and prints `ID | Date | Category | Amount | Description` plus `Total: <sum>` (or `No expenses found.` and `Total: 0.00`).
- **R4 (Monthly summary)**: `summary --month [--category]` lists categories with expenses or budgets in that month alphabetically with `Spent`, `Budget`, and `Remaining` (`limit - spent`, negative if overspent, or `N/A` if unbudgeted), ending with `Total spent: <sum>` (or `No records for this period.` and `Total spent: 0.00`).
- **R5 (Durable persistence)**: saved data persists across runs and survives Docker container replacement when `/data` uses a mounted volume.
- **R6 (CSV export)**: `export-csv --file [--month] [--category] [--min-amount]` exports matching expenses sorted by `(date, id)` to UTF-8 CSV with header `date,category,amount,description` and prints `Exported <N> expense(s) to <file>`.
- **R7 (CSV import)**: `import-csv --file` validates the `date,category,amount,description` header and all 4-column rows before saving anything; on success appends sequential IDs and prints `Imported <N> expense(s) from <file>`, and on failure prints `Error: Line <N>: ...` to `stderr` (exit `1`) without modifying stored data.
- **R8 (Errors and exit codes)**: validation, storage, and I/O errors write `Error: <message>` to `stderr` with exit code `1` and no traceback; invalid CLI flags return exit code `2`.
- **R9 (Minimum amount filter, `v1.1.0`)**: optional `--min-amount <number>` on `list` and `export-csv` keeps expenses with `amount >= min_amount`, combined via AND with `--month` and `--category`, using the same money validation rules.

## 3. Valid and Invalid Inputs

- **Date / month**: real `YYYY-MM-DD` dates and `YYYY-MM` months (`01`..`12`); reject impossible dates (`2026-02-30`) or wrong formats (`2026-3-1`, `2026/03/01`).
- **Amount / limit / min-amount**: positive decimal `> 0` with up to 2 decimals; reject `0`, negatives, `> 2` decimals (`1.234`), or non-numbers.
- **Category / description**: non-empty single-line text after trimming (`1..50` chars without commas for category; `1..200` chars for description).
- **CSV**: existing UTF-8 file with exact header `date,category,amount,description` and 4 valid fields per row.

## 4. Acceptance Examples

- **A1 (Summary with budgets)**: adding March expenses (`120.00` and `45.50` in `Food`, `18.00` in `Transport`) and budgets (`150.00` for `food`, `40.00` for `books`) makes `summary --month 2026-03` output `books` (`40.00` left), `food` (`-15.50` overspent), `transport` (`N/A`), and `Total spent: 183.50`.
- **A2 (Filtered list)**: running `list --month 2026-03 --category FOOD` on A1 data returns expenses `#1` and `#2` with `Total: 165.50`.
- **A3 (Rejected inputs)**: adding date `2026-02-30`, amount `-5`, or amount `1.234` each fails on `stderr` with exit code `1` and leaves stored items untouched.
- **A4 (CSV round-trip and atomic failure)**: exporting March food expenses writes 2 rows and imports cleanly into a new store; importing a CSV with `-3.00` on line 3 fails with `Error: Line 3: Amount must be greater than 0.` (exit `1`) without partial writes.
- **A5 (Docker container replacement)**: adding an expense and budget in separate `docker run --rm -v expense-data:/data` containers lets a third container read `food | 25.00 | 100.00 | 75.00`.
- **A6 (Minimum amount filter)**: on A1 data, `list --month 2026-03 --min-amount 45.50` and `export-csv --min-amount 45.50` match expenses `#1` and `#2` (`Total: 165.50`), while `--min-amount 0` exits with code `1`.

## 5. Scope Exclusions

No user accounts, multiple currencies, editing/deleting individual expenses, interactive UI/web server, external databases, or third-party packages.
