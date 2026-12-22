# DAX measures and calculated columns

The main table is `delhivery_data`. It has one row for each trip, origin hub and destination hub (one leg). The `Dim_hub` table holds the hub name and state.

## Measures

| Measure | DAX | What it does |
|---|---|---|
| total trips | `DISTINCTCOUNT(delhivery_data[Trip_ID])` | Counts distinct trips. |
| avg transit delay | `AVERAGE(delhivery_data[Actual_Transit_Mins]) - AVERAGE(delhivery_data[Map_Est_Transit_Mins])` | Average extra minutes a leg takes compared with the OSRM estimate. |
| Total delay min | `SUM(delhivery_data[Actual_Transit_Mins]) - SUM(delhivery_data[Map_Est_Transit_Mins])` | Total delay in minutes. Used to rank hubs. |
| avg actual min | `AVERAGE(delhivery_data[Actual_Transit_Mins])` | Average real time per leg. |
| avg OSRM min | `AVERAGE(delhivery_data[Map_Est_Transit_Mins])` | Average OSRM estimate per leg. |
| avg scan window min | `AVERAGE(delhivery_data[Total_Scan_Window_Mins])` | Average time between the first and last scan at the hub. |
| avg scan overrun | `[avg scan window min] - [avg OSRM min]` | Scan window minutes above the OSRM estimate. |
| Delay ratio | `DIVIDE(SUM(delhivery_data[Actual_Transit_Mins]), SUM(delhivery_data[Map_Est_Transit_Mins]))` | Real time divided by OSRM time. Useful for comparing short and long routes fairly. |
| Distance ratio | `DIVIDE(SUM(delhivery_data[Actual_Distance_Km]), SUM(delhivery_data[Map_Est_Distance_Km]))` | Real distance divided by OSRM distance. It is below 100% on every leg, so it does not show extra driving. |
| Eligible delay (min 20 trips) | `IF([total trips] >= 20, [avg transit delay])` | Gives a value only for lanes with at least 20 trips, so the Top N filter ranks only lanes with enough trips. |
| Legs within 2X OSRM % | `DIVIDE(COUNTROWS(FILTER(delhivery_data, delhivery_data[Actual_Transit_Mins] <= 2 * delhivery_data[Map_Est_Transit_Mins])), COUNTROWS(delhivery_data))` | Share of legs that finish within twice the OSRM time. |
| Hour bar colour | `VAR MaxDelay = MAXX(ALLSELECTED(delhivery_data[Dispatch hour]), [avg transit delay])` `RETURN IF([avg transit delay] = MaxDelay, "#E31E24", "#1C1E21")` | Colours the hour with the highest delay red on the hour chart. It changes when the slicers change. |

## Calculated columns

| Column | DAX | What it does |
|---|---|---|
| checkpoint_bucket | `SWITCH(TRUE(), [Checkpoint_Count] <= 3, "1-3 scans", [Checkpoint_Count] <= 6, "4-6 scans", [Checkpoint_Count] <= 10, "7-10 scans", "11+ scans")` | Puts legs into groups by number of scans. |
| checkpoint_sort | `SWITCH(TRUE(), [Checkpoint_Count] <= 3, 1, [Checkpoint_Count] <= 6, 2, [Checkpoint_Count] <= 10, 3, 4)` | Sets the order of the scan groups. |
| trip date | `DATEVALUE(delhivery_data[Trip_Created_At])` | The date used on the trend chart. |
| Dispatch hour | `HOUR(delhivery_data[Leg_Start_At])` | The hour a leg started (0 to 23). |
| Dispatch day | `FORMAT(delhivery_data[Leg_Start_At], "ddd")` | The weekday name. |
| Dispatch day no | `WEEKDAY(delhivery_data[Leg_Start_At], 2)` | Monday is 1. Used to sort the weekday names. |
| Cutoff status | `IF(delhivery_data[Cutoff_Checkpoints] = 0, "No cutoff checkpoints", "Has cutoff checkpoints")` | Marks whether a leg had any cutoff checkpoint. |
| lane | `delhivery_data[Origin_Hub_Name] & " - " & delhivery_data[Dest_Hub_Name]` | One field for each origin and destination pair, so Top N can rank lanes. |
| Origin_State (Dim_hub) | Takes the text inside the brackets of `Hub_Name`. Gives "unknown" if there are no brackets. | The state of the hub. Used by the Origin state slicer. |

## Power Query: grouping step

The raw file has one row for each checkpoint. `actual_time`, `osrm_time` and the distances keep adding up along a leg, so each leg takes the maximum value.

```
#"Grouped Rows" = Table.Group(#"Replaced Value1", {"Trip_ID", "Origin_Hub_ID", "Dest_Hub_ID"}, {
    {"Checkpoint_Count", each Table.RowCount(_), Int64.Type},
    {"Actual_Transit_Mins", each List.Max([Actual_Transit_Mins]), type nullable number},
    {"Map_Est_Transit_Mins", each List.Max([Map_Est_Transit_Mins]), type nullable number},
    {"Total_Scan_Window_Mins", each List.Max([Total_Scan_Window_Mins]), type nullable number},
    {"Actual_Distance_Km", each List.Max([Actual_Distance_Km]), type nullable number},
    {"Map_Est_Distance_Km", each List.Max([Map_Est_Distance_Km]), type nullable number},
    {"Vehicle_Type", each List.Min([Vehicle_Type]), type nullable text},
    {"Origin_Hub_Name", each List.Min([Origin_Hub_Name]), type nullable text},
    {"Dest_Hub_Name", each List.Min([Dest_Hub_Name]), type nullable text},
    {"Trip_Created_At", each List.Min([Trip_Created_At]), type nullable datetime},
    {"Leg_Start_At", each List.Min([Leg_Start_At]), type nullable datetime},
    {"Cutoff_Checkpoints", each List.Count(List.Select([Has_Cutoff], each _ = true)), Int64.Type}
})
```
