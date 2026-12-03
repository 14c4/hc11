# Fresh Meadows, Queens

Luciano Morote, CSci 127 Honors, Fall 2026

[Back to our team's Queens page](../queens-borough/)

## Census Tracts

These are the Census Tracts used for Fresh Meadows:

| Census tract IDs |
|---|
| 36081122300 |
| 36081133300 |
| 36081133900 |
| 36081134100 |
| 36081134701* |
| 36081134702* |

\*Tracts 134701 and 134702 were not in the dataset, so they are not included in the statistics below.

## Spotlight Map (HC 5)

![Spotlight map of Fresh Meadows](hc5_map.png)

## Neighborhood Profile (HC 2)

Fresh Meadows is a neighborhood in Queens which is centered around the zipcode 11365, and a lot of the people living there are asian with about 45% of the neighborhood being asian and the majority sex being 52% female. The median household income is $81,258 while only 10.4% of people are below the poverty line. The people in Fresh Meadows also tend to be older with a median age of 44.9, yet most of the people still fall in the 18 to 64 age range.

Demographics:

| Statistic | Value |
|---|---|
| Zipcode | 11365 |
| Median age | 44.9 |
| Most common age range | 18 to 64 |
| Majority race | Asian (45%) |
| Majority sex | Female (52%) |
| Median household income | $81,258 |
| Below poverty line | 10.4% |

## Key Concepts (HC 3)

Intergenerational economic mobility is how a child's economic status in adulthood compares to their parents' status, and the Opportunity Atlas measures this by looking at children's average outcomes when they are adults such as household income, incarceration rates, and teen birth rates. It covers 20.5 million children born around 1978-1983 and organizes them by the census tract where they grew up instead of where they live now, which matters because where a child grows up says more about their mobility. Census tracts are small areas of about 1,500 to 8,000 people that approximate neighborhoods, and even if two tracts are right next to each other they could have totally different outcomes. The main value we used is `kfr_pooled_pooled_p25` which is the average adult income rank the model predicts for kids whose parents were around the 25th percentile, averaged across race and gender. Yet the Atlas still has its limits since it only covers kids born in 1978-1983 so it might not show how neighborhoods are today, and tracts with smaller sample sizes can get thrown off by outliers. Because of this the Atlas should be treated as a starting point for looking into neighborhoods rather than definitive proof.

## Borough Research (HC 4)

Queens has a lot of differences in economic outcomes across the borough, and a lot of these differences go back to history and policy. Areas like Forest Hills, Whitestone, and Fresh Meadows were targeted for wealthier groups of people since their inception, with Fresh Meadows originally being developed to house WW2 veterans and their families giving it a low density suburban feel near the city. Meanwhile areas like Jamaica had zoning laws that limited new housing and businesses. After the Immigration and nationality Act of 1965, immigrants that were not hired by major companies would make their own small businesses hiring one another, which grew opportunity in areas like Jackson Heights and Flushing. On the other hand school zoning lines kept the disadvantaged communities poor and the ones with opportunity stable. Recent plans are trying to fix these gaps such as the Jamaica rezoning plan, the OneLIC plan in Long Island City with affordable housing, and free 2-K in South Queens. Compared to the other boroughs Queens is in the middle, ranking 3rd for median income at $85,273 and 4th for highest poverty rate at 12.2%.

## Key Statistics (HC 7)

The outcome below comes from `kfr_pooled_pooled_p25`.

| Measure | Fresh Meadows | Queens |
|---|---|---|
| Mean | 0.610 | 0.487 |
| Median | 0.609 | 0.493 |
| Standard deviation | 0.007 | 0.076 |
| Lowest tract | 0.604 | 0.303 |
| Highest tract | 0.620 | 0.691 |

All 4 of the Fresh Meadows tracts with data are above both the Queens mean of 0.487 and the NYC mean of 0.452, and all 4 of them are in the top 37 of the 640 Queens tracts with data. The standard deviation is also a lot lower in Fresh Meadows at 0.007 compared to 0.076 for Queens, which shows the tracts in Fresh Meadows are really close to each other in outcome.

Overall Fresh Meadows is one of the highest mobility areas in Queens, as children from low income families who grew up there reached around the 61st percentile in income as adults which is about 12 percentile points higher than the Queens average. This shows that where a child grows up in Queens can make a big difference, and Fresh Meadows is one of the places that gives kids a lot of opportunity.
