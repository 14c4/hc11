# Opportunity in Queens

CSci 127 Honors, Fall 2026. Team Queens: Fahim Rashid, Joshua Franco, Morgan Marc, Luciano Morote

## Introduction

The Opportunity Atlas is a dataset from researchers using tax and census records for about 20.5 million kids born around 1978 to 1983. It shows how those kids did as adults, grouped by the Census tract they grew up in. The main number we used is `kfr_pooled_pooled_p25`, which is the average adult income rank for kids whose parents were at the 25th percentile of income. A higher number means more upward mobility.

**Our research question:** How does upward mobility vary across Queens, and are the lower-mobility tracts concentrated in one part of the borough?

## Borough-Level Findings (HC 7)

640 of the 656 Queens tracts have a value for `kfr_pooled_pooled_p25`.

| Measure | Queens |
|---|---|
| Mean | 0.487 |
| Weighted mean (by number of kids) | 0.469 |
| Median | 0.493 |
| Lowest tract | 0.303 |
| Highest tract | 0.691 |

Compared to the other boroughs, Queens has the second highest average after Staten Island:

| Borough | Mean | Median |
|---|---|---|
| Staten Island | 0.500 | 0.520 |
| Queens | 0.487 | 0.493 |
| Brooklyn | 0.447 | 0.431 |
| Manhattan | 0.425 | 0.423 |
| Bronx | 0.405 | 0.390 |

The Queens values have two humps, one around 0.38 and one around 0.50, so the borough is split into a lower group and a higher group of tracts.

To see where the low tracts are, we took the bottom 25% of Queens tracts (below 0.430) and split the borough into areas using the middle latitude and longitude, with the Rockaways counted separately:

| Area | Tracts | Tracts in bottom 25% | Mean |
|---|---|---|---|
| Southeast | 180 | 115 (64%) | 0.418 |
| Rockaways | 24 | 15 (62%) | 0.429 |
| Northwest | 198 | 25 (13%) | 0.496 |
| Southwest | 116 | 4 (3%) | 0.512 |
| Northeast | 122 | 1 (1%) | 0.559 |

So yes, the lower-mobility tracts are concentrated. 130 of the 160 lowest tracts (81%) are in southeast Queens or the Rockaways. Northeast Queens is the opposite, with only 1 tract in the bottom 25%.

## One Block Finding (HC 8)

We compared every pair of Queens tracts whose centers are within 1 km of each other and looked for the pair with the biggest difference.

| | Result |
|---|---|
| Tracts analyzed | 639 |
| Neighbor pairs (within 1 km) | 3,180 |
| Pairs with a gap of 0.20 or more | 4 |
| Pairs with a gap of 0.30 or more | 0 |
| Largest gap | 0.232 |

The largest gap is between **tract 2500 (0.337)** and **tract 3100 (0.569)** in Long Island City, only 0.88 km apart. Tract 2500 is the Queensbridge Houses, the largest public housing development in the country. Kids who grew up there ended up 23 percentile points lower than kids who grew up a few blocks away.

Note: when we first ran the code, the top pair included tract 99900, which has 0 residents and 0 kids in the data. Its value is not based on real kids, so we left out tracts with 0 kids.

## Map of Queens (HC 9)

Each dot is a Census tract, colored by `kfr_pooled_pooled_p25`. Hover over a dot to see the tract number.

<dl>
<iframe src="mymap.html" width="600" height="400" frameborder="0"
  marginwidth="0" marginheight="0" allowfullscreen></iframe>
</dl>

## Team Members' Neighborhood Pages

- [Fahim Rashid: Long Island City](../lic-neighborhood/)
- [Joshua Franco: Jackson Heights](../jh-neighborhood/)
- [Morgan Marc: Bayside](../bay-neighborhood/)
- [Luciano Morote: Fresh Meadows](../fm-neighborhood/)
