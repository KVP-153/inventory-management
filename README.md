# Restaurant Inventory & Recipe-Based Stock Automation (n8n)

An event-driven n8n workflow that keeps a restaurant/kitchen inventory in sync by automatically deducting ingredients when menu items are sold, recording vendor stock deliveries, and emailing a low-stock alert when an item's on-hand quantity drops below its minimum threshold.

## Overview

**What it does:** The workflow listens to two Google Forms/Sheets sources — a daily sales log ("recipes made in a day") and a raw-materials intake log ("new ingredients added to stock") — and uses each new row to recalculate ingredient stock levels in a central inventory spreadsheet. It looks up recipe requirements, converts units where needed, computes the new stock quantity, writes it back to Google Sheets, and sends a Gmail alert when stock falls below the configured minimum.

**Who would use it:** A small restaurant, café, cloud kitchen, or bar owner/operator who tracks sales and deliveries through Google Forms and wants inventory numbers to update automatically instead of by hand.

**Problem it solves:** Manual inventory tracking in a kitchen is error-prone and time-consuming. This automation removes the manual step of recalculating "how much of ingredient X is left" every time a dish is sold or a delivery arrives.

**How it works at a high level:** Two independent Google Sheets triggers feed two parallel calculation branches (recipe consumption vs. vendor stock movement). Both branches converge on a single `Merge` node before writing the recalculated stock figure to the inventory sheet, which is then re-read and checked against its minimum stock level to decide whether a low-stock email should be sent.

