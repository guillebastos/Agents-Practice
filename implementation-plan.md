# Expense Tracker - Implementation Plan

## 1. Structure, Interfaces, and Dependencies

Single package `expense_tracker/` with `unittest` suites in `tests/`. Dependencies flow inward toward `models.py`:
- **`models.py`**: constants, `ValidationError`, input parsers, and frozen dataclasses (`Expense`, `Budget`, `CategorySummary`, `MonthlySummary`).
- **`storage.py`**: abstract `StorageRepository` (`load_expenses`, `save_expenses`, `load_budgets`, `save_budgets`) implemented by `JsonStorageRepository` and `InMemoryStorageRepository`.
- **`filters.py`**: abstract `ExpenseFilter` (`matches(expense) -> bool`) with `MonthFilter`, `CategoryFilter`, `MinAmountFilter`, and `CompositeFilter`.
- **`csv_io.py`**: CSV reader and writer validating headers and rows via `models.py`.
- **`service.py`**: `ExpenseService(repository)` implementing use cases without terminal I/O; `list_expenses(filter)` returns both the matching expenses and their `Decimal` total so `cli.py` does no math.
- **`cli.py` / `__main__.py`**: `argparse` commands, storage path resolution, text formatting, and exit codes.

## 2. Course Principles (Unit 3.1) and Patterns (Unit 3.3)

- **SOLID**: each module has a single reason to change (**SRP**); new filters extend `ExpenseFilter` without editing `ExpenseService` (**OCP**, verified when adding `MinAmountFilter`); JSON and in-memory repositories are drop-in substitutes (**LSP**) behind a narrow 4-method interface free of CSV methods (**ISP**), injected into `ExpenseService` (**DIP**).
- **Clean Code**: named constants instead of magic numbers, frozen validated dataclasses so invalid states are impossible, side-effect-free queries and atomic CSV validation before saving, shared validators (**DRY**), and one level of abstraction per layer.
- **Strategy pattern (Behavioral)**: avoids growing `if/else` filter checks inside `ExpenseService`. Participants: `ExpenseFilter` (interface), `MonthFilter` / `CategoryFilter` / `MinAmountFilter` (strategies), `ExpenseService` (context). Benefit: isolated rules and OCP. Simpler alternative: one helper function with `if` checks if filters never grew (**KISS**).
- **Composite pattern (Structural)**: handles zero, one, or several active filters uniformly. Participants: `ExpenseFilter`, leaf filters, and `CompositeFilter` (AND match). Benefit: `ExpenseService` always receives one filter object. Simpler alternative: passing a `list[ExpenseFilter]` and calling `all(...)` in `service.py`.
- **Proportionality (avoided complexity)**: no **Singleton** (global state hurts testing and DIP), no **Factory Method** (only CSV is supported), and no **Builder** (`Expense` and `Budget` only have four required fields, so frozen dataclasses are simpler).

## 3. Implementation Steps and GitFlow

Work on `feature/*` branches off `develop`, run `unittest` after each step, and wait for human diff review before merging `--no-ff` into `develop`.
1. **Models & validators** (`feature/domain-and-storage`, `R1, R2, R8`): `models.py` and `test_models.py`.
2. **Storage** (`feature/domain-and-storage`, `R5, R8`): `storage.py` and `test_storage.py`, then review and merge.
3. **Filters & core service** (`feature/service-csv-and-cli`, `R1-R4, R8`): `filters.py`, `service.py`, and `test_service.py`.
4. **CSV I/O** (`feature/service-csv-and-cli`, `R6, R7, R8`): `csv_io.py`, atomic `import_csv`/`export_csv`, and `test_csv_io.py`.
5. **CLI** (`feature/service-csv-and-cli`, `R1-R8`, `A1-A4`): `cli.py` (shared `argparse` parent parser for `--storage`), `__main__.py`, and `test_cli.py`, then review and merge.
6. **Docker & README** (`feature/docker-and-docs`, `R5`, `A5`): `Dockerfile` (`python:3.13-slim`, `/data` volume), `.dockerignore`, and `README.md`; verify tests and container replacement in Docker, then merge.
7. **Release & post-release filter (`v1.1.0`)** (`feature/min-amount-filter`, `R9`, `A6`): after tagging `v1.0.0`, add `MinAmountFilter` in `filters.py` without touching `service.py` (OCP), wire `--min-amount` in `cli.py`, add tests, and release `v1.1.0`.
