# Delhivery: Where do trips take longer than estimated?
A typical leg takes about **2x the estimated time**, with little variation across distance groups. Excess hours are widely spread. The top five corridors contribute **9.3% of the total**.

## Business Problem
Delhivery legs typically take about twice as long as the OSRM estimate. Gaps like this can make delivery planning harder. An operations team cannot investigate every route at once, so it needs to know where to start.

**Business question:** If the team could prioritise only five routes for investigation, which ones should it choose?

I compared the actual travel time with the estimated time from OSRM (a map routing tool).

## Dashboard Walkthrough

### Page 1: Overview
![Overview page](output/images/01_overview.png)

- **KPI cards:** trips, legs, median time ratio, total excess hours, top 5 routes' share and 90th percentile ratio.
- **Top 5 routes (bar chart):** routes with the most excess hours.
- **Route type (column chart):** median time ratio for Carting and FTL.
- **Route type (donut chart):** each type's share of excess hours.
- **Originating states (bar chart):** top 5 states by excess hours.
- **Slicers:** filter by route type and originating state. The top 5 routes chart does not change with them.

### Page 2: Influence of Distance
![Distance page](output/images/02_influence_of_distance.png)

- **Distance vs ratio:** shows whether longer legs run further over the estimate.
- **FTL vs Carting:** compares both types within the same distance bands.
- **Excess hours by distance:** shows which distance bands add up to the most lost time.
- **Top 5 routes table:** distance, trips and median time ratio for each route.
- **Key takeaways:** the main conclusions in plain words.

## Data
- Source: [Delhivery dataset on Kaggle](https://www.kaggle.com/datasets/santanukundu/delhivery-dataset)
- Period: 12 Sep to 3 Oct 2018
- Each row represents a journey segment. Multiple segments make up a leg, and multiple legs make up a trip.

## Key Terms & Metrics
| Word | Meaning |
|---|---|
| Trip | One full journey |
| Leg | One stop-to-stop part of a trip |
| Route/Corridor | The same start and end centre, across all trips |
| Excess time | MAX(Actual time - OSRM time, 0) calculated per leg and converted from minutes to hours |
| Ratio | Actual time divided by estimated time |
| OSRM | Open Source Routing Machine, used here to provide routing-based estimates |
| Median time ratio | Median of individual leg-level time ratios |
| Distance bands | Groups based on OSRM estimated distance |

## Tools
- **Excel Power Query:** cleaning and building the leg and corridor tables
- **Excel:** for validation (PivotTable, route checker (INDEX + MATCH), and a SUMIFS cross-check)
- **Power BI:** for visualisation (two-page dashboard)

## Data quality
| Check | Result | What I did |
|---|---|---|
| Raw rows | 144,867 | |
| Duplicate rows | 0 | Nothing removed |
| Missing values in required columns | Nothing to fix | Kept as it is. |
| Negative segment actual time | 21 rows | Kept. Reason below. |
| Zero segment actual time | 1,952 rows | Kept. Same reason. |
| Zero segment estimated time | 2,347 rows | Kept. Same reason. |
| Spaces and hidden characters in centre names | Checked | Applied Trim and Clean |
| State could not be read from the name | | Marked as Unknown |
| Final table | 26,368 legs from 14,817 trips | |

The unusual values occur in the segment-level columns. Since my analysis uses the running-total actual and OSRM time columns rather than summing individual segment times, I kept these rows.

## Method
1. `actual_time` and `osrm_time` are running totals that restart at every leg. I took the **maximum** value per leg. Adding all rows would count the same minutes many times.
2. Excess time and ratio were calculated for each leg.
3. Routes were ranked by **total excess hours**, keeping only routes with at least 5 trips.
4. I compared median ratios across four distance groups. Distance is the OSRM estimated distance.

## What I found
- A typical leg takes **2.00 times** the estimated time. The 90th percentile of the leg-level time ratio is **3.76**, meaning 90% of legs have a ratio at or below 3.76.
- Total excess time is **48,259 hours**.

**Top 5 routes (9.3% of all excess hours)**

| Route | Trips | Excess hours | Distance (km) | Median ratio |
|---|---|---|---|---|
| Gurgaon to Bangalore | 66 | 1,489 | 2,065 | 1.85 |
| Bangalore to Gurgaon | 44 | 930 | 2,089 | 1.82 |
| Gurgaon to Kolkata | 48 | 927 | 1,428 | 2.03 |
| Guwahati to Delhi | 17 | 580 | 1,808 | 2.53 |
| Gurgaon to Hyderabad | 29 | 551 | 1,563 | 1.91 |

- Trips represents the distinct count of trip UUIDs associated with each route. A trip may contribute to multiple routes.
- **FTL** contributes 75.9% of total excess hours, while **Carting** has a higher median time ratio (2.15 vs 1.93).
- Carting has a higher median ratio than FTL even at similar distances (up to 100 km and 101-500 km). No Carting observations exist over 500 km, so longer-distance comparisons were not possible.
- The top starting states by excess hours are Haryana (8,216), Maharashtra (7,491) and Karnataka (4,968).
- Distance makes little difference to the ratio: it stays between 1.94 and 2.00.
- Legs over 1000 km are only 2% of legs but 23% of excess hours.

## Business Implications
- The routes that lose the most hours are not always the slowest ones. 
- Gurgaon to Bangalore contributes substantial excess hours because it combines a long travel distance with a relatively high number of trips. 
- Guwahati to Delhi (2.53) is slow even when compared with other long legs (1.94).

## Recommendations
1. **Investigate Guwahati to Delhi first.** Its ratio (2.53) is 30% above the over 1000 km legs' median (1.94). It has only 17 trips, so check with more data.
2. **Review Gurgaon and Bangalore routes to save hours.** A small improvement on a busy, long route can add up.
3. **Collect stop, traffic and breakdown data** to find out why trips take longer.

## Limitations
- About three weeks of data from 2018, from one company.
- OSRM is an estimate, not a promised delivery time.
- The data does not show why a trip took longer.
- On some legs, the running total of estimated time does not match the sum of the segment estimates. I used the running total.
- I did not set a "delayed" cut-off, and I studied starting states only, not destination states.

Project by: Shweta Tomar
