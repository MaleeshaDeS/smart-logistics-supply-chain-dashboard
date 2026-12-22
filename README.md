# Logistics Performance Dashboard

A one-page Power BI Desktop dashboard that tracks shipment delays, waiting times and truck performance.

## Data
`smart_logistics_dataset.csv`: 1,000 records, 16 columns, 10 trucks, January to December 2024.

Key fields: `Timestamp`, `Asset_ID`, `Shipment_Status`, `Traffic_Status`, `Waiting_Time`, `Asset_Utilization`, `Logistics_Delay` (1 = delayed) and `Logistics_Delay_Reason`.

## Dashboard contents
- **KPI cards:** Total Shipments, Delay Rate, Avg Waiting Time, Avg Asset Utilization
- **Charts:** delay rate by month, shipments by status, delayed shipments by reason, delay rate by traffic status
- **Table:** shipments, delay rate and waiting time per truck
- **Slicers:** truck and traffic status

## Setup
1. Install Power BI Desktop (Windows).
2. Choose **Get data > Text/CSV**, select the dataset and click **Load**.
3. Rename the table to `shipments`.
4. Add the DAX measures from `logistics_queries.md`.
5. Build the visuals listed above.

If you already have the saved `.pbix` file, just open it. To reload the data from a new location, use **Transform data > Data source settings**.

## Key findings
| Metric | Value |
|---|---|
| Total shipments | 1,000 |
| Delay rate | 56.6% |
| Average waiting time | 35.06 minutes |
| Average asset utilization | 79.6% |

- Delay rate is 100% in heavy traffic, against about 35-36% for detour and clear.
- Truck_10 has the highest delay rate (64.8%) and Truck_5 the lowest (49.5%).
- Weather is the most common recorded reason among delayed shipments (151).

## Data limitations
- 147 delayed shipments have the reason "None".
- Some shipments marked Delivered or In Transit are also flagged as delayed. Delay metrics use `Logistics_Delay`, not `Shipment_Status`.
- Coordinates are spread across the whole globe and the heavy-traffic delay rate is exactly 100%, so the data may be synthetic. Treat the findings as illustrative.
