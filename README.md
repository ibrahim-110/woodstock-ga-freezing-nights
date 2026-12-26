# Freezing nights near Woodstock, Georgia, 2001-02 to 2025-26

How often it gets cold enough to freeze water pipes around Woodstock, GA (Cherokee County, north of Atlanta). Counts of nights at or below 32°F, 20°F and 15°F for each winter, October 1 through April 30, from two NOAA airport stations.

Tables with notes: [Freezing nights near Woodstock, GA](https://waterdamagewoodstockga.com/research/freezing-nights-woodstock-ga)

## Main figures

| Station | Winters | Average nights at 32°F or below | Average nights at 20°F or below |
|---|---|---|---|
| Cartersville Airport, about 19 miles west of Woodstock | 25 (2001-02 to 2025-26) | 62.8 | 6.8 |
| Kennesaw, McCollum Field, about 8 miles southwest | 7 (2019-20 to 2025-26) | 42.4 | 4.1 |

- Every one of the 25 winters at Cartersville had at least one night at or below 20°F. Sixteen had five or more.
- January averages 4.3 nights at or below 20°F at Cartersville, the most of any month.
- The lowest reading was -2°F at Cartersville on January 30, 2014. Rome, GA recorded -1°F and Dallas, GA 2°F on the same date.

The two averages cover different winters, so do not compare them directly. Over the same seven winters Cartersville averaged 48.6 nights at or below 32°F and 3.9 at or below 20°F.

## Files

**data/freezing-nights-by-winter.csv** (32 rows, one per station and winter)

| Column | Meaning |
|---|---|
| station_id, station_name | NOAA GHCN station |
| winter | October 1 to April 30, for example 2013-14 |
| nights_on_file | Dates with a usable daily low |
| nights_missing | Dates with no usable daily low |
| nights_missing_dec_to_feb | Missing dates that fall in December, January or February |
| nights_32F_or_below, nights_20F_or_below, nights_15F_or_below | Count of dates with a low at or below that temperature |
| first_32F, last_32F, first_20F | First and last dates at that level. Blank if there was none |
| lowest_F, lowest_date | Lowest reading and the first date it was reached |

**data/freezing-nights-by-month.csv** (14 rows): average nights per winter at or below 32°F and 20°F, by station and month.

**data/daily-low-temperatures.csv** (6,738 rows): the daily lows behind the counts, in °F. Missing and flagged dates are left out.

## Method

Daily minimum temperatures (TMIN) come from NOAA's Global Historical Climatology Network, GHCN-Daily, downloaded on December 25, 2026. Values that failed NOAA's own quality checks were removed, including a false 1°F at Cartersville on December 6, 2008. A "night" here is a calendar date with a daily low at or below the threshold.

The 20°F threshold follows Texas A&M AgriLife Extension, which says pipes have the potential to freeze and burst when the outside temperature is 20°F or below.

## Limits

- Missing dates are not counted as freezing, so some totals may be low. Most winters miss 0 to 5 dates. Kennesaw 2019-20 misses 14, seven of them in December to February.
- Airport readings are taken in the open. Low spots can be several degrees colder and built-up blocks a little warmer.
- Twenty degrees is a planning number. Wind, a gap in the insulation or a heating outage can freeze a pipe on a milder night.
- NOAA has not reviewed this analysis.

## Sources

- NOAA National Centers for Environmental Information, GHCN-Daily: [Cartersville Airport, USW00053873](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND:USW00053873/detail)
- NOAA National Centers for Environmental Information, GHCN-Daily: [Cobb County International Airport, USW00063813](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND:USW00063813/detail)

The files are also archived on Zenodo: [doi.org/10.5281/zenodo.25631866](https://doi.org/10.5281/zenodo.25631866)

## License and who made this

The counts and tables are shared under CC BY 4.0. The daily lows are NOAA data; please credit NOAA for them.

Compiled by Woodstock Water Damage Restoration, waterdamagewoodstockga.com. It is a referral service that connects callers with independent local restoration companies and may be paid for calls. It is not a contractor, a weather service or a government office.
