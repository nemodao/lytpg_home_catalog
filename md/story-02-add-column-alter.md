# Story 2: Add Column (ALTER) · point_program.tz_minutes

Part of the HSB Loyalty Home Catalog brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_home_catalog/ (tab 3 Logic / Canvas). Generated 2026-12-01.

### Task 1

- Add column **“tz_minutes”** to `point_program` (int, default 420 = GMT+7) — the program timezone for the countdown rounding and the Sat/Sun weekend rule.
- Read the ALTER and why from this doc: 01-data.md → 2.2.
- Admin sets it per program on the program form (a new field, **outside this spec**); existing rows default to 420.
