# 🚚 Delhivery Transit Delay Analysis

End-to-end analysis of **14,817 trips and 26,368 legs** using Power Query, DAX and Power BI.
Independent portfolio project on a public Kaggle dataset.

> Not connected to Delhivery and not approved by them. The red, black and grey colours are inspired by Delhivery's look, and the name and logo are shown only for context.

![Executive Overview](01-executive-overview.png)

## 🎯 Business questions
1. How much extra time do actual trips and hub scan windows take compared with the OSRM estimate?
2. Which transport mode, FTL or Carting, has bigger delays and distance differences?
3. Which are the top 5 origin and destination hubs by total delay?
4. Which hub to hub lanes are the slowest compared with OSRM?
5. How do cutoff checkpoints and dispatch timing (day and hour) affect delay?

OSRM is a routing tool that gives an estimated driving time and distance between two places. I use it as the benchmark.

## 🗂️ Data
Delhivery trip dataset from Kaggle: 24 columns and about 145,000 rows, one row for each checkpoint. Covers Sep 12 to Oct 3, 2018. A leg is one hub to hub part of a trip.

## 📊 KPIs
Total trips · Average delay vs OSRM · Legs within 2x OSRM · Scan window overrun · Delay ratio · Total delay by hub

## 🔍 Key findings
- ⏱️ An average leg takes **200.7 minutes**. OSRM estimates 91.1 minutes. That is **109.6 minutes extra (2.2 times)**.
- 🛑 The hub scan window averages **298.3 minutes**, which is 207.2 minutes more than OSRM (3.3 times). It is almost 100 minutes longer than the transit time itself, so a lot of time goes at the hubs.
- 🚛 FTL loses more minutes per leg (**+157.5 vs +55.9**), but Carting is worse compared with its own estimate (**2.63 times vs 2.11 times** OSRM).
- 🏭 **Gurgaon_Bilaspur_HB** has the most delay as both a destination (272,710 minutes) and an origin (424,479 minutes).
- 🛣️ All five slowest lanes start or end at Gurgaon. The slowest is Gurgaon_Bilaspur_HB to Bangalore_Nelmngla_H at **+1,353.5 minutes per leg** (66 trips).
- ⚠️ Jaynagar_Wardno6_D to Muzaffrpur_Bbganj_I runs at **8.88 times** its OSRM estimate (21 trips), the worst lane against its own estimate.
- 📅 The day of the week makes almost no difference (2.17 to 2.22 times OSRM).
- 🕐 Average delay goes from 70 minutes at midnight to 198 minutes at 1 pm, but the ratio to OSRM stays between 1.97 and 2.51 times. This mostly shows which routes leave at which hour.
- 🔒 Legs with no cutoff checkpoints run at 4.88 times OSRM against 2.13 times with them, but they are only 1,681 of 26,368 legs (about 6%), so I would check this before acting on it.
- ✅ About **50.7%** of legs finish within twice their OSRM time.

## 🛠️ Recommendations
Goal: bring the typical leg closer to the OSRM estimate by cutting time spent at hubs.
1. Review operations at Gurgaon_Bilaspur_HB first. It is the biggest source of delay as both an origin and a destination.
2. Look at waiting and handling time at hubs. The scan window overrun (207 minutes) is almost double the transit delay (110 minutes).
3. Check the Jaynagar to Muzaffarpur lane, which runs at 8.9 times OSRM.
4. Set delay targets against a realistic benchmark (a typical leg is about 2.2 times OSRM) and not OSRM itself.
5. Do not spend time on weekday. It is flat.

## 📄 Dashboard pages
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

## 🧹 How I prepared the data
- In the raw data, `actual_time`, `osrm_time` and the distances keep adding up along a leg. So for each leg I take the **maximum** value. This turns about 145,000 rows into 26,368 legs.
- In Power Query I renamed columns, filled missing hub names with `Unknown_hub`, and grouped rows by trip, origin hub and destination hub.
- I added the leg start time (for dispatch day and hour) and the number of cutoff checkpoints on each leg.
- Model: one main table (`delhivery_data`) and a `Dim_hub` table linked on the origin hub.

## 🧠 Choices I made
- Hubs are ranked by **total delay**, not average. Averages put hubs with only one or two trips at the top.
- "On time" means within twice the OSRM time. OSRM does not include stops, so it is not a real target. Only 1.8% of legs finish within 1 times OSRM. The 2 times limit is my own choice.
- Distance is shown as actual divided by OSRM distance (80.3%). It is lower than OSRM on every leg, so it does not show extra driving.
- Lanes need at least 20 trips to be ranked.
- Trips and legs are different. Trip counts are distinct trips. Averages and ratios are per leg.

## ⚠️ Limits
- Only three weeks of data, so the findings show patterns, not proof of cause.
- OSRM is a benchmark, not a promise made to customers.
- The hour chart on the Executive Overview shows hours 0 to 22. Hour 23 is there if you scroll the chart (its average delay is 93 minutes).
- The chart subtitles are written for the full data. They do not change with the slicers.

## 📁 Files
- [Delhivery_Power_Bi.pbix](https://github.com/Mohan-DataAnalyst/delhivery-transit-analytics-powerbi/raw/main/Delhivery_Power_Bi.pbix): the dashboard. Click to download, then open it with Power BI Desktop.
- [DAX_measures.md](DAX_measures.md): all the measures and calculated columns, with a short note on each.
- [01-executive-overview.png](01-executive-overview.png): screenshot of the Executive Overview.

To refresh the data, open Transform data, pick the `delhivery_data` query, and point the Source step to your copy of the CSV.

## 🧰 Tools
Power Query · DAX · Power BI

## 👤 My contribution
Individual project. I cleaned the data in Power Query, wrote the DAX measures, designed the dashboard and wrote the findings and recommendations.

## 🔗 Author
Mohan. LinkedIn: https://www.linkedin.com/in/endala-mohan-3b8515270
