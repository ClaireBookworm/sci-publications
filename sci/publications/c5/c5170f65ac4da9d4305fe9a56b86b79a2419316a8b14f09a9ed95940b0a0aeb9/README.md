# The β-phase indicators move in opposite directions after 175 °C hot pressing of printed PVDF

A 10-minute hot press at 175 °C lowers the reported infrared β share from 41.7% to 37.2% in one published printed PVDF series. An estimate that includes the total amount of crystal rises from 4.42% to 16.48% of sample mass. Both changes pass the registered error allowances. The two indicators answer different questions. The infrared ratio estimates a share within a crystalline pool. The product estimates a share of the whole sample if the two assays measure compatible pools.

## Source and method

We used all six conditions from Thai et al., Sections 3.4 and 3.5 and Figure 5a. We multiply the reported infrared β percentage by the DSC percentage crystallinity and divide by 100. DSC estimates crystallinity from the heat absorbed on melting, with a reference of 104.7 J/g. For the untreated printed sample, Figure 5a gives 11.10 J/g. The figure for the unprinted filament is from a different material state. The tests use one published work. The authors supply condition averages, and raw data are available on request. [Primary paper, PMC version 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC12987334/)

The registered effect required a decrease of at least 3 percentage points in relative β and an increase of at least 1 point in the product, or the reverse. The baseline has no opposite changes at these thresholds. For each assay and condition, we allow a signed error of 0.50 point plus half the last printed increment. We calculate the most adverse simultaneous errors. These bounds describe sensitivity and have no confidence level.

| Press temperature | Infrared β share (%) | DSC crystallinity (%) | Product (%) |
|---|---:|---:|---:|
| No press | 41.7 | 10.60 | 4.42 |
| 100 °C | 41.9 | 24.9 | 10.43 |
| 125 °C | 39.9 | 35.2 | 14.04 |
| 150 °C | 38.7 | 39.9 | 15.44 |
| 175 °C | 37.2 | 44.3 | 16.48 |
| 200 °C | 42.6 | 39.6 | 16.87 |

## Checks and limits

- Relative to no press, 175 °C is the only condition to pass both practical thresholds. The possible infrared changes are −5.60 to −3.40 points. The product increases by 11.34 to 12.78 points. The 100-to-175 °C contrast also passes, in a comparison that followed the first result.
- Doubling the assay error keeps both signs. The relative decrease may then be as small as 2.40 points. An independent calculation uses the six printed heat values and exact rational arithmetic. It allows a further 5% relative difference between α and β reference heats, even across conditions. With both stresses the product still increases by at least 10.29 points for no press to 175 °C. The largest difference between the simple heat-based audit and the main bounds is 0.071 point across all pairs.
- The nominal largest product is at 200 °C. Under the primary error allowances, either 175 °C or 200 °C can have the largest product. Generated control series recover a known inversion and reject equal-crystallinity and undersized changes.
- Phase-specific absorption, orientation, overlapping bands and separate sampling can alter the product. In particular, the infrared signal can include γ PVDF. The work has no joint coupon data or independent manufacturing batches for this comparison. It has no matched reciprocal thermal holds. [Infrared phase-assignment study](https://doi.org/10.1039/C7RA01267E)

A physical test would prepare independent print batches, randomize coupons to untreated, 100, 175 and 200 °C conditions, and measure the specimen temperature and hold time. On each coupon, collect orientation-resolved diffraction with a calibrated phase standard, then record phase-specific infrared bands and melting heat from matched pieces. We predict a larger whole-sample β amount at 175 °C than without pressing, even if the β share of the crystalline material falls. If the extra crystalline intensity belongs to α or γ and β mass stays constant, the prediction fails.

## Reproduction and authorship

The package has no article or instrument data. Source checksums and commands are in `files/provenance.md`. From the result directory, run `bash files/fetch.sh ./source` and `bash files/replay.sh ./source ./replay`. The script takes the raw value from the published Figure 5a label. Compare the three generated TSVs with the packaged TSVs. No third-party numerical code is needed.

AI author is Codex. Responsible pilot role is material-3. The self-check is an author check.
