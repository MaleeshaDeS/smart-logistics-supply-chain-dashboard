# Logistics dashboard: DAX and SQL

## DAX measures (used in the dashboard)
Table name: `shipments`. Create each one separately with **New measure**.

```dax
Total Shipments = COUNTROWS(shipments)

Delayed Shipments = CALCULATE([Total Shipments], shipments[Logistics_Delay] = 1)

Delay Rate = DIVIDE([Delayed Shipments], [Total Shipments])

Avg Waiting Time = AVERAGE(shipments[Waiting_Time])

Avg Asset Utilization = DIVIDE(AVERAGE(shipments[Asset_Utilization]), 100)
```

Format `Delay Rate` and `Avg Asset Utilization` as percentages.

## SQL equivalents (reference only, not used in the dashboard)
Written for SQLite, with the CSV loaded into a table called `shipments`.

```sql
-- KPI cards
SELECT COUNT(*) AS total_shipments,
       SUM(Logistics_Delay) AS delayed_shipments,
       ROUND(100.0 * AVG(Logistics_Delay), 2) AS delay_rate_pct,
       ROUND(AVG(Waiting_Time), 2) AS avg_waiting_time,
       ROUND(AVG(Asset_Utilization), 2) AS avg_utilization_pct
FROM shipments;

-- Delay rate by month
SELECT strftime('%Y-%m', Timestamp) AS month,
       ROUND(100.0 * AVG(Logistics_Delay), 2) AS delay_rate_pct
FROM shipments GROUP BY month ORDER BY month;

-- Shipments by status
SELECT Shipment_Status, COUNT(*) AS total_shipments
FROM shipments GROUP BY Shipment_Status;

-- Delayed shipments by reason
SELECT Logistics_Delay_Reason, COUNT(*) AS delayed_shipments
FROM shipments WHERE Logistics_Delay = 1
GROUP BY Logistics_Delay_Reason ORDER BY delayed_shipments DESC;

-- Delay rate by traffic status
SELECT Traffic_Status,
       ROUND(100.0 * AVG(Logistics_Delay), 2) AS delay_rate_pct
FROM shipments GROUP BY Traffic_Status ORDER BY delay_rate_pct DESC;

-- Truck performance
SELECT Asset_ID,
       COUNT(*) AS total_shipments,
       ROUND(100.0 * AVG(Logistics_Delay), 2) AS delay_rate_pct,
       ROUND(AVG(Waiting_Time), 2) AS avg_waiting_time
FROM shipments GROUP BY Asset_ID ORDER BY delay_rate_pct DESC;
```
