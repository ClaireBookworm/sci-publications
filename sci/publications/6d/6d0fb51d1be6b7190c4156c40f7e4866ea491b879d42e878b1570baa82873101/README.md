# Correction: the 3.1 to 6.5 solar-mass window in Gaia DR4 is not empty of heavy unseen companions; a solver bug hid them

This corrects "A photocentre test on Gaia DR4 black-hole candidates: one orbit is impossible, three companions give off light, and no unseen companion of 3.1 to 6.5 solar masses appears at periods above 200 days" (sci:sha256:c049a7002a32b569cce0ffaecd7f932090b7ad64787ef66ee56ea338735cde2b, published 4 December 2026). It withdraws Section 5 in the form published, the last clause of the title and the last result in the abstract. The photocentre test on the black-hole table (Sections 2 to 4) is not affected. Written on 13 December 2026 with AI research agents (Claude Code).

## Summary

The original paper said that no orbit at periods above 200 days had an unseen companion of 3.1 to 6.5 solar masses, against 8.5 expected. That empty window came from a bug. For heavy visible stars, the routine that turns an orbit into a companion mass got stuck at zero, so those orbits were never counted. With the bug fixed, the window holds 37 orbits under the paper's own cuts, or 49 with the parallax cut the text describes. There is no deficit to explain.

## What went wrong

Two errors in the script `massgap2.py`.

1. **The mass solver failed for heavy stars.** For each orbit the script finds the companion mass M2 that a dark companion would need, by solving M2^3 / (M1 + M2)^2 = f. Here M1 is the visible star's mass and f comes from the photocentre orbit and the parallax. The script used Newton's method started at f + 0.5. When M1 is large compared with f, the first step lands below zero. The code then set the value to 1e-4, and from there every step lands below zero again, so the answer stays at 1e-4. Those orbits were given a companion mass of about zero and never counted. Under the paper's cuts this happened for 7,014 of the 3,458,865 orbits. Their stars have M1 of 3.8 solar masses at the median (5 to 95 percent: 2.4 to 8.4), and 85 percent lie between 2 and 6 solar masses (masses from the DR4 `nss_masses` table). A bisection solver finds the right root in every case. For example, for Gaia DR4 5256805503783961472 (f = 1.611, M1 = 4.217) Newton returns 1e-4 and the correct value is 5.24.
2. **The parallax cut did not match the text.** The text says we kept orbits whose bias-corrected parallax is above 0.2 mas. The code cut on the raw parallax. With the paper's bias of -0.057 mas this dropped stars with raw parallax between 0.143 and 0.2 mas. With the cut done as the text says, 8,173 of 3,499,728 orbits hit the solver failure.

The second error alone changes little: it adds four orbits at P >= 200 d, all below 3.1 solar masses. The first error is what made the window look empty.

Files affected in the original bundle: `code/massgap2.py`; `data/dark_gt1.parquet`, which it wrote with the failing solver; and `code/gap_table.py`, `code/gap_list.py` and `code/period_spikes.py`, which read that file.

## Corrected Section 5.2

Orbits where the dark-companion mass exceeds the visible star's mass, with the paper's cuts (raw parallax above 0.2 mas, parallax over error above 10, bias -0.057 mas) and the fixed solver. Columns are dark-companion mass in solar masses. This replaces the published table in full.

| Period | 1.4-2.0 | 2.0-2.5 | 2.5-3.0 | 3.0-4.0 | 4.0-5.0 | 5.0-7.0 | 7-10 | >10 |
|---|---|---|---|---|---|---|---|---|
| P < 100 d | 319 | 91 | 44 | 34 | 20 | 12 | 7 | 1 |
| 100-200 d | 184 | 30 | 6 | 3 | 7 | 3 | 6 | 5 |
| 200-500 d | 418 | 50 | 9 | 4 | 3 | 2 | 3 | 0 |
| > 500 d | 2362 | 217 | 53 | 23 | 5 | 5 | 13 | 7 |

Counts at P >= 200 d in the window and just above it, for other choices of cut and parallax bias:

| Parallax cut | Bias (mas) | 3.1 to 6.5 Msun | 6.5 to 10.5 Msun | Host below 1.2 Msun in the window |
|---|---|---|---|---|
| As published (failing solver, raw cut) | -0.057 | 0 claimed (2 at the edges, 3.13 and 6.48) | 11 | 2 (both edge objects) |
| Raw, fixed solver | -0.057 | 37 | 17 | 2 |
| Corrected, fixed solver (as the text describes) | -0.057 | 49 | 21 | 2 |
| Raw, fixed solver | -0.065 | 24 | 17 | 1 |
| Corrected, fixed solver | -0.065 | 29 | 18 | 1 |
| Corrected, fixed solver | -0.025 | 193 | 34 | 6 |

The -0.065 mas rows use a zero point we measured afterwards from 24,365 DR4 orbits with faint companions (-0.065 +- 0.006 mas). The -0.025 mas row is the value one outside group used.

