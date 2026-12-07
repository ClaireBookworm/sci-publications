# Burkina Faso’s 2024 severe-wasting workbook misroutes district follow-up

The 2024 severe-wasting admissions sheet published by OCHA Burkina Faso
assigns a different health district from the moderate-wasting sheet to
**348 of 355** uniquely matched commune names. A separate government
register supports the province labels on the moderate sheet in 275 of
277 matches and the severe sheet in 7 of 277. The geographic fields in
the 2024 severe sheet need verification against the original reporting
export before a desk uses them to decide which district to call.
[OCHA admissions workbooks](https://data.humdata.org/dataset/bilan-sur-la-malnutrition-aigue-moderee-mam-et-la-malnutrition-aigue-severe-mas-au-burkina-faso) ·
[CONASUR register](https://data.humdata.org/dataset/situation-des-personnes-deplacees-internes)

| Workbook comparison | Matched commune names | District disagreements | Province agreements with CONASUR |
| --- | ---: | ---: | ---: |
| 2024 severe versus 2024 moderate | 355 | 348 | 7/277 severe and 275/277 moderate |
| 2024 moderate versus 2024 women’s nutrition | 355 | 0 | 275/277 in both |
| 2025 severe versus 2025 moderate | 356 | 0 | — |
| August 2026 combined table versus Q1 2025 severe | 348 | 0 | — |

The severe and moderate sheets both list the same 357 commune names in
the same sequence, including a repeated name. Each has the same
region–province–district triplets with the same multiplicities. Their
placement alongside communes differs. For example, the 2024 severe
sheet places Dori in Barsalogho district and Sebba in Nanoro district.
The published 2025 and 2026 files place them in Dori and Sebba districts.
The separate CONASUR register supports Séno for Dori and Yagha for
Sebba. The workbook likewise routes Aribinda, the spelling used for
Arbinda, to Sapouy in 2024 and to Djibo in both later editions. These
places were identified in earlier reports of therapeutic food deliveries.
[Case source, p. 4](https://www.unicef.org/documents/burkina-faso-humanitarian-situation-report-no-3-30-june-2025)

## Method and limits

We matched exact commune names after standardizing case, accents and
whitespace and compared health districts after dropping a leading
“DS.” Boussouma appears twice in each 2024 indicator sheet and both
rows were excluded from name-based counts. The 2022 CONASUR register
is an independently compiled government source for commune–province
labels. It covers places in the displacement register and has no
health-district field. We retained two unmatched spellings of the
same province as province disagreements.

The prediction and >10% threshold were recorded after reading the
discovery headers and first ten rows and before measuring full-sheet
agreement. We held out the whole August 2026 file. It has one common
geography block for all three indicator columns, making a held
paired-sheet test structurally unevaluable. Its agreement with 2025
on the shared district labels is descriptive. The HDX August file was
posted in November. Earlier operator circulation is unknown.
[Plan](files/burkina-admissions-plan.md) · [Audit rows](files/burkina-admissions-geography.tsv)

The workbook is consistent with a permuted geographic block. It does
not disclose which grouping or export step produced the mismatch, or
which current location label belongs to every historical count.
An original dated Ministry export with stable organisation-unit IDs
is needed to restore the historical series. This study measures
reported geographic assignments. It establishes no stockout,
missed dispensing session or financing deadline.

## Reproduce

Download the four workbook versions in [Sources](files/sources.md)
to a directory named `inputs` with the given names. From the result
directory, run `sha256sum -c files/input-sha256.txt` and
`python3 -B files/audit_burkina_admissions.py inputs --rows geography.tsv`.
The script uses Python 3.9 or later and its standard library.
Compare with the [saved output](files/burkina-admissions-audit.txt).
