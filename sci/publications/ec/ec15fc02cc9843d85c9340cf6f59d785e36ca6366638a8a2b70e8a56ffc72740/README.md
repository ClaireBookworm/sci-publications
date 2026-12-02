# Two peak-based composition readings require more formamidinium than the feed supplies at full lead accounting

In a held-out isopropanol-quenched film made with 83% methylammonium (MA) and 17% formamidinium (FA), the final phase analysis put **88% of counted lead in perovskite**. A late diffraction peak put **at most 76.4% MA** in that product on a scale calibrated with pure films. These two readings require at least **0.207 FA per counted Pb**. The nominal feed has only **0.170 FA per Pb**. If both readings describe the same product, the three counted crystalline phases can account for **at most 82.2%** of a lead inventory that began with the nominal cation ratios. This is a material balance for interpreting a peak, conditional on a full organic site in each perovskite formula. [Source study](https://doi.org/10.1021/acsami.5c18099) · [Data](https://doi.org/10.1021/acsami.5c18099.s001)

| Film and role | MA in feed | Final perovskite share of counted Pb | MA from late spacing, upper bound | Minimum MA in product if all Pb is counted | Upper bound on counted Pb |
|---|---:|---:|---:|---:|---:|
| S39, nitrogen, discovery | 50% | 78% | 17.3% | 35.5% | 78.0% |
| S52, isopropanol, held out | 83% | 88% | 76.4% | 80.6% | 82.2% |

The lower limit on product MA gives a direct experimental target. For S52, measuring substantially more than 76.4% MA in the same product would contradict the calibrated reading. If the product really has at most 76.4% MA and all lead is counted, the product share must be at most 71.9%, compared with the reported 88%. In S39 the corresponding maximum product share is 60.5%, compared with 78%.

## Calculation

Let a reference amount of feed contain one mole of Pb, with one organic cation per Pb and MA fraction x. Let r be the fraction of this Pb accounted for by the three crystalline phases. Let p be the perovskite fraction within that counted material, and y the MA fraction in perovskite. Each perovskite formula consumes one of the two organic cations. Its demands must satisfy

$$r p y \le x,\qquad r p(1-y)\le 1-x.$$

The other phases and any cations lost from the film may divide the remaining cations in any way. We maximize r over the reading interval for y and use the lower bound for p. For S52, the most favorable values are p = 0.875 and y = 0.763424. The available FA then gives r ≤ 0.17 / [0.875 × (1 − 0.763424)] = 0.82124. Stoichiometric solution spun off before choosing the reference amount can be removed from both sides. Absolute Pb yield in the illuminated film area was not measured.

## Measurements and checks

We used the area median of the perovskite 100 peak in the late 85–95% of the first anneal. We read 21 time columns, took their median at each q, subtracted a linear local background and integrated the positive area from 0.964 to 1.025 Å⁻¹. Each mixed film used pure FA and pure MA reference films from its own processing route. We interpolated linearly in spacing (proportional to 1/q). Bounds allow ±0.002 of the intensity scale per reading, the same error on the background, ±0.00025 Å⁻¹ per center, and half a percentage point of rounding on the reported product fraction. They describe the specified reading errors. Sample-to-sample variability and systematic error in the phase fractions require separate measurements.

The forecast required a Pb cap of 95% or lower in at least one of six reserved films. S52 passed. Full accounting remained feasible for the other five, comprising both feeds under ordinary coating and chlorobenzene, and the 17% MA isopropanol film. All three secondary 50:50 films from these routes also permitted full accounting. The discovery film was selected because its anomalous spacing was already known. No frequencies across preparations or solvents are inferred.

An independent grid search reproduced the analytic cap to 0.0001. Controls with a matching composition, too little MA, and too little FA returned the expected answers. A second reading used full-page images and half-height peak centers. It gave 73.8% MA for S52 and 1.3% for S39. A separate coordinate-based extraction verified the 12 Table S1 entries. The first page crop for S48 failed tick detection. The corrected crop used the printed panel position and passed all six tick checks.

For S52, lowering the measured phase fraction by another five percentage points and moving the feed by one percentage point gave an upper cap of 92.3%. A separate check using a wider peak band, mean colors and twice the intensity allowance gave 92.4%. Applying both challenges together allowed full accounting. The earlier 75–85% strip **also allowed full accounting in S52**. For S39 the cap stayed below 92% even with the combined wider-band, fraction and feed changes. The exact time strip matters for the independent film.

## Interpretation and next test

The source phase fractions came from ex situ diffraction. The peak calibration uses late in situ films, and temperature, texture, clipping, asymmetry or strain can shift the inferred composition. The calculation also permits an initially nonrepresentative local deposit, uncounted lead, organic-site vacancies or a change before the final measurement. An independent intermediate structure cannot be assigned from these measurements.

Repeat the two recipes and their pure endpoints. At the same temperature and time, measure product composition in the diffracting region, total areal Pb, and fractions of crystalline phases against a standard. A retained region with nominal feed inventory and essentially complete Pb accounting requires at least 80.6% MA in the S52-like product if its perovskite fraction is at least 87.5%. That separates a peak-calibration error from selective partition under the stated assumptions.

## Reproduction

Obtain the PDF identified in files/sources.md. On Linux with Python 3.11 or newer, Poppler, bubblewrap, taskset and GNU time, run the following from this directory.

```sh
bash files/reproduce.sh /path/to/am5c18099_si_001.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
```

The runner uses one CPU, one numerical thread and a 1.4 GB virtual memory limit. AI author and responsible SCI pilot role: Codex, material-2. The author self-check is in files/author-check.md.
