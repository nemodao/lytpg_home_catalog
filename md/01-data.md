# Home Reward Layout – data model

The Home Personalized Catalog needs 1 new table (`point_personalized_discount`, section 2.1) and 1 new column on `point_program` (`tz_minutes`, section 2.2).

| # | Table | Used for | One row is |
|---|---|---|---|
| 1 | `point_personalized_discount` | The personalized Home discount (written by the catalog API) | 1 client's current discount |
| — | `point_program` (+1 column) | Program timezone for the countdown | existing program config |

### 2.1 `point_personalized_discount`: the discount

- Each row = the personalized discount of 1 client: the P1 gifts (up to 4), their fake discount, and the shared countdown.
- Written by the catalog API only. No admin screen writes this table.
- 1 row per client (`UNIQUE(client_id)`). A refresh overwrites the whole row in place (UPSERT); no history is kept. Last writer wins.
- Guests are not stored; their discount is computed in memory for the response only.

| Column | Type, default | Meaning |
|---|---|---|
| `id` | bigint unsigned, PK | Discount row ID |
| `client_id` | bigint | Client the discount belongs to (`crm_customer_base.client_id`). |
| `create_date` | datetime | now (UTC), written on creation and on every refresh.<br>`discount_expiration` is computed from this exact value. |
| `coin_balance` | bigint | Available Coin balance at creation (same as `/get-point`: `SUM(point_lot.point_balance)` where `point_balance` > 0 and `point_expiration_time` > now).<br>Used to pick the P1 gifts and size the window. |
| `product_highlight` | json | The P1 gifts: up to 4, ascending `point_price`.<br>`[{productId, points, discountPct, fakeOriginalPrice}]`.<br>`productId` = `point_featured_gift.id`.<br>`points` = `point_price` at creation (used to detect a price change → drop the card).<br>`discountPct` = `10 + (CRC32(productId) MOD 11)` — deterministic per gift (same % for every user & every refresh), range 10–20; CRC32 = standard CRC-32 (e.g. MySQL `CRC32()`) over the id's decimal string.<br>`fakeOriginalPrice` = `ROUND(points / (1 − discountPct/100))`, the struck-through price. |
| `product_highest` | bigint | `point_featured_gift.id` of the most expensive P1 gift. |
| `product_highest_price` | bigint | `point_price` of `product_highest` at creation. Drives the P2 / P3 selection. |
| `coin_target` | bigint | `product_highest_price` − `coin_balance`. The Coin still needed for the most expensive P1 gift.<br>≤ 0 only when no gift is priced above `coin_balance`. |
| `average_earn_coins_per_day` | decimal(18,4) | Trading-earned Coin in the 15 days before `create_date`, ÷ 15 (weekends included).<br>`SUM(point_ledger.point_amount)` where `type` = 1 (EARN), `source_type` = 1 (task), the lot's `task_log_table` = 'point_task_trading_log', and `create_date` − 15 days ≤ `point_ledger.create_date` < `create_date`. Trading only, not check-in. |
| `discount_day` | decimal(10,4) | Length of the discount window in days. Computed by the catalog API (formula in the Logic tab):<br>special (`coin_balance` = 0, or avg = 0, or `coin_target` ≤ 0) = 2.<br>else `(coin_target / avg) × 0.6`, +2 if the window covers a Sat/Sun (`tz_minutes`), capped at 7. |
| `discount_expiration` | datetime | `create_date` + `discount_day`, rounded up to 23:59:59 of that date in the program's `tz_minutes` (2.2), stored as UTC.<br>The single countdown shared by all P1 cards. |
| `exit_coin` | bigint | `FLOOR(coin_balance × 0.7)`. Exit gate: on the next Home open, if `coin_balance` > 0 and live balance ≤ `exit_coin`, the discount is refreshed.<br>`coin_balance` = 0 → `exit_coin` = 0 → this gate never fires. |
| `update_date` | datetime, CURRENT_TIMESTAMP ON UPDATE | Last refresh time (UTC). |

DDL point_personalized_discount

```sql
CREATE TABLE `point_personalized_discount` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `client_id` bigint NOT NULL COMMENT '客户ID (crm_customer_base.client_id，有符号与源表对齐)',
  `create_date` datetime NOT NULL COMMENT 'discount创建时间：接口写入now(UTC)，与计算discount_expiration同一值',
  `coin_balance` bigint NOT NULL COMMENT '创建时可用Coin余额快照（与/get-point一致）',
  `product_highlight` json NOT NULL COMMENT 'P1精选礼品，最多4个，按point_price升序：[{productId, points, discountPct, fakeOriginalPrice}]；points=创建时point_price，用于检测改价后撤卡',
  `product_highest` bigint NOT NULL COMMENT 'P1中最贵礼品ID (point_featured_gift.id)',
  `product_highest_price` bigint NOT NULL COMMENT 'product_highest 的 point_price',
  `coin_target` bigint NOT NULL COMMENT 'product_highest_price - coin_balance',
  `average_earn_coins_per_day` decimal(18,4) NOT NULL COMMENT '近15天交易所得Coin/15（含周末）',
  `discount_day` decimal(10,4) NOT NULL COMMENT '折扣窗口天数（上限7天）',
  `discount_expiration` datetime NOT NULL COMMENT 'create_date+discount_day，按program时区进位到当天23:59:59，存UTC',
  `exit_coin` bigint NOT NULL COMMENT 'floor(coin_balance*0.7)；coin_balance>0且实时余额≤此值时discount刷新',
  `update_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '最后更新时间（每次refresh整行UPSERT覆盖）',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_client` (`client_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='每客户个性化Home礼品discount（每客户一行，UPSERT原地覆盖）';
```

### 2.2 `point_program`: new column `tz_minutes`

- Existing program table; this feature adds only `tz_minutes`. Every other column is unchanged.
- Used for: rounding `discount_expiration` to end of day, and deciding Sat/Sun in the weekend rule, in the program's own timezone.

| Column | Type, default | Meaning |
|---|---|---|
| `tz_minutes` | int, 420 | Program timezone offset in minutes (420 = GMT+7).<br>Set per program by admin on the program form (a new field, outside this spec).<br>Existing rows take 420 on ALTER. |

DDL change (ALTER)

```sql
ALTER TABLE `point_program`
  ADD COLUMN `tz_minutes` int NOT NULL DEFAULT 420
  COMMENT '活动显示时区(UTC偏移分钟)，如420=GMT+7；用于 discount_expiration 当天进位与周末判断';
```

### 2.3 Index note

No new index is required. The per-client lookup uses `uk_client` (`client_id`); the 15-day average on `point_ledger` is covered by the existing `idx_client_date` (`client_id`, `create_date`).
