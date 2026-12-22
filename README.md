# Delhivery Transit Delay Analysis (Power BI)

I built this dashboard to find out how much longer real trips take than the estimated time, and where the delays come from. It uses the Delhivery trip dataset from Kaggle.

This is my own portfolio project. It is not connected to Delhivery and they have not approved it. The red, black and grey colours are inspired by Delhivery's look, and the name and logo are shown only for context.

![Executive Overview](01-executive-overview.png)

## Business questions

1. How much extra time do actual trips and hub scan windows take compared with the OSRM estimate?
2. Which transport mode, FTL or Carting, has bigger delays and distance differences?
3. Which are the top 5 origin and destination hubs by total delay?
4. Which hub to hub routes (lanes) are the slowest compared with OSRM?
5. How do cutoff checkpoints and dispatch timing (day and hour) affect delay?

OSRM is a routing tool that gives an estimated driving time and distance between two places. I use it as the benchmark.

## Key findings

The data covers Sep 12 to Oct 3, 2018. It has 14,817 trips and 26,368 legs. A leg is one hub to hub part of a trip.

**1. Extra time compared with OSRM**
- An average leg takes 200.7 minutes. OSRM estimates 91.1 minutes. That is 109.6 minutes extra, or 2.2 times the estimate.
- The scan window (time between the first and last scan at a hub) averages 298.3 minutes. That is 207.2 minutes more than OSRM, or 3.3 times.
- The scan window is almost 100 minutes longer than the transit time itself, so a lot of time is spent at the hubs.

**2. FTL vs Carting**
- FTL loses more minutes per leg: 157.5 against 55.9 for Carting.
- Carting is worse compared with its own estimate: 2.63 times OSRM against 2.11 times for FTL.
- The scan window is 2.9 times OSRM for FTL and 5.2 times for Carting.
- Actual distance is below the OSRM distance for both (81% for FTL, 76% for Carting), so neither is driving extra distance.

**3. Top 5 hubs by total delay (minutes)**

| Destination hub | Delay | Origin hub | Delay |
|---|---|---|---|
| Gurgaon_Bilaspur_HB | 272,710 | Gurgaon_Bilaspur_HB | 424,479 |
| Bangalore_Nelmngla_H | 194,835 | Bhiwandi_Mankoli_HB | 183,411 |
| Kolkata_Dankuni_HB | 138,091 | Bangalore_Nelmngla_H | 157,859 |
| Bhiwandi_Mankoli_HB | 126,297 | Pune_Tathawde_H | 74,681 |
| Hyderabad_Shamshbd_H | 100,453 | Kolkata_Dankuni_HB | 70,263 |

Gurgaon_Bilaspur_HB is first as both an origin and a destination.

**4. Slowest lanes (at least 20 trips)**

| Lane | Extra minutes per leg | Trips |
|---|---|---|
| Gurgaon_Bilaspur_HB to Bangalore_Nelmngla_H | 1,353.5 | 66 |
| Bangalore_Nelmngla_H to Gurgaon_Bilaspur_HB | 1,268.6 | 44 |
| Gurgaon_Bilaspur_HB to Kolkata_Dankuni_HB | 1,159.1 | 48 |
| Gurgaon_Bilaspur_HB to Hyderabad_Shamshbd_H | 1,139.6 | 29 |
| Bhiwandi_Mankoli_HB to Gurgaon_Bilaspur_HB | 988.9 | 26 |

All five lanes start or end at Gurgaon. The lane Jaynagar_Wardno6_D to Muzaffrpur_Bbganj_I stands out in another way. It runs at 8.88 times its OSRM estimate (21 trips).

**5. Cutoff and dispatch timing**
- Legs with no cutoff checkpoints run at 4.88 times OSRM. Legs with cutoff checkpoints run at 2.13 times. Only 1,681 legs have no cutoff checkpoints, so I would check this more before acting on it.
- The day of the week makes almost no difference (2.17 to 2.22 times OSRM).
- Average delay changes by dispatch hour, from 70 minutes at midnight to 198 minutes at 1 pm. The ratio to OSRM stays between 1.97 and 2.51 times, so this mostly shows which routes leave at which hour.

