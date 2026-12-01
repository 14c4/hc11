# Long Island City, Queens

Fahim Rashid, CSci 127 Honors, Fall 2026

[Back to our team's Queens page](../queens-borough/)

## Census Tracts

These are the 2010 Census tracts I used for Long Island City (the Opportunity Atlas uses 2010 tracts):

| Area | Tracts |
|---|---|
| Hunters Point / Court Square | 1, 7, 19 |
| Queensbridge Houses | 25 |
| Ravenswood / northern LIC | 31, 33, 39, 43, 45, 47, 85 |
| Dutch Kills | 51, 53, 55, 57 |
| Sunnyside Yard | 171 |

In the dataset these are stored as 100, 700, 1900, 2500, 3100, 3300, 3900, 4300, 4500, 4700, 8500, 5100, 5300, 5500, 5700 and 17100.

## Spotlight Map (HC 5)

![Spotlight map of Long Island City](spotlight.png)

## Neighborhood Profile (HC 2)

Long Island City is in western Queens along the East River, across from Manhattan. It used to be mostly industrial, with sugar refineries, steel mills and rail yards around Hunters Point. After a rezoning in the 2000s a lot of residential towers went up, especially around Court Square, Queens Plaza and Hunters Point. Today it has waterfront parks, high-rise apartments, an arts scene and a growing tech community. It is served by the 7, E, M and G trains and the NYC Ferry.

| Statistic (QN0201) | Value |
|---|---|
| Population | 68,973 |
| Population growth, 2010 to 2020 | 197.9% |
| Median age | 32.6 years |
| Median household income (ZIP 11101) | about $117K to $133K (citywide median about $76K) |
| ZIP codes | 11101, 11102, 11103, 11104, 11105, 11106, 11109 |

| Race / ethnicity | Share |
|---|---|
| Hispanic or Latino (any race) | 40.5% |
| African American | 25.9% |
| Asian | 15.5% |
| White | 14.7% |
| Two or more races | 1.9% |
| Native American | 0.3% |

## Key Concepts (HC 3)

Intergenerational economic mobility means how a child's income as an adult compares to their parents' income. The Opportunity Atlas measures this using tax and census records for about 20.5 million kids born around 1978 to 1983, and it groups them by the Census tract they grew up in, not where they live now. A Census tract is a small area of about 1,500 to 8,000 people, so it is close to the size of a neighborhood. The main number we used is `kfr_pooled_pooled_p25`, which is the average adult income rank (measured around 2014-2015) for kids whose parents were at the 25th percentile of income. Our research found that tracts right next to each other can have very different outcomes. The data has limits though. It only covers kids born from 1978 to 1983, so it may not match how neighborhoods are today, and tracts with few kids can be thrown off by outliers.

## Borough Research (HC 4)

Queens has big differences in outcomes from one neighborhood to the next. Areas like Forest Hills, Whitestone and Fresh Meadows were built from the start for wealthier or middle-class families, while places like Jamaica and Elmhurst dealt with zoning rules that limited new housing and businesses. After the Immigration and Nationality Act of 1965, immigrants in places like Jackson Heights and Flushing started small businesses and hired each other, which created opportunity. School zoning lines also split the borough, so well-supported areas stayed supported and struggling areas got left behind. Recent policies try to address this, like the 2025 Jamaica rezoning plan, the OneLIC plan (about 4,350 permanently affordable homes plus investment in schools and the Queensbridge Houses), and free 2-K child care starting in South Queens. Compared to the other boroughs, Queens is 3rd in median household income ($85,273) and has the second lowest poverty rate (12.2%).

## Key Statistics (HC 7)

The outcome below is `kfr_pooled_pooled_p25`. 15 of my 16 tracts have a value (Sunnyside Yard only has 8 residents, so it has no estimate).

| Measure | LIC | Queens |
|---|---|---|
| Mean | 0.439 | 0.487 |
| Weighted mean (by number of kids) | 0.421 | 0.469 |
| Median | 0.419 | 0.493 |
| Standard deviation | 0.070 | 0.076 |
| Lowest tract | 0.337 | 0.303 |
| Highest tract | 0.569 | 0.691 |

- Only 4 of LIC's 15 tracts (27%) are above the Queens median.
- The highest tract is 3100 (0.569) and the lowest is 2500, Queensbridge (0.337). That is a 23 point spread inside one neighborhood.
- Queensbridge has about 2,200 kids in the data (28% of all LIC kids), so it pulls the LIC average down a lot. The rest of LIC (0.454) is only about 1.5 points below Queens.
- Every group I checked does worse in LIC than in Queens overall: female 0.446 vs 0.494, male 0.402 vs 0.446, Hispanic 0.434 vs 0.463, white 0.541 vs 0.569, Black 0.340 vs 0.386 (the Black estimate only comes from 3 LIC tracts).

![LIC tracts compared to the Queens mean](lic_bar_chart.png)

![Map of LIC tracts with their values](lic_tract_map.png)

Overall, LIC is below the Queens average, but it acts more like a few different areas than one neighborhood. The northern tracts around Ravenswood are low (0.37 to 0.42), the middle tracts are above 0.50, and Queensbridge is the lowest. Since these kids grew up in the 1980s and 1990s, the numbers describe an older, more industrial LIC, not the waterfront towers that are there now.
