# HSB Loyalty – Home Catalog: overview for the developer / AI

Source: https://nemodao.github.io/lytpg_home_catalog/ · Generated 2026-12-01.
Give the AI this file + `01-data.md` + the ONE story file you are working on.

## 1. What the feature is
- A new endpoint `POST /app/point/catalog_strategic` that returns the Loyalty app's Home gift list already grouped into
  three tiers — **P1 (FOMO: fake discount + shared countdown), P2, P3** — personalized to the client's Coin balance and
  trading pace. The existing flat `/app/point/catalog` stays unchanged for partners.
- Coins, gifts and TADA redemption are exactly as today; this only reshapes what Home shows and in what order.
- One `point_personalized_discount` row per client, written by UPSERT (overwritten in place, no history). Guests are
  computed in memory only (never stored). The front-end owns lots / tier / "Earn N more" / progress / Redeem-flip.

## 2. Stories (build in this order)
| Story | What | Name | File |
|---|---|---|---|
| Story 1 | Create Table | `point_personalized_discount` | `story-01-create-table.md` |
| Story 2 | Add Column (ALTER) | `point_program.tz_minutes` | `story-02-add-column-alter.md` |
| Story 3 | Index — none required | `point_personalized_discount / point_ledger` | `story-03-index-none-required.md` |
| Story 4 | Build the personalized Home | `POST /app/point/catalog_strategic` | `story-04-build-the-personalized-home.md` |

Dependencies: Story 1 (create the table) and Story 2 (add the `tz_minutes` column) before everything. Story 3 (index) is
only a note — no new index is needed. Story 4 is the catalog API flow (step 0 → 14) that reads the pool and writes / reuses
the discount.

## 3. How to read this brief
- **The spec is the specification — implement it as written; do not rewrite or "optimise" it.** A box fenced as `sql` is real SQL:
  copy it verbatim. A box labelled *Pseudo-logic* describes logic to implement in code (not runnable SQL): names like `pool` /
  `p1_gifts` are earlier-step results, not tables — never run them or create such a table.
- Every step has a goal line and, where it writes, an UPSERT box listing every column. Read the words, not only the SQL:
  the UPSERT rules (last-writer-wins, `create_date` in the ON DUPLICATE KEY UPDATE set) are written in the step text.
- Steps are numbered. A step with sub-steps `N.1 / N.2` is a branch: each sub-step starts with **IF**. "Next → step X" gives the flow.
  "Scope" notes say which steps run inside a loop.
- Notation:
  - `{{clientId}}`, `{{liveBalance}}`, `{{now}}`… = variables set by an earlier step (the step that sets them says so).
  - `Query 1` … `Query 4` = the result of that step's query; later steps read its columns.
  - `request.x` / `response.x` = fields of the API request / response.
- All datetimes in the DB are UTC. `point_program.tz_minutes` (420 = GMT+7) is used only where the step says so (countdown
  rounding, the Sat/Sun weekend rule).

## 4. Key business rules (already decided)
- **One row per client**, enforced by `UNIQUE(client_id)`; the write is an UPSERT (`INSERT ... ON DUPLICATE KEY UPDATE`),
  last-writer-wins, no history. `create_date` MUST be in the ON DUPLICATE KEY UPDATE set (else the countdown is wrong).
- **Tiers:** P1 = up to 4 gifts just above the balance (FOMO); P2 = 6 pricier (3 nearest + 3 farthest `>=` the target);
  P3 = 4 cheaper (`<` the target; fallback: nearest above). P2/P3 exclude the **stored** P1 ids.
- **discount_day:** fixed 2 for NEWCOMER and HIGH_ROLLER; only STRIVER runs `(coin_target / avg) * 0.6` + weekend +2, capped at 7.
- **P1 card drop / reappear:** a highlighted card is dropped from the response if its price changed or it left the pool,
  and reappears when that reverts. If all P1 cards drop, the row is refreshed (overwritten) in place.
- **Exit gates (checked on Home open):** countdown passed (`discount_expiration <= now`), or live balance fell to `<= exit_coin`
  (only when `coin_balance > 0`).
- **Guests:** a guest (`clientId` <= 0) must send a `clientGroup` in the request — the FE decides which catalog a guest sees; the
  backend injects **no** default. A guest's discount is computed in memory (never stored). With a resolvable group a guest gets the
  same P1/P2/P3 as a logged-in client of that group.
- **Empty rewards:** no group resolves (a guest sent none, or the group has no enabled program), or the resolved pool has no
  home-eligible gift → `rewards` is empty (not an error).

## 5. Out of scope for the backend
- Front-end: lots / tier / "Earn N more" / progress bar / Redeem-flip (computed by the FE from its own balance source).
- The flat `/app/point/catalog` endpoint (partners / legacy) — unchanged.
