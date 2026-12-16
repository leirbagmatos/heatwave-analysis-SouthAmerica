# Annual heatwave metrics for South America (1984–2025)

The [annual dataset](products/annual/) contains 42 GeoTIFF files, one per year. Each file provides six heatwave metrics and a quality flag for each grid cell on a 0.25° × 0.25° grid. We derived the metrics from ERA5 hourly air temperature at 2 m.

Use the files in this directory together. Earlier versions of the dataset used different processing rules.

## GeoTIFF bands

The files retain their original band names. The manuscript uses the English abbreviations shown below.

| Band | Band name | Manuscript | Definition | Unit |
| --- | --- | --- | --- | --- |
| 1 | `NE` | EN | Number of complete heatwave events starting in the year | events yr⁻¹ |
| 2 | `IM_event` | MEI | Mean event intensity. We average the daily temperature excess above P90 within each event, then average across events with equal weight per event. | °C |
| 3 | `DM` | MED | Mean duration of complete events starting in the year | days event⁻¹ |
| 4 | `DT` | TAD | Total annual duration, counting all heatwave days in the calendar year | days yr⁻¹ |
| 5 | `IM_day` | Auxiliary | Mean temperature excess above P90 across heatwave days in the year, with equal weight per day | °C |
| 6 | `CE` | Auxiliary | Sum of daily temperature excesses above P90 across heatwave days in the year | °C·days yr⁻¹ |
| 7 | `QC` | QC | Quality flag for the grid cell and year | Code |

For the manuscript’s mean event intensity (MEI), use **band 2**. Band 5 answers a different question: how far above P90 was the average heatwave day?

## Heatwave definition

We calculated daily maximum temperature (Tmax) from the 24 hourly values between 00:00 and 23:00 UTC. For each grid cell and calendar day, we estimated the 90th percentile (P90) of Tmax over 1991–2020 using a centred five-day window (±2 days) and R’s type 7 quantile estimator. The window wraps around the end of the year.

We excluded 29 February from the reference samples and used the mean of the thresholds for 28 February and 1 March as its threshold. We retained leap days when detecting heatwaves.

We defined a heatwave as at least five consecutive days with Tmax strictly above the local daily P90. We tracked events continuously across calendar years.

## How to interpret annual values

We assign each complete event to its start year for EN, MED and MEI. For TAD, `IM_day` and `CE`, we assign each day to the calendar year in which it occurred.

For example, a heatwave from 29 December to 3 January counts as one six-day event starting in December. It contributes three days to TAD in each year. The second year can therefore have a positive TAD even when EN is zero.

## Quality flags and missing values

Check band 7 before calculating statistics.

| QC | Interpretation |
| --- | --- |
| 0 | Valid cell and year. Some averages may still be undefined, as explained below. |
| 1 | A run above P90 touches the start or end of the record. We exclude all six metrics for the affected cell in each year that overlaps the run. |
| 2 | Missing daily Tmax data. We exclude the cell for the full record. |
| NoData | Outside the study mask. |

For valid cells and years:

* If no event starts in the year, `NE` is zero and `DM` and `IM_event` are undefined.
* If no heatwave day occurs in the year, `DT` and `CE` are zero and `IM_day` is undefined. Otherwise, `IM_day = CE / DT`.

Keep undefined and excluded values separate from valid zeros.

## ERA5 source and citation

The source data come from the Copernicus Climate Data Store: [ERA5 hourly data on single levels from 1940 to present](https://doi.org/10.24381/cds.adbb2d47).

When using these metrics, please cite the ERA5 dataset above and the reanalysis description: Hersbach H et al. (2020) [The ERA5 global reanalysis](https://doi.org/10.1002/qj.3803). *Quarterly Journal of the Royal Meteorological Society* 146:1999–2049. Please also identify the version of this repository you used by recording its commit identifier.
