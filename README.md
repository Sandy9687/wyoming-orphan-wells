# Idle and orphaned oil and gas wells in Wyoming

Which Wyoming oil and gas wells are sitting idle but not plugged, how long they have been idle, who holds them, where the state's orphan wells are, and how many people live near them. Built from the WOGCC well file (August 2025) and the USGS Documented Orphaned Well Database.

**Live map:** https://sandy9687.github.io/projects/wyoming-orphan-wells/

## What it finds

- 4,995 wells with an operator are shut-in, temporarily abandoned or dormant: 11.3% of about 44,700 unplugged wells.
- Their status was last reported a median of 9.5 years ago; 3,650 (73%) have been idle five years or more.
- 73% are in the Powder River Basin and 1,652 are coal-bed methane wells, 91% of them drilled in the 1997 to 2010 boom.
- Sheridan County has 47% of its unplugged wells idle; Campbell County has the most (1,493, 19%).
- 344 operators hold idle wells; the ten largest hold 63%. One operator has 1,143 (34% of its wells).
- WOGCC lists 1,053 orphan wells: 681 plugged (mostly coal-bed wells, 2017 to 2021) and 372 still unplugged, 130 of them in one Crook County oil field.
- 8,323 residents live within 1 km of an idle well and about 5,100 within 1 km of an unplugged orphan.

## Method

1. WOGCC well file (7 August 2025 copy on ArcGIS Online, 59,996 wells after removing expired, withdrawn and denied permits).
2. Status and well-class codes grouped using WOGCC's Codes and Symbols page. Idle = SI, TA or DR. Orphan well classes (GO, OO, DO, IO, MO) are counted separately, as plugged if the status is SR.
3. A well listed as idle whose monthly production report (Form 2) from the past 12 months shows it producing or injecting is counted as active (811 wells).
4. Years idle = time since the status date. Grouped by county, field, operator, land type and coal-bed methane flag.
5. Residents within 1 km from 2020 census block populations (block representative points, cKDTree search).
6. Checks: the USGS orphan list (372 of 374 found, all within 100 m and all with orphan classes) and the 2022 WOGCC snapshot on the Wyoming Geospatial Hub (99.2% of 52,436 shared wells within 100 m).

### Limits

The well file is a third-party copy of the WOGCC file; the WOGCC Data Explorer did not respond from this machine. "Years idle" counts from the last status report, which can differ from when the well last produced. Being idle is not a sign of a leak, and an idle well with an operator is still that operator's responsibility.

## Files

- `orphan_wells.ipynb`: the full analysis, in explained sections
- `index.html`, `app.js`, `app.css`, `data/data.js`: the web map
- `outputs/`: figures and CSV tables by county and operator

## Run it

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute orphan_wells.ipynb
```

No API keys are needed. Downloads are cached in `data/raw/` (not committed).

## Data

- Wyoming Oil and Gas Conservation Commission well file, August 2025 copy: https://services7.arcgis.com/GxCt09SnYnUYb8kb/arcgis/rest/services/Wyoming_Wells__Aug__2025/FeatureServer/39
- WOGCC Codes and Symbols: https://wogcc.wyo.gov/public-resources/help-with-website/codes-and-symbols
- USGS Documented Orphaned Oil and Gas Wells: https://energy.usgs.gov/api/dowdb/v1/wells
- Wyoming Geospatial Hub, WOGCC wells (2022): https://services.wygisc.org/HostGIS/rest/services/GeoHub/WOGCCActiveWells/MapServer/0
- U.S. Census Bureau TIGER/Line and 2020 census blocks
