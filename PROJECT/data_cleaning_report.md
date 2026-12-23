# Data Cleaning & Preparation Report

**Project:** Olist — Late Delivery and Returning Customers  
**Notebook:** `cleaning_data.ipynb`  
**Output Dataset:** `olist_first_orders.csv` (`52,529` rows × `15` columns)  
**Unit of Analysis:** One row per `customer_unique_id` (each eligible customer's first delivered order)

---

## 1. Source Files Used vs. Not Used

Out of the 9 CSV files in `Dataset/`, only **3** were loaded and used:

| File | Rows | Columns | Role |
|---|---:|---:|---|
| `olist_orders_dataset.csv` | 99,441 | 8 | Order status, purchase/delivery/estimated timestamps |
| `olist_customers_dataset.csv` | 99,441 | 5 | Maps `customer_id` (per order) → `customer_unique_id` (real customer) |
| `olist_order_reviews_dataset.csv` | 99,224 | 7 | Review scores for Q2 only |

The remaining 6 files in `Dataset/` (`olist_geolocation_dataset.csv`, `olist_order_items_dataset.csv`, `olist_order_payments_dataset.csv`, `olist_products_dataset.csv`, `olist_sellers_dataset.csv`, `product_category_name_translation.csv`) were **not loaded or used**.

---

## 2. Columns Removed, Kept, and Added

### Columns Removed from `olist_first_orders.csv`
- **None** from `orders` or `customers` — all 8 columns from `orders` and all 5 columns from `customers` (joined on `customer_id`, keeping 12 unique columns) are retained in `olist_first_orders.csv`.

### Columns Not Carried Forward from `reviews` (Q2 Join Only)
When left-joining deduplicated `reviews` in Cell 11, only `order_id` and `review_score` were kept. The following **5 columns** from `reviews` were excluded (not saved to `olist_first_orders.csv`):

| Excluded Column | Reason |
|---|---|
| `review_id` | Not needed after keeping latest review per `order_id` |
| `review_comment_title` | Free text, **87,656 / 99,224 (88.3%) missing** |
| `review_comment_message` | Free text, **58,247 / 99,224 (58.7%) missing** |
| `review_creation_date` | Used only to sort and pick the latest review per order |
| `review_answer_timestamp` | Not needed for Q1 or Q2 |

### `review_score` Location
- `review_score` is **left-joined and saved** in `olist_first_orders.csv` (`52,529` rows, with **`387` missing values** for orders that had no review). Q1 uses all `52,529` rows; Q2 drops those `387` missing rows (`data = first.dropna(subset=["review_score"]).copy()`, **`52,142` rows**).

### Derived Columns Added to `olist_first_orders.csv` (2 new columns)

| Column | Type | Definition |
|---|---|---|
| `late` | `bool` | `True` if `order_delivered_customer_date.dt.normalize() > order_estimated_delivery_date.dt.normalize()` (delivered on a calendar day strictly after the estimated delivery date) |
| `returned` | `bool` | `True` if the same `customer_unique_id` placed another order where `0 < (order_purchase_timestamp - first_delivery_date) <= 180 days` |

---

## 3. Data Type Conversions & Deduplication

### Date Parsing (Cell 2)
Converted from text to `datetime` on load via `parse_dates`:
- `order_purchase_timestamp`
- `order_delivered_customer_date`
- `order_estimated_delivery_date`

### Deduplication
- **`orders`**: `0` duplicate `order_id` rows.
- **`customers`**: `0` duplicate `customer_id` rows (`96,096` unique `customer_unique_id` values).
- **First-order selection (Cell 5)**: Sorted `orders ⋈ customers` by `order_purchase_timestamp` ascending and kept the **first** row per `customer_unique_id` (`96,096` customers; `3,345` subsequent orders excluded from the `first` table, though still kept in `df` so repeat purchases could be detected in Cell 8).
- **`reviews` (Cell 11)**: Found **`551` duplicate `order_id` rows** (`99,224` rows across `98,673` unique orders). Sorted by `review_creation_date` and kept the **latest** review per `order_id` (`keep="last"`).

---

## 4. Row Filtering & Removal Summary

| Step | Rows Remaining | Rows Removed | Reason |
|---|---:|---:|---|
| Raw `orders` joined with `customers` (inner join on `customer_id`) | 99,441 | 0 | 1-to-1 match on `customer_id` |
| Keep each customer's first order (`drop_duplicates("customer_unique_id")`) | 96,096 | 3,345 | Subsequent orders excluded from unit of analysis (still referenced when flagging `returned`) |
| Keep `order_status == "delivered"` | 93,255 | 2,841 | Non-delivered orders lack a completed delivery (`shipped`: 1,079; `unavailable`: 589; `canceled`: 565; `invoiced`: 307; `processing`: 294; `created`: 5; `approved`: 2) |
| Remove missing `order_delivered_customer_date` | 93,247 | 8 | Delivered status but missing delivery timestamp (excluded automatically by `<= limit`) |
| Keep `order_delivered_customer_date <= 2018-03-04` | **52,529** | 40,718 | Ensures every customer has a full 180-day observation window before `2018-08-31` |
| **Q2 only:** Drop missing `review_score` after left join with deduplicated `reviews` | **52,142** | 387 | Eligible first orders with no matching review row (kept as `NaN` in `olist_first_orders.csv` for Q1; excluded from Q2 only) |

### Note on Follow-Up Order Gaps (Cell 8)
When matching all customer orders in `df` to each eligible customer's first delivery date (`54,941` pairs):
- **`1,070` orders** had `0 < gap <= 180 days`, belonging to **`966` unique returning customers** (`returned = True`).
- **`545` orders** had `gap > 180 days` (outside the 180-day window).
- **`53,326` orders** had `gap < 0` (`52,529` are each customer's own first order, and `797` are additional orders placed before the first order was delivered).

---

## 5. Missing Values Audit

### Before Cleaning (Raw Tables)
- **`orders`**:
  - `order_approved_at`: `160`
  - `order_delivered_carrier_date`: `1,783`
  - `order_delivered_customer_date`: `2,965`
- **`customers`**: `0` missing values.
- **`reviews`**:
  - `review_comment_title`: `87,656`
  - `review_comment_message`: `58,247`

### After Cleaning (`olist_first_orders.csv`, 52,529 rows × 15 cols)
- `order_approved_at`: **`14`** missing (retained; not used in Q1 or Q2)
- `order_delivered_carrier_date`: **`1`** missing (retained; not used in Q1 or Q2)
- `review_score`: **`387`** missing (eligible first orders with no review; retained as `NaN` for Q1, dropped for Q2)
- All other 12 columns (including `order_purchase_timestamp`, `order_delivered_customer_date`, `order_estimated_delivery_date`, `late`, `returned`): **`0` missing values**.

### Data Quality Checks on Final Sample
- Delivered before purchase (`order_delivered_customer_date < order_purchase_timestamp`): **`0` rows**
- Missing `review_score` in Q2 `data` (`52,142` rows): **`0` rows**
- `review_score` range in Q2 `data`: **`1` to `5`** (valid)
- Purchase date range in `olist_first_orders.csv`: `2016-09-15 12:16:38` to `2018-03-02 11:34:37`
- Delivery date range in `olist_first_orders.csv`: `2016-10-11 13:46:32` to `2018-03-03 21:48:25`
- Outliers: **None deleted** (no auto-trimming applied)

---

## 6. Final Dataset Schema (`olist_first_orders.csv`)

15 columns × 52,529 rows:

1. `order_id`
2. `customer_id`
3. `order_status`
4. `order_purchase_timestamp`
5. `order_approved_at` *(14 missing)*
6. `order_delivered_carrier_date` *(1 missing)*
7. `order_delivered_customer_date`
8. `order_estimated_delivery_date`
9. `customer_unique_id`
10. `customer_zip_code_prefix`
11. `customer_city`
12. `customer_state`
13. `late` *(derived boolean)*
14. `returned` *(derived boolean)*
15. `review_score` *(left-joined from deduplicated `reviews`; 387 missing)*

---

## 7. Summary of Statistical Results Produced

### Q1 — Late Delivery vs. Returning Within 180 Days (`n = 52,529`)
- **Late first orders:** `2,670` (`36` returned = **1.35%**, `2,634` not returned)
- **On-time first orders:** `49,859` (`930` returned = **1.87%**, `48,929` not returned)
- **Chi-square test:** χ² = `3.471`, dof = `1`, p = `0.0625`
  - Expected counts all ≥ 5 (minimum expected count = `49.10`) → assumption satisfied
- **Relative risk (late vs. on-time):** `0.723`, 95% CI `(0.519, 1.006)`

### Q2 — Late Delivery vs. Review Score (`n = 52,142`)
- **Late (`n = 2,600`):** mean = **`2.29`** (SD = `1.58`, median = `1.0`)
- **On-time (`n = 49,542`):** mean = **`4.27`** (SD = `1.15`, median = `5.0`)
- **Welch t-test:** t = `-63.05`, df = `2,745.49`, p < `0.0001` (underflows to `0.0` in float64), 95% CI `(-2.05, -1.92)`
- **Mann-Whitney U:** U = `24,091,072.5`, p < `0.0001` (underflows to `0.0` in float64)

---

## 8. Implementation Note

- In **Cell 10**, `table.loc[[True, False], [True, False]]` was replaced with `table.reindex(index=[True, False], columns=[True, False]).values` because pandas treats a list of booleans passed to `.loc` as a boolean mask rather than label reordering (which returned a 1×1 slice and raised `ValueError` in `Table2x2`).
