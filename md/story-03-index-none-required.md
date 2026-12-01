# Story 3: Index — none required · point_personalized_discount / point_ledger

Part of the HSB Loyalty Home Catalog brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_home_catalog/ (tab 3 Logic / Canvas). Generated 2026-12-01.

### Note

- No new index is needed: the per-client lookup uses `uk_client (client_id)`; the 15-day trading average uses the existing `idx_client_date (client_id, create_date)`.
- Details: 01-data.md → 2.3.
