# Delhivery Project notes

## Decisions
| Decision | Why |
|---|---|
| Maximum per leg for time columns | They are running totals that restart at each leg |
| Total excess hours for ranking | Shows where the most time is lost |
| Median ratio | One very bad trip affects it less than an average |
| At least 5 trips per route | A route with very few trips may be bad luck |
| Keep negative and zero segment values | Main numbers do not come from these columns |
| No "delayed" cut-off | Any cut-off would be my own choice; median and 90th percentile are reported |
| Top 5 routes chart does not react to slicers | It comes from a separate route table |

## Mistakes and fixes
- Distance groups appeared in the wrong order in the charts. I added numbers to their names and sorted them.

## Things I noticed
- No Carting legs are longer than 500 km.
- For some legs, the segment sum and the running total differ, mainly for estimated time.

## Questions to practise
- Why maximum and not sum?
- Why total hours and not ratio?
- Why median and not average?
- Why did you keep negative values?
- What would you do next with more data?