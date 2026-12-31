# Physical Inventory in the Mobile App — Plan

> Status: **plan only, no code changed.** Written from the code; the site was not opened and the database was not checked.
> The mobile app's source is not in this folder, so the app side is described as screens and API calls.
> `BACKEND` = `SILKRUTE_MULTI_STORE_BACKEND`, `FRONTEND` = `SILKRUTE_MULTI_STORE_FRONTEND`. Paths starting with `services/` are inside `BACKEND/src/`.

## 1. Goal and decisions

Let warehouse users add products to Physical Inventory (`/master/warehouse/physical-listing`) from the app.

| Topic | Decision |
|---|---|
| Location | **Shelf only.** One unique shelf code. No trolley scan, on the app or the website. |
| Order status | **Not used.** It is not checked and not changed. An order search only finds the product. |
| Expiry | **One row per expiry. Adding stock never overwrites an old expiry.** |
| Correcting an expiry | Anyone with Physical Inventory access |
| API | `/beta/mobile` only |

## 2. Flowchart

If the chart looks small here, open [app-integration-flowchart.html](app-integration-flowchart.html) in a browser and scroll normally.

```mermaid
%%{init: {"flowchart": {"useMaxWidth": false}}}%%
flowchart LR
    A[Open Inventory in app] --> B[Scan shelf]
    B --> B1{Valid shelf?}
    B1 -->|No| B
    B1 -->|Yes| C{Search type}

    C -->|SKU / ASIN / Title| D[Search products]
    C -->|Order ID / LM Tracking / Index item ID| E[Find order items, then their products]
    D --> F{Product found?}
    E --> F
    F -->|No| G[Enter product manually]
    F -->|Yes| H[Select product, old expiry pre-filled]
    G --> I
    H --> I[Check quantity and expiry]

    I --> J[Print SKU barcode]
    J --> K[Move to Physical Inventory]
    K --> L{Same product, store, shelf AND expiry?}
    L -->|Yes| M[Add quantity to that row]
    L -->|No| N[Create new row]
    M --> O[Write IN log]
    N --> O
    O --> P[Next product, same shelf stays selected]
```

## 3. Remove the trolley scan

**What the trolley does today:** it is saved on the stock row, shown in the listing and logs, and used to match rows. It does not decide where the product is kept. The shelf does that, and the rack is found from the shelf.
It also causes a problem: the same product on the same shelf becomes two rows if a different trolley was scanned.

**The backend already accepts a shelf without a trolley.** Only the website forces the scan.
This change is for Physical Inventory only. Trolleys stay in Receiving, QC, Packing and Dispatch.

### 3.1 Make the shelf code truly unique

Today the check (`assertUniqueShelfCode`) is **case-sensitive**, but the scan is **not**. So `SH-01` and `sh-01` can both be created, and a scan returns either one. The database has no unique rule.

`BACKEND/src/services/warehouse/rack/rack.core.js` (line 331): ignore case in the check.

```js
const escaped = shelfCode.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
const query = {
  shelf_code: { $regex: `^${escaped}$`, $options: "i" },
  status: { $ne: 2 },
};
```

`BACKEND/src/models/shelf.model.js` (line 49): replace the normal index with a unique one. Deleted shelves are ignored.

```js
shelfSchema.index(
  { shelf_code: 1 },
  {
    name: "uniq_active_shelf_code",
    unique: true,
    collation: { locale: "en", strength: 2 },
    partialFilterExpression: { status: { $lt: 2 } },
  }
);
```

Rename any duplicate shelf codes and reprint their labels **first**, or the index will not build.

### 3.2 Backend

| File | Change |
|---|---|
| `services/warehouse/rack/rack.core.js` (755–759) | Remove trolley from the row match (code in section 4) |
| same file (770–774) | Remove the trolley comparison, or old rows will write a false "Location change" log |
| `services/inventory-assignment/assign/assign.core.js` (101) | Require a physical location. A trolley alone is no longer enough |
| `services/inventory-assignment/fba/fba.core.js` (475) | FBA return: match by rack and shelf, not trolley |
| `services/warehouse/shared.js` (87) | Remove the Trolley column from the export |

Keep the `trolley_id` field, so old logs still show it.

### 3.3 Website

`FRONTEND/.../warehouse/inventory-assignment/`

