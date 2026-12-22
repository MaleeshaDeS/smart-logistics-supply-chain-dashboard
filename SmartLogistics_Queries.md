# Smart Logistics Dashboard: Queries

This project uses no SQL. The data comes from Power Query (M), and all calculations are DAX measures on the `Logistics` table.

## 1. DAX measures

Every measure is on the `Logistics` table. To recreate one, go to **Modeling → New measure** and paste it in.

### KPIs

```dax
Total Shipments = COUNTROWS('Logistics')
```
Format: `#,0`

```dax
Delayed Shipments = CALCULATE(COUNTROWS('Logistics'), 'Logistics'[Logistics_Delay] = 1)
```
Format: `#,0`

```dax
On-Time Shipments = CALCULATE(COUNTROWS('Logistics'), 'Logistics'[Logistics_Delay] = 0)
```
Format: `#,0`

```dax
Delay Rate % = DIVIDE([Delayed Shipments], [Total Shipments])
```
Format: `0.0%`

```dax
Avg Waiting Time (min) = AVERAGE('Logistics'[Waiting_Time])
```
Format: `0.0`

```dax
Avg Asset Utilization % = DIVIDE(AVERAGE('Logistics'[Asset_Utilization]), 100)
```
Format: `0.0%`

```dax
Total Transaction Amount = SUM('Logistics'[User_Transaction_Amount])
```
Format: `\$#,0`

```dax
Avg Transaction Amount = AVERAGE('Logistics'[User_Transaction_Amount])
```
Format: `\$#,0.00`

```dax
Avg Inventory Level = AVERAGE('Logistics'[Inventory_Level])
```
Format: `#,0`

```dax
Total Demand Forecast = SUM('Logistics'[Demand_Forecast])
```
Format: `#,0`

### Environment

```dax
Avg Temperature (C) = AVERAGE('Logistics'[Temperature])
```
Format: `0.0`

```dax
Avg Humidity % = DIVIDE(AVERAGE('Logistics'[Humidity]), 100)
```
Format: `0.0%`

## 2. Column settings

| Column | Type | Sorted by | Hidden |
|---|---|---|---|
| Timestamp | dateTime |  |  |
| Asset_ID | string | Asset Number |  |
| Latitude | double |  |  |
| Longitude | double |  |  |
| Inventory_Level | int64 |  |  |
| Shipment_Status | string |  |  |
| Temperature | double |  |  |
| Humidity | double |  |  |
| Traffic_Status | string |  |  |
| Waiting_Time | int64 |  |  |
| User_Transaction_Amount | int64 |  |  |
| User_Purchase_Frequency | int64 |  |  |
| Logistics_Delay_Reason | string |  |  |
| Asset_Utilization | double |  |  |
| Demand_Forecast | int64 |  |  |
| Logistics_Delay | int64 |  |  |
| Date | dateTime |  |  |
| Month | string | Month Sort |  |
| Month Sort | int64 |  | Yes |
| Hour | int64 |  |  |
| Delay Status | string |  |  |
| Asset Number | int64 |  | Yes |

## 3. Power Query (M): the `Logistics` query

The live query keeps the CSV inside the file as compressed text, which is left out below.

```powerquery-m
let
    // Data is embedded (deflate + base64) so the file works on any machine
    Raw = Text.Combine({
        "<about 47,000 characters of compressed CSV data, left out here>"
    }),
    Bin = Binary.Decompress(Binary.FromText(Raw, BinaryEncoding.Base64), Compression.Deflate),
    Source = Csv.Document(Bin, [Delimiter=",", Columns=16, Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    Typed = Table.TransformColumnTypes(Promoted, {{"Timestamp", type datetime}, {"Asset_ID", type text}, {"Latitude", type number}, {"Longitude", type number}, {"Inventory_Level", Int64.Type}, {"Shipment_Status", type text}, {"Temperature", type number}, {"Humidity", type number}, {"Traffic_Status", type text}, {"Waiting_Time", Int64.Type}, {"User_Transaction_Amount", Int64.Type}, {"User_Purchase_Frequency", Int64.Type}, {"Logistics_Delay_Reason", type text}, {"Asset_Utilization", type number}, {"Demand_Forecast", Int64.Type}, {"Logistics_Delay", Int64.Type}}, "en-US"),
    AddDate = Table.AddColumn(Typed, "Date", each DateTime.Date([Timestamp]), type date),
    AddMonth = Table.AddColumn(AddDate, "Month", each Date.ToText([Date], "MMM yyyy", "en-US"), type text),
    AddMonthSort = Table.AddColumn(AddMonth, "Month Sort", each Date.Year([Date]) * 100 + Date.Month([Date]), Int64.Type),
    AddHour = Table.AddColumn(AddMonthSort, "Hour", each Time.Hour(DateTime.Time([Timestamp])), Int64.Type),
    AddDelayStatus = Table.AddColumn(AddHour, "Delay Status", each if [Logistics_Delay] = 1 then "Delayed" else "On Time", type text),
    AddAssetNo = Table.AddColumn(AddDelayStatus, "Asset Number", each Number.From(Text.AfterDelimiter([Asset_ID], "_")), Int64.Type)
in
    AddAssetNo
```

### Same query reading the CSV from disk

If you'd rather point at the file, open **Transform data → Advanced Editor** and replace the steps before `Typed` with these (change the path if needed):

```powerquery-m
let
    Source = Csv.Document(File.Contents("C:\Users\VDESIMA\Downloads\smart_logistics_dataset.csv"), [Delimiter=",", Columns=16, Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    Typed = Table.TransformColumnTypes(Promoted, {{"Timestamp", type datetime}, {"Asset_ID", type text}, {"Latitude", type number}, {"Longitude", type number}, {"Inventory_Level", Int64.Type}, {"Shipment_Status", type text}, {"Temperature", type number}, {"Humidity", type number}, {"Traffic_Status", type text}, {"Waiting_Time", Int64.Type}, {"User_Transaction_Amount", Int64.Type}, {"User_Purchase_Frequency", Int64.Type}, {"Logistics_Delay_Reason", type text}, {"Asset_Utilization", type number}, {"Demand_Forecast", Int64.Type}, {"Logistics_Delay", Int64.Type}}, "en-US"),
    AddDate = Table.AddColumn(Typed, "Date", each DateTime.Date([Timestamp]), type date),
    AddMonth = Table.AddColumn(AddDate, "Month", each Date.ToText([Date], "MMM yyyy", "en-US"), type text),
    AddMonthSort = Table.AddColumn(AddMonth, "Month Sort", each Date.Year([Date]) * 100 + Date.Month([Date]), Int64.Type),
    AddHour = Table.AddColumn(AddMonthSort, "Hour", each Time.Hour(DateTime.Time([Timestamp])), Int64.Type),
    AddDelayStatus = Table.AddColumn(AddHour, "Delay Status", each if [Logistics_Delay] = 1 then "Delayed" else "On Time", type text),
    AddAssetNo = Table.AddColumn(AddDelayStatus, "Asset Number", each Number.From(Text.AfterDelimiter([Asset_ID], "_")), Int64.Type)
in
    AddAssetNo
```
