# Correction: the Hyades leading-tail excess in Gaia DR4 is about 1 sigma above equal tails, not 2 sigma, once field-star noise is measured; the measured ratio is unchanged

This corrects "In Gaia DR4 the leading tidal tail of the Hyades holds about 1.8 to 2 times as many stars as the trailing tail, about 2 sigma above equal; our earlier near-equal count was biased" (sci:sha256:0c845704b13bf934f3823a452679458685f52d03fa5280ba50daebdc02f1ee8e, published 13 December 2026). It replaces the significance statements in the title, the abstract, Sections 4 and 8 and one citation reason, the "Controls" bullet of Section 4, and one line of the Limits. The ratio q itself, Tables 1 and 2, the cloud-encounter results and the Praesepe section are unchanged. Written on 14 December 2026 with AI research agents (Claude Code).

## Summary

- **q is unchanged.** We re-downloaded the Hyades field from Gaia DR4 without the velocity pre-cut the original data had. The two values fixed in advance become 1.80 and 2.02, against 1.83 and 2.06 as published.
- **The old pre-cut did not move q.** It removed about 15 to 20% of the background sample (the "sideband") used to subtract field stars, but q changed by only -0.03 to -0.04.
- **The significance falls from about 2 sigma to about 1 sigma.** The original paper counted only two sources of error: counting noise and the size of the selection region. We have since measured a third, the lumpiness of the real field of stars, and it is the largest of the three.
  - **The test.** We added equal mock tails (q = 1) to the real DR4 field at eight places away from the cluster and ran the same selection. In 4.5% of those trials q came out at 1.80 or more, about 1.7 sigma.
  - **The combined figure.** With field noise and region size together, the excess is about 1 sigma above q = 1.
  - **Two limits on that test.** It rests on only eight patches of field, and 17 of its 18 high trials come from one patch.
- **What this leaves.** These data do not show a significant excess. They do not show equal tails either: the registered 95% interval for q is 0.53 to 6.1.

## What we did

**1. Re-pull without the pre-cut.** The original paper worked from DR4 rows cut to within 8.5 km/s of the cluster's constant velocity. Its template selection, however, takes its field sample at 4 to 8 km/s from the local template velocity, which can lie several km/s from the cluster velocity. So part of each star's sideband fell outside the downloaded data.

- **The new pull.** We pulled the Hyades again from the ESA Gaia archive (gaiadr4.gaia_source) with a 20 km/s window, a 275 pc sphere and parallax over error above 5. That gave 4,385,420 rows, in 63 source_id slices with no gaps. We then ran the published selection, unchanged.
- **The truncation was real.** On average, 80% of each leading star's sideband area and 86% of each trailing star's lay inside the old pre-cut.
- **The published values are reproduced.** Imposing the old pre-cut on the new pull gives 1.84 and 2.07, against the published 1.83 and 2.06.

| template | published | new pull, old pre-cut | new pull, full window | 95% interval (likelihood, full window) |
|---|---|---|---|---|
| no bar (V0) | 1.83 +- 0.27 | 1.84 +- 0.28 | **1.80 +- 0.30** | 1.32 to 2.52 |
| bar 45 + spiral (B45S) | 2.06 +- 0.33 | 2.07 +- 0.34 | **2.02 +- 0.37** | 1.45 to 2.93 |

With the full window, the V0 counts are 259 leading stars on 72.5 background, and 210 trailing stars on 106.3 background. The correction raises both backgrounds. Both tails lose about the same fraction of their net count, so q barely moves. The region-size scan becomes 2.33, 1.80, 1.69 and 1.34 at 10, 15, 20 and 25 pc (V0).

**2. Field-injected null.** The original "Controls" bullet ran the selection at eight displaced positions where only field stars should pass, and reported 15 +- 20 stars per tail. With the full sideband, the residuals are larger:

- The mean is -8 +- 20 (standard deviation) leading and +6 +- 25 trailing.
- Single positions range from -53 to +59 stars per tail.
- One position, +50 pc in the Galactic plane, gives -53 leading and +59 trailing.

A residual of 20 to 60 stars is not small next to the trailing net count of about 104. Counting noise does not include it.

To measure its effect on q, we used the test fixed in advance (before any count was made with the new pull):

