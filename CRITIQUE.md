# Codebase Review Notes

These are observations from reviewing the codebase during the
technical assessment. None of these blocked the required tasks
but are worth noting for production readiness.

## 1. Missing date column in initial schema

The migration defines `t.date :date` on the expenses table, but the
seed file referenced `expense_date` — a column that doesn't exist.
This caused the seed to fail on a fresh setup. The seed file needed
to be corrected to use `date` to match the actual schema.

## 2. Filtering and sorting used the wrong column

The expenses index action ordered and filtered by `created_at` instead
of the `date` column. For an expense tracker, the relevant date is
when the expense occurred, not when the record was inserted.
Fixed in BUG-001.

## 3. Missing model validations

The Expense model had no validations at all. Fields like `description`,
`amount`, and `date` had no presence checks, meaning incomplete records
could be saved silently. Added in BONUS-001.

## 4. No pagination on expenses index

The index action returns all expenses for a given month without any
limit. For users with many expenses this could become a performance
issue. Adding a simple per-page limit with a page param would be a
low-effort improvement.