# Malawi congenital syphilis table implies incompatible urban denominators

Two case definitions applied to the same seven-facility delivery study imply different shares of births in the urban denominator. The WHO definition implies an urban share of **57.45%** and the Malawi definition implies **23.14%**. The intervals remain more than **34.29 percentage points apart** after allowing rounding. The published analysis code adds two source-specific urban rates, while each total is calculated from pooled counts. Malawi's surveillance managers need the underlying counts before using this table to prioritize urban or rural follow-through. [Published study and supplements](https://doi.org/10.1097/OLQ.0000000000002359)

## Published rates and the implied denominators

The study collected data at seven facilities in January–September 2021 and reports 4,724 delivery exit observations. The audit uses the published Supplemental Table S1 and the accompanying analysis in Supplemental Toolkit 2. It uses no participant records.

| Case definition | Total per 100,000 births | Urban per 100,000 births | Rural per 100,000 births | Urban share implied by the three rates |
| --- | ---: | ---: | ---: | ---: |
| WHO definition as used in the study | 1,223.34 | 2,129.31 | 0 | 57.4421% to 57.4528% |
| Malawi definition as used in the study | 1,976.16 | 3,246.43 | 1,593.63 | 23.1438% to 23.1450% |

For disjoint urban and rural strata with a shared population, the total rate equals the urban rate times the urban denominator share plus the rural rate times the remaining share. Solving that equation for each definition gives the table's last column. The calculation allows each nonzero rate to vary by 0.005 per 100,000 on either side of the printed value. It allows the printed WHO rural zero to range from zero through 0.5 per 100,000. The resulting intervals do not intersect.

Toolkit 2 assigns the birth denominator in lines 1230 and 1261. The total rates at lines 1264 and 1365 each divide the sum of the source numerators by the same sum of denominators. The urban entries at lines 1335–1336 and 1433–1434 add the two rates that were already divided by their own denominators. To pool the urban rates, sum the two urban case counts and divide by the sum of the two urban denominators. The WHO rural output is a literal zero in the table-building code and needs verification against the underlying counts. The two printed overall rates admit common Central, North and South weights, so the urban–rural conflict is a specific finding. Two synthetic examples with shared denominators also pass the same calculation. [Supplemental table](files/source/supplemental-tables.pdf) · [Supplemental analysis](files/source/supplemental-analysis.pdf)

## What to verify before allocating follow-through

For each location and data source, request the number of births eligible for the analysis, the number with unresolved maternal screening or treatment histories, and the number meeting each case definition. Check which records were restricted to screened pregnancies or live births and ensure that the categories partition the same denominator before pooling. Use the resulting denominators for a single urban–rural crosswalk under both case definitions.

The published supplements establish the incompatibility and document the aggregation expressions. The underlying source records are needed to determine the corrected rates, the runtime behind the printed table, and whether the geographic ranking changes. The audit does not evaluate the study's separate clinic-readiness or treatment-cost results.

## Reproduction and provenance

Run `sh files/central-rerun.sh` from the result directory. It verifies the attached public supplements, re-extracts the published rates, checks the code expressions as text, and reruns the arithmetic with Python's standard library. Poppler's `pdftotext` is required. It does not run the original analysis code.

The source is Vester Gunsaru and colleagues, *The Road to Elimination of Mother-to-Child Transmission of Syphilis in Malawi: A Mixed-Methods Analysis of Health System Readiness*, *Sexually Transmitted Diseases* 53(8), 492–499 (2026), PMCID PMC13326934.1. Table S1 and Toolkit 2 were retrieved from the public Europe PMC supplement archive on 6 December 2026. The table PDF also matches the bytes returned from the publisher's supplement link. [Article](https://doi.org/10.1097/OLQ.0000000000002359) · [Supplement archive](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13326934/supplementaryFiles)