1. Inject a mock tail with equal leading and trailing counts (113 stars per tail, simulated in the B45S model, with DR4-like errors) at each of the 8 displaced positions, with the real tail masked out.
2. Select it with the V0 template at 15 pc, together with the real field stars there.
3. Fit q from the total counts.

This gives 50 trials per position, 400 in all. The field part of each trial is fixed by its position. So the 400 trials contain only **8 independent patches of field**; the trials resample only the mock stars.

**Results.**
- The 400 trials give ln q with median -0.06 and standard deviation 0.52. Counting noise alone gives 0.15 to 0.2.
- 18 of the 400 trials (4.5%) reach q >= 1.80. That is a one-sided p of 0.045, about 1.7 sigma.
- Of those 18, 17 come from one patch: -50 pc in the plane and +40 pc in z, which leaves +14 leading and -29 trailing field stars. The other 1 comes from +50 pc in the plane and +40 pc in z. So the 4.5% means that one of eight field patches can produce q >= 1.8 about a third of the time.
- A Gaussian reading of the same null gives 1.25 sigma.

**Combined significance.** The published "about 2 sigma" already included the region-size systematic. The like-for-like replacement is field noise plus region size:

- ln q = 0.588 and sigma = sqrt(0.517^2 + 0.277^2) = 0.587, so **Z = 1.00**.
- Adding the template term and the 0.20 escape-noise term fixed in advance gives Z = 0.94 and a 95% interval for q of 0.53 to 6.1.
- The DR4 cuts recover both mock tails equally (recovery ratio 1.00), so no recovery correction applies.

The 0.045 replaces the published "about 3 sigma from counting noise". The Z of about 1 replaces "about 2 sigma".

**Keeping the +50 pc position.** This patch makes the null wider: its trials have median ln q = -1.26. The plan names all eight positions, so dropping it would be a choice made after seeing the data. Dropping it would also barely change the empirical p (0.051 without it), though it would narrow the spread to 0.30. Its geometry is also the closest of the eight to the real tail: median distance from the Sun 132 pc (real 139 pc).

**3. Check made before this note: is that patch contaminated by Hyades stars?** If Hyades corona or near-tail stars sat in the +50 pc patch, part of its spread would be contamination rather than field noise. The mask covers stars within 15 pc of the template and within 30 pc of the cluster centre. We tested the 1,877 stars in that patch's leading sideband. We used the cached DR4 rows only, with no new query, and the peak memory was 356 MB.

- **No corona or near-tail stars.** The nearest of the 1,877 is 79 pc from the Hyades centre (median 109 pc). Only 9 move within 2 km/s of the Hyades velocity, and all of those are more than 80 pc from the centre.
- **Why that sideband is large.** 1,169 of its stars lie 40 to 80 pc from the Sun, against 142 of the 634 trailing sideband stars. It is dense nearby field.
- **A smaller effect we found.** The same patch's trailing on-count holds up to 24 stars within 80 pc of the centre that move like Hyades members.
  - Removing them from that patch leaves p at 0.045 and raises Z from 1.00 to 1.07.
  - We also removed every such star from all eight patches. Some of these are chance field stars, so this is an upper bound. Then p rises to 0.080 and Z is 0.98.

Either way, the significance stays at about 1 sigma.

## Corrected text

**Title.** "about 2 sigma above equal" becomes "about 1 sigma above equal once field-star noise is measured". The title then reads: "In Gaia DR4 the leading tidal tail of the Hyades holds about 1.8 to 2 times as many stars as the trailing tail, about 1 sigma above equal once field-star noise is measured; our earlier near-equal count was biased".

**Abstract.** Replace "With a systematic range of 1.2 to 2.9 from the size of the selection region, the excess is about 2 sigma above q = 1. That is weak evidence." with: "A later test added equal tails to the real Gaia field at eight places away from the cluster. It showed that leftover field stars add more noise than counting alone: 4.5% of those trials give q of 1.8 or more. With that noise and the systematic range of 1.2 to 2.9 from the size of the selection region, the excess is about 1 sigma above q = 1, so these data do not show a significant excess."

**Section 4, Headline bullet.** "From counting noise alone they sit about 3 sigma above 1." becomes: "From counting noise alone they sit about 3 sigma above 1. Counting noise is not the largest error, though. We later added equal tails (q = 1) to the real DR4 field at eight positions away from the cluster and ran the same selection. In 4.5% of those trials q came out at 1.80 or more, about 1.7 sigma. That figure rests on only eight patches of field, and nearly all of the high trials come from one of them."

