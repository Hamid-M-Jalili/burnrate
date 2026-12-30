# burnrate — Plan

Part of a 4-project portfolio build (see sibling repos: urlclean, tidydown, streaks). Started 2026-12-29. Capstone of the series.

## Mission
Log subscriptions, see the true monthly/yearly burn, and get a heads-up on renewals coming due. More than a log: the renewal-alert pipeline (CLI → scheduled notification) is what makes this the capstone.

## Scope — v0.1.0
- Commands:
  - `burnrate add --name "Netflix" --amount 15.49 --monthly` (also `--yearly`, `--weekly`, `--once`)
  - `burnrate edit <id>` / `burnrate rm <id>`
  - `burnrate show` — totals table: monthly burn, yearly projection, per-category breakdown, top 5 by cost
  - `burnrate due` — renewals in the next 7 days; **exits non-zero if any are due** (that's the hook contract for schedulers)
  - `burnrate categories` — list/manage categories
- Recurrence model: store anchor date + interval; compute next renewal with `dateutil` (handles month-end clamping: Jan 31 + 1 month ≠ Mar 3)
- Storage: SQLite with a real schema — `subscriptions(id, name, amount, period, anchor_date, category, notes, active)`; category as a lookup table

## Explicitly out of scope (v0.1)
- Bank CSV import (stretch v0.2), multi-currency, price-change tracking

## Delivery pipeline (the capstone feature)
- Cron/automation runs `burnrate due` daily; non-zero exit or non-empty output triggers a morning notification (OpenClaw automation or system cron + mail — decide during build, document in README)
- README shows the actual `due` output and the alert wiring

## Stack & conventions
- Python 3.12+, `uv`, `click`, `python-dateutil`
- stdlib `sqlite3`; schema migrations-by-hand, documented
- `pytest`: recurrence math (month-end clamping, leap years), due-window edge cases (exactly 7 days, overdue items)
- `pyproject.toml` console script (`burnrate`); pipx-installable; conventional commits; tag v0.1.0

## Definition of done
- [ ] Real data loaded: every actual subscription logged, totals verified by hand against a statement
- [ ] `due` exits non-zero exactly when something is due within 7 days (fixture-tested)
- [ ] Renewal alert pipeline live end-to-end
- [ ] README shows `show` and `due` output
- [ ] Tagged v0.1.0, repo public

## Resume angle
Data modeling, recurrence/date logic, end-to-end feature (CLI → scheduled notification).
