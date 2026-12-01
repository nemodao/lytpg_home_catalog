# Story 4: Build the personalized Home · POST /app/point/catalog_strategic

Part of the HSB Loyalty Home Catalog brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_home_catalog/ (tab 3 Logic / Canvas). Generated 2026-12-01.

## Home · Client-side API: POST /app/point/catalog_strategic

### Step 0

**POST /app/point/catalog_strategic — personalized Home (NEW endpoint)**
- Runs on every Home open. Returns a 3-tier layout: P1 (FOMO: fake discount + shared countdown), P2, P3.
- One 'discount' per client is persisted in point_personalized_discount; a guest's discount is computed in memory only (not stored).
- FE owns lots / tier / 'Earn N more' / progress / Redeem-flip. Backend returns point_price + section + the P1 FOMO fields only.

**Request — POST body**

```json
{ "clientId": 7209001, "timestamp": 1764000000, "clientGroup": "..." }
• clientId  : the logged-in client; 0 (or omitted) for a guest.
• timestamp : current time in seconds.
• clientGroup : GUEST ONLY — which catalog a guest sees (the caller sets it).
              Logged-in: ignored, the client's real group is used.
```

Next → step 1

### Step 1

Resolve `{{clientGroup}}`:
- logged-in (`{{clientId}}` > 0) → real `group_code` from `crm_customer_base` (ignore any `clientGroup` in the request)
- guest (`{{clientId}}` null / ≤ 0) → `clientGroup` **from the request** — the caller decides; the backend does NOT inject a default
- no group resolved → empty `rewards`

Next → step 2

### Step 2

`Query 1` → `{{liveBalance}}` — the client's current spendable Coin balance.

This balance drives the whole layout: gifts just above it become P1, pricier ones P2, cheaper ones P3.

```sql
-- Query 1: live Coin balance, same logic as /get-point. = coin_balance snapshot at creation
SELECT COALESCE(SUM(point_balance), 0) AS live_balance
FROM point_lot
WHERE client_id = {{clientId}}
  AND point_balance > 0
  AND point_expiration_time > {{now}}                 -- not expired at request time (UTC)
```

Next → step 3

### Step 3

`Query 2` → `{{avg}}` — how fast the user earns Coin from trading (per day).

Used to estimate how soon they could reach a P1 gift, which sets the length of the P1 countdown. (Trading only; weekends included in the ÷ 15.)

```sql
-- Query 2: trading-earned Coin over the last 15 days / 15  = average_earn_coins_per_day
SELECT COALESCE(SUM(g.point_amount), 0) / 15 AS avg_per_day
FROM point_ledger AS g
  INNER JOIN point_lot AS l ON l.id = g.lot_id
WHERE g.client_id = {{clientId}}
  AND g.type = 1                                       -- 1 = EARN
  AND g.source_type = 1                                -- 1 = task
  AND l.task_log_table = 'point_task_trading_log'      -- trading only, not check-in
  AND g.create_date >= {{now}} - INTERVAL 15 DAY       -- rolling 15 days, lower bound included
  AND g.create_date <  {{now}}                         -- upper bound excluded
```

Next → step 4

### Step 4