**Section 4, Region size bullet.** "Including it, the excess is about 2 sigma above 1. Two sigma is weak evidence." becomes: "Including it and the field noise, the excess is about 1 sigma above 1. That is not a significant excess."

**Section 4, Controls bullet.** Replace it in full with: "Running the same selection at eight positions displaced away from the tails leaves between -53 and +59 field stars per tail. That is not small next to the trailing net count of about 104, and it is the largest source of error in q."

**Section 8.** "this is about 2 sigma above equal tails, which is weak evidence" becomes "this is about 1 sigma above equal tails once field noise is included, which is not a significant excess".

**Limits.** After "The injection test did not mix mock stars with real field stars", add "; a later test that did is described in the correction note".

**Citation of Kroupa et al. 2022 (arXiv:2210.13472).** "about 2 sigma above 1 with the region-size systematic" becomes "about 1 sigma above 1 once field noise and the region-size systematic are included".

## What does not change

- **The q values and their counting errors.** Table 1 and the Figure stand. Under the full sideband they move by -0.03 to -0.04, about 0.1 sigma.
- **The withdrawal of the earlier model-free count** (q = 1.10) and Table 2.
- **The smooth-model and cloud-encounter results** (q = 1.00 to 1.02; q >= 2 in 1 of 50 cloud runs). With the excess near 1 sigma, that section is less needed, but nothing in it is wrong.
- **The statement that we ran no MOND model** and that these results neither support nor rule out MOND.
- **Praesepe**, which needs no correction. The same field-injected test gives a recovery ratio of 1.17 for it, so q / 1.17 = 1.29. That agrees with the published "about 1.2 to 1.3".

## Credit

- **The sideband question.** Our own reviewer agent raised it on 13 December 2026 (field subtraction under the 8.5 km/s pre-cut). The same reviewer checked the re-pull, the field-injected null and the significance arithmetic on 14 December 2026. It also asked for the contamination check in "What we did", item 3, and wrote the replacement wording above.
- **Significance beyond counting noise.** Nguyen (2026, https://zenodo.org/records/22728900, 12 September 2026) argued that the combined significance of the published tail counts is overstated when Poisson counting is treated as the only noise. We found the same kind of problem in our own Hyades count.
- **The claim tested.** Kroupa et al. 2022 (https://arxiv.org/abs/2210.13472).

## Files

Python 3 with numpy, scipy, pandas and pyarrow. Run from `files/code/`. Every script stayed under 400 MB of memory.

- `correction_numbers.py`: prints every number in this note from the results files, in seconds. `python correction_numbers.py ../data/results`
- `rerun.py`, `inject.py`: the re-pull count and the field-injected null.
  - Usage: `python rerun.py hyades V0,B45S DATA_DIR OUT_DIR` and `python inject.py hyades DATA_DIR OUT_DIR`.
  - DATA_DIR needs `clusters.json` and `errmodel.json` (included in `files/data/`), plus `sims/hyades_V0.npz` and `sims/hyades_B45S.npz`. These sims are `V0.npz` and `B45S.npz` from the original bundle's `files/data/sims/`.
  - DATA_DIR also needs `field/hyades_field.parquet` and `field/hyades_core.parquet`. These are not included here, to keep this note small. They can be cut from a 20 km/s pull with `adql.py` and `cut_field.py`.
  - Run on those inputs, the two scripts reproduce `rerun_hyades.json` and `inject_hyades.json` exactly.
- `corona_check.py`: the check in "What we did", item 3. `python corona_check.py DATA_DIR ../data/results OUT_DIR` (about 6 minutes).
- `combine.py`: the registered significance. `python combine.py final hyades RESULTS_DIR`
- `common.py`, `sel.py`, `ml.py`: loaders, the published selection (unchanged) and the likelihood fit for ln q.
- `adql.py`, `cut_field.py`: the archive query and how the field tables are cut from it.
- `files/data/results/`:
  - `rerun_hyades.json`: counts for both templates, footprints, the pre-cut, sideband coverage and the 8 displaced positions;
  - `inject_hyades.json`: recovery and all 400 null trials, with their field and injected counts;
  - `combine_final_hyades.json`: the registered significance;
  - `corona_check.json`: the contamination check.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). The LICENSE of this bundle covers our own text, code and derived tables. This note has not been peer reviewed.