| File | Change |
|---|---|
| `inventory-assignment-detail.component.html` | Remove "Step 1: Scan Trolley" and the trolley box. Unlock shelf and search. Fix the "scan trolley and shelf" messages |
| `inventory-assignment-detail.component.ts` | Remove `scanTrolley()`, `changeTrolley()` and every `currentTrolley` check (search, select, manual add, print, save, focus). `isLocationReady()` checks the shelf only |
| same file (1174, 1368, 1423) | Remove `trolley_id` from the request |
| `physical-listing.component.html` (152, 247) | Remove the Trolley column |

- **On Edit, leave `trolley_id` out. Do not send `null`.** With `null`, the backend logs a false "moved out from trolley" stock-out.
- **Release this before the app.** The Edit page also requires a trolley today, so rows added by the app could not be corrected.

### 3.4 Old data (one time, after a backup)

1. Rows with a trolley but **no shelf**: assign a shelf first, or their location is lost.
2. Rows with the same product, store, shelf and expiry but different trolleys: merge into one row, add up the quantity and log it.
3. All other rows: no change needed.

## 4. Remove the expiry overwrite

**Confirmed in code.** `assignRackToInventory()` finds the old row without checking expiry, adds the quantity and replaces the expiry.
Example: 5 pcs of 06/2027 plus 3 pcs of 01/2028 becomes **8 pcs of 01/2028**.

### Change 1: `BACKEND/src/services/warehouse/rack/rack.core.js`

Match by expiry instead of trolley (line 755):

```diff
-    if (trolley_id) {
-      existingQuery.trolley_id = trolley_id;
-    } else {
-      existingQuery.trolley_id = null;
-    }
+    const expiryDate = api.normalizeExpiryDate(assignmentBody.expiry_date);
+    existingQuery.expiry_date = expiryDate
+      ? { $in: [expiryDate, expiryDate.replace(/^0/, "")] } // old rows may be "6/2027"
+      : { $in: [null, ""] };
```

Remove the overwrite (line 829):

```diff
-      if (assignmentBody.expiry_date !== undefined) {
-        existingAssignment.expiry_date = api.normalizeExpiryDate(
-          assignmentBody.expiry_date
-        );
-      }
```

Result: the two expiries stay as two rows. Stock without an expiry gets its own row. This fixes the website and the app together.

### Change 2: `FRONTEND/.../order-details/order-details.component.ts` (947–958)

If the product already exists, **Move to Physical Inventory** opens the **Edit** page of the old row. The new expiry and quantity typed there replace the old ones.
Remove this block, so the button always opens the **Add** page.

### Change 3: `BACKEND/src/services/warehouse/inventory/inventory.core.js` (1103)

Edit stays open to everyone, for correcting mistakes. Two additions:
- Log old expiry → new expiry with the user. Nothing records the old value today.
- If another row already has the corrected expiry on that shelf, ask the user and merge the two rows.

Edit corrects the **whole row**. The page should say so and point to Add for new stock.

### Change 4: code that reads only one stock row

With one row per expiry, a product will have more rows. These places need an update:

| File | Problem | Change |
|---|---|---|
| `silkrute-amazon-cron-manage/.../get-order.controller.js` (1076) | FBA orders deduct from any row | Use the earliest expiry first. It is stored as text (`MM/YYYY`), so sort by year, then month |
| `services/warehouse/picklist/picklist.core.js` (131) | Needs **one** row with the full quantity. An order of 5 is skipped if stock is 3 + 2 | Use the total of all rows |
| `services/inventory-assignment/fba/fba.core.js` (482) | FBA return fails with "Multiple records found" if the original row is gone | Match by expiry too, or let the user choose |

**Limit:** rows already mixed in the past cannot be separated by code. They need a physical check.

## 5. APIs

Follow the current app pattern: `routes/v1/mobile/beta-mobile.route.js` → `beta-mobile.validation.js` → `beta-mobile.controller.js` → new file `services/beta-mobile/inventory.core.js`.

### Reuse (already built, also reachable under `/beta`)

| Step | API | Body |
|---|---|---|
| Scan shelf | `POST /inventory-assignment/scan-shelf/:userId` | `{ shelf_code }` |
| Product not found | `POST /inventory-assignment/manual-product/:userId` | `{ sku, title, tp, asin }` (prepares only, does not save) |
| Print barcode | `POST /barcode/print` | `{ barcode: sku, title, qty }` |

### New API 1 — Search: `POST /beta/mobile/inventory/search/:userId`

```json
{ "search_type": "lm_tracking_no", "search_value": "9400...", "page": 1, "limit": 20 }
```