`Query 3` → `{{pool}}` — every gift this user is allowed to see (their group's active, on-dashboard gifts).

This is the candidate list we pick P1 / P2 / P3 from, sorted cheapest → most expensive.

```sql
-- Query 3: the home-eligible gift pool of the client's group, price-ascending. Used by every tier
SELECT c.id, c.point_price, c.gift_name, c.gift_description,
       c.gift_image_url, c.gift_category, c.badge, c.show_on_dashboard,
       b.tz_minutes                                    -- program timezone for the countdown
FROM promo_client_group AS a
  INNER JOIN point_program       AS b ON b.id = a.promo_config_id
  INNER JOIN point_featured_gift AS c ON c.program_id = b.id
WHERE a.promo_table = 'point_program'                  -- hardcode this value
  AND a.enabled = 1                                    -- client-group row active
  AND b.enabled = 1                                    -- program active
  AND c.enabled = 1 AND c.show_on_dashboard = 1
  AND (c.display_from IS NULL OR c.display_from <= {{now}})
  AND (c.display_to   IS NULL OR c.display_to   >  {{now}})   -- now in [display_from, display_to)
  AND a.client_group = {{clientGroup}}
ORDER BY c.point_price ASC
```

Next → step 4.1, step 4.2

#### Step 4.1

IF `{{pool}}` is empty

→ return `rewards: []` (not an error). No discount

*(this path ends here)*

#### Step 4.2

IF `{{pool}}` has ≥ 1 gift

→ continue

Next → step 5

### Step 5

Guest or logged-in?

Next → step 5.1, step 5.2

#### Step 5.1

IF guest (`{{clientId}}` null / ≤ 0)

→ build the discount in memory, do NOT write the table → CREATE (step 7)

Next → step 7

#### Step 5.2

IF logged-in → check the existing discount (step 6)

Next → step 6

### Step 6

Goal: check whether this `client_id` already has a **reusable** discount.

`Query 4` returns the client's discount row (if any) and 2 flags (`expired`, `balance_dropped`); the 3 branches test them.

```sql
-- Query 4: the client's discount row (if any) + the two flags the code branches on.
-- One row per client (UNIQUE(client_id)); it may be a logically-stale discount. expired / balance_dropped = 0 or 1.
SELECT
   d.id,
   d.product_highlight,
   d.product_highest_price,
   d.discount_expiration,                                                         -- raw value: reuse path returns it in the response
   (d.discount_expiration <= {{now}})                        AS expired,          -- the countdown has passed
   (d.coin_balance > 0 AND {{liveBalance}} <= d.exit_coin)   AS balance_dropped   -- live balance fell >= 30% from the snapshot
FROM point_personalized_discount AS d
WHERE d.client_id = {{clientId}}
LIMIT 1
```

Next → step 6.1, step 6.2, step 6.3

#### Step 6.1

IF `Query 4` returns a row with `expired` = 0 AND `balance_dropped` = 0 (still valid)

→ **REUSE** → show the tiers (step 11)

Next → step 11

#### Step 6.2

IF `Query 4` returns 0 rows (first-time client)

→ **CREATE** (step 7)

Next → step 7

#### Step 6.3

IF `Query 4` returns a row with `expired` = 1 OR `balance_dropped` = 1 (stale)

→ **CREATE** (step 7) — the UPSERT at step 10 overwrites this same row

Next → step 7

### Step 7

**Find `p1_gift` — the list of P1 gifts shown at the top of the catalog.**

*Pseudo-logic — implement this in code; it is not runnable SQL (names like `pool` / `p1_gifts` are earlier-step results, not tables).*

```text
(1) Identify who the user is (run top to bottom, in order):
     user_type = NEWCOMER      WHEN  guest OR {{liveBalance}} = 0 OR {{avg}} = 0
                 = HIGH_ROLLER    ELSE WHEN  no gift priced above {{liveBalance}}
                 = STRIVER        ELSE
     -- NEWCOMER    : guest / no balance / no earn rate -> can't personalize yet, show cheap starters
     -- HIGH_ROLLER : balance already covers every gift -> show the top gifts (FE flips them to Redeem)
     -- STRIVER     : has balance + earns, gifts still sit above them -> the real "almost there" case

(2) Find p1_gift:
     p1_gift =
       IF user_type = STRIVER      THEN  SELECT * FROM pool WHERE point_price > {{liveBalance}} ORDER BY point_price ASC  LIMIT 4
       IF user_type = NEWCOMER     THEN  SELECT * FROM pool                                     ORDER BY point_price ASC  LIMIT 4
       IF user_type = HIGH_ROLLER  THEN  SELECT * FROM pool                                     ORDER BY point_price DESC LIMIT 4
     -- HIGH_ROLLER picks DESC to take the top 4, then re-sorts them ascending.
     -- Fewer than 4 match -> p1_gift holds what exists (1-3). Always store p1_gift ascending by point_price.
```

Next → step 8

### Step 8

**From the items in `p1_gift`, compute the additional details for these items.**

*Pseudo-logic — implement this in code; it is not runnable SQL (names like `pool` / `p1_gifts` are earlier-step results, not tables).*

```text
To make this easier, take an example from step 7:
    user_type   = STRIVER
    liveBalance = 800
    p1_gift     = the 4 gifts listed below
Example gift list:
--   id | gift             | point_price
--   ---+------------------+------------
--   32 | Galaxy Buds2 Pro |         900
--   33 | Apple Watch SE   |         950
--   34 | Apple Watch 10   |        1000
--   36 | Sony WH-1000XM5  |        1500

At this step we compute the values below.

(a) Compute the values for each gift.
The values are:
    a1- points            = point_price
    a2- discountPct       = 10 + (CRC32(id) MOD 11)
--       deterministic from gift_id (CRC32 of its decimal string): same % for a gift for every user and every refresh; range 10..20
    a3- fakeOriginalPrice = ROUND(points / (1 - discountPct/100))

How they come out for the example above:
--   id | points | discountPct | fakeOriginalPrice
--   ---+--------+-------------+--------------------------
--   32 |    900 |          10 | ROUND( 900 / 0.90) = 1000
--   33 |    950 |          15 | ROUND( 950 / 0.85) = 1118
--   34 |   1000 |          10 | ROUND(1000 / 0.90) = 1111
--   36 |   1500 |          15 | ROUND(1500 / 0.85) = 1765

(b) Compute the values for the most expensive gift.
The values are:
    b1- product_highest       = id of the most expensive gift
    b2- product_highest_price = its point_price
    b3- coin_target           = product_highest_price - liveBalance

From the example above, the product is:
--     id = 36, gift = Sony WH-1000XM5, point_price = 1500
Computed for this product:
--   product_highest       = 36
--   product_highest_price = 1500
--   coin_target           = 1500 - 800 = 700
```

Next → step 9

### Step 9

**From `coin_target`, compute the countdown and the early-exit threshold.**

*Pseudo-logic — implement this in code; it is not runnable SQL (names like `pool` / `p1_gifts` are earlier-step results, not tables).*

```text
Continuing the example:
    coin_target = 700               (step 8)
    avg         = 100               (step 2)
    liveBalance = 800
    now         = 2027-01-04 10:00  (UTC, a Monday)
    tz_minutes  = 420               (GMT+7)
    user_type   = STRIVER

At this step we compute the values below.

(a) Compute how many days the countdown runs.
The value is:
    a1- discount_day:
        IF user_type != STRIVER        -- NEWCOMER or HIGH_ROLLER: no real countdown
            -> THEN  discount_day = 2
        IF user_type = STRIVER          -- only STRIVER runs the formula (coin_target > 0, avg > 0)
            -> THEN  discount_day_temp = (coin_target / avg) * 0.6
               IF [now .. now + discount_day_temp] covers a Saturday or Sunday (tz_minutes)
                   -> THEN  discount_day = discount_day_temp + 2
                   -> ELSE  discount_day = discount_day_temp
               IF discount_day > 7
                   -> THEN  discount_day = 7

From the example above:
--   user_type = STRIVER -> discount_day_temp = (700 / 100) * 0.6 = 4.2
--   Mon 01-04 .. Fri 01-08, no Saturday/Sunday in the window -> discount_day = 4.2
--   4.2 is not > 7                     -> no cap
--   discount_day = 4.2

(b) Compute the deadline shown on every P1 card.
The value is:
    b1- discount_expiration = round (now + discount_day) up to 23:59:59 (tz_minutes), stored as UTC

From the example above:
--   now + 4.2 days = 2027-01-08 14:48 (UTC) = 2027-01-08 21:48 (GMT+7)
--   round up to end of that day = 2027-01-08 23:59:59 (GMT+7) = 2027-01-08 16:59:59 (UTC)
--   discount_expiration = 2027-01-08T16:59:59Z

(c) Compute the balance floor that exits the discount early.
The value is:
    c1- exit_coin = floor(liveBalance * 0.7)

From the example above:
--   floor(800 * 0.7) = 560
--   if live balance later drops to <= 560, the discount is refreshed early (step 6 balance_dropped)
```

Next → step 10

### Step 10

**Save the new discount?** (only a logged-in client is written to the table; a guest's discount stays in memory)

Next → step 10.1, step 10.2

#### Step 10.1

Logged-in → **save it:** UPSERT into `point_personalized_discount` (`INSERT ... ON DUPLICATE KEY UPDATE`, keyed on `client_id`): inserts for a first-time client, overwrites the row in place otherwise.

> **Important, before you code this step**
> Table `point_personalized_discount` has UNIQUE KEY `uk_client (client_id)` — one row per client. The write is an UPSERT: `INSERT ... ON DUPLICATE KEY UPDATE` (inserts for a first-time client, overwrites the row in place otherwise).
> The ON DUPLICATE KEY UPDATE set overwrites every column **except `id` (PK) and `client_id` (the match key)** — and it **must include `create_date` = the new now**. If create_date keeps its old value, the countdown starts from the wrong time. `update_date` auto-updates.
> Concurrency: two catalog calls for the same client race → the UPSERT absorbs the collision (last-writer-wins). No duplicate-key error, no rollback, no re-read; one row remains.

**Write the row — UPSERT (insert if new, else overwrite in place) (point_personalized_discount, keyed on client_id — logged-in only; guest is in-memory, no write)**

```text
1- id = auto on first insert; unchanged on update
2- client_id = {{clientId}} -- insert only — the match key, not in the UPDATE set
3- create_date = {{now}} -- UTC; rewritten on every refresh; SAME value used to compute discount_expiration
4- coin_balance = {{liveBalance}} -- snapshot at this creation/refresh
5- product_highlight = {{highlightJson}} -- [{productId, points, discountPct, fakeOriginalPrice}], ascending point_price
6- product_highest = {{productHighest}} -- id of the most expensive picked gift
7- product_highest_price = {{productHighestPrice}}
8- coin_target = {{coinTarget}} -- product_highest_price - coin_balance
9- average_earn_coins_per_day = {{avg}} -- 15-day trading average
10- discount_day = {{discountDay}} -- capped at 7
11- discount_expiration = {{discountExpirationUtc}} -- end of day in program tz_minutes, stored UTC
12- exit_coin = {{exitCoin}} -- floor(coin_balance * 0.7)
```

Next → step 11

#### Step 10.2

Guest → **nothing to save** — the discount stays in memory for this response only

Next → step 11

### Step 11

**Get the final P1 gifts to display.**

*Pseudo-logic — implement this in code; it is not runnable SQL (names like `pool` / `p1_gifts` are earlier-step results, not tables).*

```text
(1) Get p1_gifts — the stored P1 list, by client type:
    p1_gifts =
        IF logged-in  -> THEN the stored  product_highlight  column (written at step 10)
        IF guest      -> THEN the in-memory list built at step 8
    each item in p1_gifts = {productId, points, discountPct, fakeOriginalPrice}

Example 1 — logged-in: p1_gifts = the product_highlight column (stored at step 10, values from step 8):
--   product_highlight = [
--     {productId: 32, points: 900,  discountPct: 10, fakeOriginalPrice: 1000},
--     {productId: 33, points: 950,  discountPct: 15, fakeOriginalPrice: 1118},
--     {productId: 34, points: 1000, discountPct: 10, fakeOriginalPrice: 1111},
--     {productId: 36, points: 1500, discountPct: 15, fakeOriginalPrice: 1765} ]

Example 2 — guest: p1_gifts = the in-memory list (built at step 8, never stored):
--   [ {productId: 31, points: 600, discountPct: 18, fakeOriginalPrice: 732},
--     {productId: 32, points: 900, discountPct: 10, fakeOriginalPrice: 1000},
--     {productId: 33, points: 950, discountPct: 15, fakeOriginalPrice: 1118},
--     {productId: 34, points: 1000, discountPct: 10, fakeOriginalPrice: 1111} ]

(2) Treat p1_gifts and the step-4 pool as two temp tables and JOIN them. A card survives only if
    its gift is still in the pool AND the price is unchanged -> the final P1:
    P1 =
      SELECT g.*
      FROM p1_gifts AS g
        JOIN pool AS p ON p.id = g.productId     -- gift still in the step-4 pool; no match -> excluded
      WHERE p.point_price = g.points             -- price unchanged since creation
      ORDER BY g.points ASC

Example — keep a row only if it exists in BOTH tables and the price matches:
--   pool (step 4)   p1_gifts            result
--   -------------   -----------------   --------
--   32 (900)        32 (points 900)     keep
--   33 (950)        33 (points 950)     keep
--   (not in pool)   34 (points 1000)    excluded
--   36 (1500)       36 (points 1500)    keep
--
--   => final P1 = [ 32, 33, 36 ]
```

Next → step 11.1, step 11.2

#### Step 11.1

IF P1 is empty

→ go back to step 7 to rebuild the discount (re-runs 7→10; step 10 persists it as usual).

Next → step 7

#### Step 11.2

IF P1 has ≥ 1 gift

→ continue (step 12)

Next → step 12

### Step 12

**Build P2 — pricier gifts to aim for.**

```sql
-- :p1_ids = the STORED product_highlight ids (the up-to-4 highlighted gifts), NOT the step-11 survivors.
--           Keeps the whole P2/P3 split on one snapshot (same basis as productHighestPrice).
-- Step 12: P2 = up to 6 gifts AT OR ABOVE the target: 3 nearest + 3 farthest.
-- nearest 3 at/above:  (>= so a gift priced exactly at the target isn't lost between P2 and P3)
SELECT * FROM pool
WHERE point_price >= {{productHighestPrice}} AND id NOT IN (:p1_ids)
ORDER BY point_price ASC  LIMIT 3;

-- farthest 3 above (excluding the 3 just taken):
SELECT * FROM pool
WHERE point_price >= {{productHighestPrice}} AND id NOT IN (:p1_ids, :p2_near_ids)
ORDER BY point_price DESC LIMIT 3;

-- union the two, dedupe; fewer than 6 exist -> take what exists.  :p2_ids = both sets combined.
```

Next → step 13

### Step 13

**Build P3 — cheaper, soon-reachable gifts.**

```sql
-- Step 13: P3 = up to 4 cheaper gifts, nearest BELOW the target.  :p2_ids = all of P2 (near + far).
SELECT * FROM pool
WHERE point_price < {{productHighestPrice}} AND id NOT IN (:p1_ids, :p2_ids)
ORDER BY point_price DESC LIMIT 4;                  -- nearest below first

-- Fallback (no gift below the target): nearest ABOVE instead, up to 4:
SELECT * FROM pool
WHERE point_price > {{productHighestPrice}} AND id NOT IN (:p1_ids, :p2_ids)
ORDER BY point_price ASC LIMIT 4;
```

Next → step 14

### Step 14

**Return the gifts grouped P1 → P2 → P3.**

Build `rewards[]` in that order; each item carries `section` (`p1/p2/p3`); P1 items add `discountPct`, `originalPoints`, `discountExpiration`.

**Response — shape stays { rewards: [...] }; P1 items add FOMO fields**

```json
{
  "success": true, "code": 200, "message": "",
  "result": { "rewards": [
    { "id": 32, "name": "...", "points": 900, "image": "https://.../..png",
      "category": "...", "badge": "hot", "showOnHome": true, "section": "p1",
      "discountPct": 10, "originalPoints": 1000, "discountExpiration": "2027-01-08T16:59:59Z" },
    { "id": 35, "...": "...", "section": "p2" },
    { "id": 31, "...": "...", "section": "p3" }
  ] }
}
• points = real TADA price (point_price). originalPoints = stored fakeOriginalPrice.
• discountPct / originalPoints / discountExpiration: P1 only; discountExpiration identical on all P1 (one countdown).
• image = gift_image_url (full URL; reuse today's /catalog item DTO AppCatalogItemDto — no imageFileCode). Backend does NOT send coins_short / lots / progress (FE owns them).
```

*(this path ends here)*
