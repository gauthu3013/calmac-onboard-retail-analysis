# Data

The dataset was supplied by CalMac for an MSc applied project and is **not included** in this repository.

To re-run the notebook you need the original workbook, `CalMac_Combined_Dataset.xlsx`, placed in the same folder as the notebook (or change `DATA_PATH` in step 1).

## What the workbook contains

| Sheet | Rows | Columns | What one row is |
|---|---|---|---|
| `Passenger_Data` | 30,000 | 37 | One passenger journey: route, segment, group size, queue wait, screens, stock issues, spend, stated reason for not buying |
| `Transactions` | 31,073 | 10 | One item bought, linked to a journey by `passenger_journey_id` |
| `Route_KPIs` | 144 | 14 | One route in one month (12 routes x 12 months) |

The notebook checks that every transaction links to a journey and that transaction revenue matches passenger spend to the penny (£189,870.39) before any analysis runs.