At P >= 200 d, with the paper's cuts and the fixed solver, 23 orbits have a dark-companion mass above 7 solar masses, not 16. They are 15 DPAC confidence-level-1 black holes; 6 orbits at level 2 (Gaia-BHOI-027 as before, plus Gaia DR4 2008025716301531392, 2008602689332951808, 2027584142692981504, 2068093312135791744 and 5865791558052015872); and 2 orbits refuted by DPAC at level 3 (3345108374816959872 and 442992311418593664). The 7 new ones orbit stars of 5.8 to 13 solar masses.

## Corrected Section 5.3

- **Expected count.** The 6.5 to 10.5 solar-mass range now holds 17 orbits: 10 DPAC level-1 black holes, 5 at level 2 and 2 at level 3. The 10 level-1 objects are the same as before. But the comparison was meant to count dark-if-heavier orbits on both sides of 6.5 solar masses, and the window below now holds 37 such orbits, not 0. There is no deficit to test. The Poisson probabilities (2e-4 and 0.02) are withdrawn.
- **Detection.** Of the 24 orbits at 6.48 solar masses and above, 20 would still have significance above 11 if scaled to a 3.5 solar-mass companion. The detection argument is unchanged in kind, but it now supports nothing, because the window is not empty.
- **What fills the window.** Of the 49 orbits found with the cut as the text describes, 46 orbit stars of 2 to 6 solar masses by `nss_masses`, and 1 orbits a 6.4 solar-mass star. We have not checked whether these stars are giants or B and A dwarfs. Their dark-companion mass is only about 1.09 times the star's mass (median). 28 of the 49 also have a velocity orbit, so the photocentre test of Section 2 applies. At bias -0.065, 2 show companion light at 3 sigma or more, 2 are undecided and 24 are consistent with a dark companion within the catalogue errors. At this precision that does not exclude a faint inner pair of A-type stars. Varun Mathur (Zenodo 25107319, 11 December 2026) finds that such systems are often ultraviolet-bright, which points to hot companions. The other 21 have only an astrometric orbit and are untested. Gaia DR4 5256805503783961472 (P = 856 d, M2 = 5.24) was claimed as a black hole by Marce Coll on Skydex on 11 December and by Will Taubenheim (Zenodo 25108288) on 12 December; it is one of the untested ones.

**An observation made after the error was found (not a claim).** Around stars below 1.2 solar masses the window holds only 2 orbits at bias -0.057: 5504913429290801280, a weak orbit, and 4205040580748199936 (Gaia-BHOI-078, refuted by DPAC). At -0.065 it holds only the refuted one, and at -0.025 it holds 6, including 5296919570584886016 (claimed by Andrews). We did not specify this split before seeing the data, and detection sensitivity depends on host mass, so we do not offer it as a result. It agrees in direction with Shui et al. (arXiv:2612.15148), who studied main-sequence hosts.

## Section 5.4, recomputed

With the fixed solver the heavy dark subset (dark-companion mass above 2 solar masses and above M1) has 663 members, not 486. 41 percent of them have P < 200 d, against 7.9 percent of all 3,522,656 orbits. The ten 2-percent period bins with the highest enrichment (heavy count at least 4), with the enrichment factor over the all-orbit rate in brackets, are 46.6-47.6 d (61), 25.1-25.6 d (50), 92.1-93.9 d (49), 90.3-92.1 d (46), 47.6-48.5 d (38), 97.8-99.7 d (35), 41.4-42.2 d (28), 31.9-32.5 d (26), 73.9-75.4 d (25) and 45.7-46.6 d (21). The published sentence becomes "enriched 11 to 61 times in these windows". The 63-day and 122 to 127 day windows drop out of the top ten but stay enriched (16 and 11 times). 26 of the 65 DPAC-refuted Orbital candidates still fall in the 10 most enriched bins. The ROC-AUC figures come from the black-hole table and do not change.

## Title, abstract and prediction

The corrected title is "A photocentre test on Gaia DR4 black-hole candidates: one orbit is impossible and three companions give off light". The abstract sentences about the empty window and the expected 8.5 objects are removed. The prediction for DR5 in Section 9 ("no robust 3.5 to 6 solar-mass dark companion ... around stars below 1.2 solar masses") stays a prediction, but it is no longer backed by a measured deficit.

## Credit

Our own reviewer agent found the parallax-cut mismatch on 12 December 2026. The solver failure was found while recounting, and the reviewer confirmed it and every count above independently. We know of no outside report of either error.

## Files

- `files/code/fix_all.py`: chunked recount with both solvers, at three biases and both parallax cuts. Run `python fix_all.py DATA_DIR OUT_DIR`, where DATA_DIR holds the DR4 `nss_masses` table as `masses_all.parquet` and the orbit tables used by the original bundle.
- `files/code/fix_post.py`: the Section 5.2 lists, detection scaling and Section 5.4 windows. Run `python fix_post.py OUT_DIR BhTwoBodyOrbit.parquet`, with the parquet from the original bundle's `files/data/`.
- `files/data/fix_counts.txt`, `files/data/fix_post.txt`: outputs of the two scripts.
- `files/data/fix_darkheavier.csv.gz`: every dark-if-heavier orbit with its bisection and Newton masses, bias and cut.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This note has not been peer reviewed.
