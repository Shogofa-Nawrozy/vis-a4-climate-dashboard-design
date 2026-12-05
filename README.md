# Climate Dashboard Design: Journalists and WWF

A written visualization design for two climate dashboards, with hand-drawn sketches and a short reflection on encoding choices. This assignment designs the dashboards; the journalist dashboard is implemented in the follow-up project, Austria & EU Emissions Dashboard.

This is coursework from **Visualization and Visual Data Analysis** (winter semester 2024), University of Vienna.

## Users and tasks

**Data journalists** writing about Austria’s climate performance for a general audience:

1. Compare Austria with European peers on emissions, temperature, and forest indicators.
2. Summarize which sectors drive Austria’s emissions.
3. Track progress against a 2030 emissions target.

**WWF-style conservation analysts** looking at habitat threat:

1. Locate regions with high forest loss.
2. Relate temperature change to forest loss, with disaster frequency as a third attribute.
3. Identify regions where several threats stack up.

## Designs

The sketches in `1.jpg`–`5.jpg` and the full write-up in `a12314943_A4.pdf` cover:

- A journalist dashboard: Europe choropleth, Austria-vs-peers bars, an emissions trend with a target line, and a sector breakdown.
- A conservation dashboard: a world threat map, a temperature-vs-forest-loss scatter plot (point size encodes disasters), stacked threat bars, and a forest-cover timeline.
- Task abstraction, interaction (click, hover, brush), color choices, and a reflection on what each design does well and where it falls short.

## Data

The design uses three indicators from the [IMF Climate Change Indicators](https://climatedata.imf.org/):

| File | Indicator | Years |
| --- | --- | --- |
| `datasets/23_Annual_Surface_Temperature_Change.csv` | Temperature change vs. the 1951–1980 baseline | 1961–2024 |
| `datasets/13_Forest_and_Carbon.csv` | Forest area and carbon stocks | 1992–2023 |
| `datasets/14_Climate-related_Disasters_Frequency.csv` | Climate-related disaster frequency | country-year |

Emissions figures in the report refer to national greenhouse-gas inventories (IMF indicator 03). That table is large and is not stored in this repository; it is included with the implemented dashboard instead. The full 26-indicator IMF download that was used while exploring the data is also left out, because the published indicators are available from the IMF and most of them are not part of this design.

Underlying series are compiled by the IMF from sources that include UNFCCC, EDGAR, and FAO FAOSTAT. FAO FAOSTAT content is under [CC BY-NC-SA 3.0 IGO](https://www.fao.org/contact-us/terms/en/).

## Files

| File | Role |
| --- | --- |
| `a12314943_A4.pdf` | Submitted report |
| `1.jpg`–`5.jpg` | Sketch pages |
| `datasets/` | The three indicator tables used in the analysis |

## Author

Shogofa Nawrozy