> **Important — read this before deploying:** the two trigger branches converge on a single `Merge` node. In n8n, a default `Merge` node only emits an item once it has received one item from *each* input. Because the two triggers (sales log vs. delivery log) fire independently and are not related events, this can cause the workflow to withhold updates until an unrelated event happens to arrive on the other branch, or to pair unrelated sales and delivery events together by position. This is documented in detail in [`docs/architecture.md`](docs/architecture.md) and [Known Limitations](#known-limitations) below — review it before running this in production.

## Key Features

Only features confirmed in the workflow JSON are listed:

- **Automatic recipe-based ingredient consumption** — when a sales row is added, the workflow looks up the recipe, calculates the ingredient quantity required, and subtracts it from current stock.
- **Vendor stock-movement processing** — a second trigger records new rows for **Stock In**, **Stock Out**, and **Waste** entries and adjusts inventory accordingly (add for Stock In, subtract for Stock Out/Waste).
- **Unit conversion** — automatic gram → kilogram and millilitre → litre conversion when the recipe/vendor unit differs from the stored inventory unit.
- **Inventory update in Google Sheets** — recalculated stock is written back to the inventory spreadsheet with a `Last Updated` timestamp.
- **Minimum stock level check** — after an update, the item is re-read and compared against its configured minimum stock level.
- **Low-stock email alert** — a Gmail notification is sent automatically when current stock falls below the minimum stock level.

Not confirmed / not implemented in this JSON: dashboards, purchase-order generation, multi-channel alerts (Slack/WhatsApp), analytics, or a database backend. See [Future Improvements](#future-improvements).

## Workflow Architecture

```text
INVENTORY MANAGEMENT AUTOMATION
                              │
             ┌────────────────┴────────────────┐
             │                                 │
             ▼                                 ▼
   RECIPES MADE IN A DAY          NEW INGREDIENTS ADDED TO STOCK
             │                                 │
             ▼                                 ▼
       Edit Fields1                       Edit Fields
             │                                 │
             ▼                                 ▼
          RECIPE                         Get Inventory
             │                                 │
             ▼                                 ▼
     code for recipe                         code
             │                                 │
             │                                 ▼
             │                               Merge
             │                                 ▲
             ▼                                 │
     READING INVENTORY                        │
             │                                 │
             ▼                                 │
   Code in JavaScript2                       │
             │                                 │
             └──────────────┐                 │
                            ▼                 │
                          Merge ◄─────────────┘
                            │
                            ▼
                     Update INVENTORY
                            │
                            ▼
                   Get row(s) in sheet
                            │
                            ▼
                         IF CHECK
                            │
                    Current Stock
                       < Minimum
                      Stock Level?
                       │         │
                     YES         NO
                       │         │
                       ▼         ▼
                Send Low Stock   END
                     Email
```

A screenshot of the actual n8n canvas is also included:

![Workflow diagram — n8n canvas](assets/workflow-diagram.png)

Mermaid version (renders inline on GitHub):

```mermaid
flowchart TD
    subgraph SalesBranch["Sales / Recipe Consumption Branch"]
        A1[Trigger: Sales row added<br/>sales input sheet] --> A2[Edit Fields1<br/>extract Menu Item, Quantity, Timestamp]
        A2 --> A3[RECIPE<br/>lookup recipe by Menu Item]
        A3 --> A4[code for recipe<br/>build sales+recipe object]
        A4 --> A5[READING INVENTORY<br/>lookup ingredient stock]
        A5 --> A6[Code in JavaScript2<br/>calculate Stock Used and New Stock]
    end

    subgraph StockBranch["Vendor Stock Movement Branch"]
        B1[Trigger: Row added<br/>raw materials intake sheet] --> B2[Edit Fields<br/>extract Ingredient, Entry Type, Quantity, Supplier, Cost]
        B2 --> B3[Get row(s) in sheet1<br/>lookup ingredient in stock sheet]
        B3 --> B4[code<br/>apply Stock In / Stock Out / Waste logic]
    end

    A6 --> M[Merge]
    B4 --> M
    M --> U[Update INVENTORY<br/>write New Stock + timestamp]
    U --> G[Get row(s) in sheet<br/>re-read inventory row]
    G --> I{If: Current Stock <<br/>Minimum Stock Level}
    I -->|true| E[Send a message<br/>Gmail low-stock alert]
```

## How It Works

1. A row is added to either the **sales input** sheet (dish sold) or the **raw materials intake** sheet (delivery/waste event) — each has its own Google Sheets Trigger polling every minute.
2. **Sales branch:** `Edit Fields1` extracts the menu item, quantity sold, and timestamp.
3. `RECIPE` looks up the matching recipe row by menu item in the recipes spreadsheet.
4. `code for recipe` combines the sales quantity with the recipe's ingredient, quantity-needed, and unit into a single object.
5. `READING INVENTORY` looks up the current stock, unit, and minimum stock level for that ingredient.
6. `Code in JavaScript2` calculates `Stock Used = Quantity Needed × Quantity Sold`, converts units if necessary, and computes `New Stock = Current Stock − Stock Used`.
7. **Stock branch (in parallel):** `Edit Fields` extracts ingredient, entry type (Stock In/Stock Out/Waste), quantity, supplier name, and cost from the intake row.
8. `Get row(s) in sheet1` looks up that ingredient's current stock and unit.
9. `code` converts units if necessary and applies Stock In (add), Stock Out (subtract), or Waste (subtract) logic to compute `New Stock`.
10. Both branches feed into a single `Merge` node.
11. `Update INVENTORY` writes the merged `New Stock` value, a `Last Updated` timestamp, and the minimum stock level back to the inventory sheet, matched by `Item Name`.
12. `Get row(s) in sheet` re-reads the just-updated inventory row.
13. `If` compares `Current Stock` to `Minimum Stock Level`.
14. If stock is below minimum, `Send a message` emails a low-stock alert via Gmail.

No steps beyond those present in the JSON are included. See [`docs/workflow-overview.md`](docs/workflow-overview.md) for the full node-by-node table and [`docs/data-flow.md`](docs/data-flow.md) for the data-flow diagram.

## Documentation

| Doc | Purpose |
|---|---|
| [`docs/setup-guide.md`](docs/setup-guide.md) | How to import and configure the workflow |
| [`docs/architecture.md`](docs/architecture.md) | Layered architecture and design notes |
| [`docs/workflow-overview.md`](docs/workflow-overview.md) | Node-by-node reference table |
| [`docs/integrations.md`](docs/integrations.md) | Google Sheets and Gmail integration details |
| [`docs/data-flow.md`](docs/data-flow.md) | How data moves end to end |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Common problems and fixes |
| [`docs/security.md`](docs/security.md) | What must never be committed, and why |

## Known Limitations

### Confirmed limitations (visible directly in the workflow JSON)

- **Merge node joins two unrelated triggers.** `Merge` has one input from the sales/recipe branch and one from the vendor stock branch. The node has no explicit `mode`/`combine` configuration, so it uses n8n's default combine-by-position behavior, which requires one item from *each* input before emitting anything. Since a sale and a delivery are unrelated, independent events, this can (a) delay inventory updates until both branches happen to fire, and (b) pair a sales-driven `New Stock` value with an unrelated delivery-driven `New Stock` value from the same execution slot. **This is the single most important item to review before production use.**
- **`Update INVENTORY` reads `{{ $json.Ingredient }}`** as the `Item Name` to match on, a field name that only exists in the sales-branch output (`Code in JavaScript2`). The vendor branch's `code` node outputs the field as `Item Name`, not `Ingredient`. Depending on how the Merge node resolves overlapping/missing fields, vendor-only stock movements may not reliably resolve an `Item Name` for the sheet update.
- **`Supplier Name` and `COST` are captured but never used downstream.** `Edit Fields` extracts them from the intake form, but no later node reads or persists them — they are effectively discarded.
- **The low-stock email recipient and lookup are hardcoded** to a single fixed address and a single row lookup (`Get row(s) in sheet`), with no loop over multiple low-stock items in one run.
- **No explicit error handling.** No `Error Trigger`, `Try/Catch`, `Continue On Fail`, or retry logic is configured on any node.
- **No de-duplication / idempotency check.** Nothing in the JSON prevents the same sheet row from being reprocessed if a trigger re-polls or a workflow is re-run.

### Potential improvements
See [Future Improvements](#future-improvements) — these are recommendations, not implemented functionality.

## Future Improvements

*(Recommendations only — none of the following exist in the current workflow.)*

- Replace the position-based `Merge` with two independent update paths, or a router that only proceeds with data from the branch that actually triggered.
- Add error handling / retries around Google Sheets and Gmail calls.
- Persist `Supplier Name` and `COST` for purchasing/spend history.
- Support additional unit conversions beyond g↔kg and ml↔l.
- Loop the low-stock check over all items instead of a single lookup per run.
- Move from Google Sheets to a proper database for concurrency safety.
- Add a purchase-order / reorder-suggestion automation.
- Add Slack/WhatsApp alerting alongside Gmail.
- Build a simple inventory dashboard and historical stock reporting.
- Add duplicate-event protection (e.g., idempotency keys per form submission).

## Requirements

- An active n8n instance (cloud or self-hosted)
- A Google account with access to Google Sheets and Gmail
- Three Google Sheets: sales input (Google Form responses), raw materials intake (Google Form responses), and a central inventory sheet
- A Google Sheets spreadsheet for recipes (menu item → ingredient → quantity needed → unit)

See [`docs/setup-guide.md`](docs/setup-guide.md) for full setup instructions.

## License

See [`LICENSE`](LICENSE).
