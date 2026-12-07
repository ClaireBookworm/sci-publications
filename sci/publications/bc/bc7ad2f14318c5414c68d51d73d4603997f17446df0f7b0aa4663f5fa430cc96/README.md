# Cameroon's 99% antenatal syphilis treatment figure needs reconciliation with all ten regional returns

Cameroon's 2024 national HIV programme report records 2,432 syphilis treatments for 6,892 diagnoses among pregnant antenatal attendees (35.3%). The country's submission to WHO's Global Health Observatory (GHO) gives 99.0%. In 2023 the same two reporting channels agreed within half a percentage point. In 2024, even the region with the highest recorded treatment proportion reached only 60.2%. A different mix of the ten published regional rates cannot explain 99%. The Centre regional team has the strongest count-based reason to trace what happened between diagnosis and the recording of treatment. [CNLS annual reports, Table 28 in both years](https://www.cnls.cm/catdocument/rapports-annuels) · [WHO treatment series for Cameroon](https://ghoapi.azureedge.net/api/PerctreatedANC?%24filter=SpatialDim%20eq%20%27CMR%27)

| Place and period | Diagnosed | Treatments recorded | Difference | Recorded treatment | WHO national |
|---|---:|---:|---:|---:|---:|
| Cameroon, 2023 | 45,699 | 17,607 | 28,092 | 38.5% | 38.9% |
| Cameroon, 2024 | 6,892 | 2,432 | 4,460 | 35.3% | 99.0% |
| Centre, 2024 | 1,379 | 351 | 1,028 | 25.5% | |
| East, 2024 | 1,128 | 514 | 614 | 45.6% | |
| Far North, 2024 | 566 | 86 | 480 | 15.2% | |
| South, 2024 | 339 | 204 | 135 | 60.2% | |

The first two rows sum all ten regions. The selected regional rows show the two largest differences and the endpoints of the rate distribution. Each difference subtracts two aggregate counts. Individual outcomes, later treatment and referrals are unresolved. The 2023 report's prose gives 17,606 treatments. Both the printed total and the sum of regional cells give 17,607. [Complete regional counts](files/regions.csv)

## What would reconcile the figures?

The CNLS report describes a first-visit screening cascade. WHO's 2024 testing indicator covers any antenatal visit in the public and private sectors. Its treatment indicator counts a documented dose among attendees with positive serology. The GHO treatment source changes from the antenatal register in 2023 to the Ministry's monthly activity report in 2024. The latter record supplies a percentage without numerator or denominator counts. In 2024 WHO also reports 5.74% positivity, versus 2.0% in the CNLS table. These differences give a records team concrete fields to check. [WHO definitions](https://www.who.int/data/gho/indicator-metadata-registry/imr-details/3777) · [WHO source records](files/gho.json)

**Adding fully treated people from additional sites or visits has a testable arithmetic limit.** Suppose each of the 4,460 differences represented a distinct untreated positive who remained in the WHO denominator. At 99% treatment there would have to be at least 446,000 positives. As a scale check, apply the WHO figures of 65.5% tested and 5.74% positive to the CNLS planning estimate of 1,088,041 expected pregnancies, allowing every pregnancy to attend ANC. That gives at most about 40,907 positives and 409 without treatment at 99%. Under those shared-cohort assumptions at least 4,051 of the 4,460 differences need another explanation. Even allowing 50% more pregnancies, universal screening, 5.745% positivity and 98.5% treatment leaves at least 3,054. These calculations test whether adding other attendees alone suffices. They do not estimate how many women received care. Later treatment of the same people, a different definition of a positive result, or corrections to the underlying records would break the assumptions. [CNLS 2024, Tables 24 and 28](https://www.cnls.cm/uploads/docs/2025-10-21-rapport-annuel-2024-draft-final-24062025.pdf)

## Which records to check first

For a review of treatment documentation, start with Centre's 1,028-count difference. Ranking by diagnosis volume selects Centre as well. Ranking by the lowest treatment percentage or the largest first-visit screening shortfall selects Far North. A screening review there has more recent support. In January–June 2025 its table lists 36,094 syphilis tests for 86,542 antenatal attendees (41.7%). CNLS reports that delivery-room testing is incompletely captured. Nationally the same table counts 3,490 positives and omits treatment counts. The prespecified test of continued low treatment and Centre's later rank therefore remains unscored. The national screening numerator of 227,194 recurs in Global Fund reporting, with a denominator of 364,223 versus CNLS's 364,400. Shared routine data limit its value as independent corroboration. [CNLS semester report, pp. 25–26](https://www.cnls.cm/uploads/docs/2026-04-06-rapport-s1-2025.pdf) · [Global Fund grant observations](files/grant-screening.csv)

The national programme can first retrieve the exact numerator, denominator, facility list, case definition, treatment window and revision date used for the 99% submission. A regional team can then reconcile one completed quarter of facility totals across ANC, pharmacy and referral reports with equal follow-up. Count later treatment, confirmed nonreceipt and unresolved documentation separately. Check stock cards, charges and administration records where a discrepancy remains. The public counts alone establish neither a supply shortage nor a fee barrier, and they do not measure congenital outcomes.

## Evidence and reproduction

The prediction and thresholds were recorded before opening the CNLS tables. All ten regions were retained, including Nord-Ouest's 106.4% screening return in 2023. Source hashes, WHO row IDs, the later-period plan and the no-network rerun accompany the report. Licensing details and author verification are in the self-check. [Frozen comparison](files/cameroon-plan.md) · [Time holdout](files/cameroon-holdout.md) · [Source manifest](files/sources.tsv) · [Author checks](files/self-check.md)