| `search_type` | How it finds the product |
|---|---|
| `sku`, `asin`, `title` | Existing `searchFbmProducts()`, same as the website |
| `order_number` | `tbl_order_items`, exact match |
| `line_item_id` | `tbl_indexed_line_items`, exact match → order item |
| `lm_tracking_no` | `tbl_orders.lm_tracking_no` → order number → order items |

For the last three, match the order item to a product by SKU, then ASIN, within the store. If nothing matches, return a manual entry with the order's title and image.

```json
{
  "status": 200,
  "data": [{
    "product": { "product_id": "...", "sku": "ABC-1", "asin": "B0...", "title": "...", "is_manual_entry": false },
    "order": { "order_number": "111-...", "order_item_id": "OI111", "qty": 1 },
    "existing_stock": [{ "shelf_code": "SH-001", "quantity": 5, "expiry_date": "06/2027" }],
    "suggested_expiry": "06/2027"
  }]
}
```

`order` is `null` for SKU, ASIN and Title.

**Expiry pre-fill:** one old expiry → fill it. Several → let the user pick. None → leave empty. Always show "Check the expiry on the pack", because a new batch can differ.

### New API 2 — Add: `POST /beta/mobile/inventory/add/:userId`

```json
{
  "request_id": "uuid-from-app",
  "source": "lm_tracking_no",
  "shelf_id": "...",
  "product_id": "...",
  "order_number": "111-...",
  "order_item_id": "OI111",
  "quantity": 1,
  "expiry_date": "06/2027"
}
```

For a manual entry, send `is_manual_entry`, `manual_sku`, `manual_title`, `manual_tp` and `manual_asin` instead of `product_id`.

Backend steps:
1. Check permission, and that `request_id` is new.
2. Save through the existing `assignToLocation()`, so website and app share the same logic.
3. Save `source`, `order_number` and `order_item_id` in the IN log.

| Code | Meaning | App shows |
|---|---|---|
| 200 / 201 | Added to old row / new row created | Success, ready for next product |
| 400 | Wrong quantity or expiry | Field error |
| 403 | No permission | "Not allowed" |
| 404 | Shelf or product not found | Scan again |
| 409 | Same `request_id` already used | "Already saved" |

**New fields:** `source`, `order_number` and `order_item_id` in `tbl_inventory_logs`, and a small collection with a unique `request_id`.

## 6. Loopholes

| # | Problem | Handling |
|---|---|---|
| 1 | **Label Gen (or any active) order added by mistake** | **Not blocked**, because status is not used. The order number is saved in the log, so it can be found and reversed |
| 2 | Same order item added twice | Search shows "Already added on 28 Dec by X" from the log. The user can still continue |
| 3 | Double tap or weak network retry | `request_id`, and the button is disabled while saving |
| 4 | Wrong shelf still selected | Always show the shelf at the top, with **Change shelf** |
| 5 | Trolley label scanned as a shelf | Rejected as an invalid shelf code |
| 6 | One tracking number has several items | Show all and let the user pick |
| 7 | Long courier barcode (30+ digits) | Remove the first 8 digits, as Dispatch does today |
| 8 | Tracking not found (new label or customer return) | Search by Order ID |
| 9 | Quantity changed after printing | Ask to print again |
| 10 | Printed but not saved | Keep the item on screen as "Printed, not saved" |
| 11 | Expired product | Warn. The backend accepts past dates today |

**Backend gaps to fix with the new APIs**
- **Permission** is checked only in the website. Any logged-in user can call `/inventory-assignment/*`.
- **Validation does not run** on `/inventory-assignment/*`, so write proper rules for the new APIs.
- **Two saves at the same moment can lose quantity.** Use an atomic `$inc`.
- **`lm_tracking_no` has no index in the code.** Add one if the database has none, or scans will be slow.

## 7. Build order

1. Fix duplicate shelf codes, then add the unique shelf rule.
2. Assign shelves to trolley-only rows.
3. Release the trolley removal and expiry fix together, backend and website (sections 3 and 4).
4. Merge the leftover trolley duplicates.
5. Build the Search and Add APIs.
6. Build the app screens: Shelf → Search → Quantity and expiry → Print → Save.

**Must-pass tests**
- Stock can be added and edited with a shelf only, on the website and the app.
- `SH-01` and `sh-01` cannot both exist.
- Same product and shelf with two expiries: two rows. Same expiry: one row, quantity added.
- Adding to an old row that has a trolley: quantity is added, with no false movement log.
- Order Details button on an existing product: the old row's expiry is unchanged.
- Order ID, LM Tracking and Index item ID find the right product, and the order status is unchanged.
- An order of 5 is picked from stock of 3 + 2.