About 50.7% of legs finish within twice their OSRM time.

## Dashboard pages

| Page | What it shows |
|---|---|
| Executive Overview | 4 key numbers and one chart for each business question. Slicers for vehicle type and origin state. The red bar on the hour chart marks the worst hour and changes with the slicers. |
| Time vs OSRM | OSRM, actual and scan window time by vehicle type |
| Delay vs Distance by Vehicle | FTL and Carting compared on delay and distance |
| Top 5 Hubs | Top 5 origin and destination hubs by total delay |
| Slowest Lanes | Top 10 lanes by average delay (at least 20 trips) |
| Cutoff & Dispatch Timing | Cutoff status, dispatch day and dispatch hour |
| Volume vs On-Time Trend | Daily trips and share of legs within twice the OSRM time |
| Scan Count vs Delay | Delay by number of scans on a leg |

## Data and preparation

- Source: the Delhivery trip dataset on Kaggle. It has 24 columns and about 145,000 rows, one row for each checkpoint. The CSV file is not in this repo.
- Power Query: I renamed columns, filled missing hub names with `Unknown_hub`, and grouped rows by trip, origin hub and destination hub.
- In the raw data, `actual_time`, `osrm_time` and the distances keep adding up along a leg. So for each leg I take the maximum value. This gives 26,368 legs.
- I also added the leg start time (for dispatch day and hour) and the number of cutoff checkpoints on each leg.
- Model: one main table (`delhivery_data`) and a `Dim_hub` table linked on the origin hub.

## Choices I made

- Hubs are ranked by total delay, not average delay. Averages put hubs with only one or two trips at the top.
- "On time" here means within twice the OSRM time. OSRM does not include stops, so it is not a real target. Only 1.8% of legs finish within 1 times OSRM. The 2 times limit is my own choice.
- Distance is shown as actual distance divided by OSRM distance (80.3%). Actual distance is lower than OSRM on every leg, so it does not show extra driving.
- Lanes need at least 20 trips to be ranked. This keeps one-off lanes out.
- Trips and legs are different. Trip counts are distinct trips. Averages and ratios are per leg.

## Limits

- The data covers only three weeks, so the findings show patterns, not proof of cause.
- OSRM is a benchmark, not a promise made to customers.
- "Has cutoff" means at least one checkpoint on the leg was flagged as a cutoff.
- The hour chart on the Executive Overview shows hours 0 to 22. Hour 23 is there if you scroll the chart (its average delay is 93 minutes).
- The chart subtitles are written for the full data. They do not change with the slicers.

## What I would suggest

1. Look at Gurgaon_Bilaspur_HB first. It has the most delay as both an origin and a destination.
2. Look at waiting and handling time at hubs. The scan window overrun (207 minutes) is almost double the transit delay (110 minutes).
3. Check the Jaynagar to Muzaffarpur lane, which runs at 8.9 times OSRM.
4. Set delay targets against a realistic benchmark (a typical leg is about 2.2 times OSRM) and not OSRM itself.
5. Weekday does not matter much. Legs without cutoff checkpoints run slower, but they are only about 6% of legs, so check why before acting.

## Files

- `Delhivery_Power_Bi.pbix`: the dashboard. Open it with Power BI Desktop.
- `DAX_measures.md`: all the measures and calculated columns, with a short note on each.
- `01-executive-overview.png`: screenshot of the Executive Overview.

To refresh the data, open Transform data, pick the `delhivery_data` query, and point the Source step to your copy of the CSV.

## Tools

Power BI Desktop, Power Query and DAX.

## Author

Mohan. LinkedIn: https://www.linkedin.com/in/endala-mohan-3b8515270
