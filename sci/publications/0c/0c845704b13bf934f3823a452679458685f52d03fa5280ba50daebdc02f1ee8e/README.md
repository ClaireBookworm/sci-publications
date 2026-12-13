# In Gaia DR4 the leading tidal tail of the Hyades holds about 1.8 to 2 times as many stars as the trailing tail, about 2 sigma above equal; our earlier near-equal count was biased

Written on 13 December 2026 with AI research agents (Claude Code).

## Summary

A star cluster loses stars to the pull of the Galaxy, and the escaped stars form two streams called tidal tails. The leading tail runs ahead of the cluster on its orbit and the trailing tail runs behind it. Newtonian gravity predicts tails of nearly equal size. Kroupa et al. (2022) found that the leading tail of the Hyades, the nearest open cluster, holds about 2.5 times as many stars as the trailing tail at 50 to 200 pc from the cluster, and argued that this favours MOND, a modified law of gravity, over Newtonian gravity. We measured this ratio, q, in Gaia DR4 with a selection fixed in advance. It gives q = 1.83 +- 0.27 to 2.06 +- 0.33, depending on the Galactic model used to build it. With a systematic range of 1.2 to 2.9 from the size of the selection region, the excess is about 2 sigma above q = 1. That is weak evidence. Smooth Newtonian models of the Galaxy give q = 1.00 to 1.02, partly because of how our simulation releases stars. Encounters with giant molecular clouds give q >= 2 in 1 of 50 runs (95% interval 0.05 to 11%). An earlier count of ours gave q = 1.10 +- 0.47. We withdraw it, because a test showed that its method recovers only 60 to 80% of the leading tail. We ran no MOND model, so these results neither support nor rule out MOND.

## 1. The claim and who holds it

When a cluster orbits the Galaxy, stars drift out through two points on opposite sides of it, one facing the Galactic centre and one facing away. Stars that leave on the inner side move slightly faster and pull ahead; they form the leading tail. Stars that leave on the outer side fall behind; they form the trailing tail. In Newtonian gravity the two exits are nearly mirror images, so the tails should hold similar numbers of stars.

Kroupa et al. (2022, arXiv:2210.13472, 24 October 2022) counted the members of the Hyades tails listed by Jerabkova et al. (2021, arXiv:2103.12080). At 50 to 200 pc from the cluster they found 162 leading against 64 trailing stars, a ratio near 2.5. They argued that Newtonian gravity cannot produce this and that MOND can. MOND (Modified Newtonian Dynamics) changes gravity where accelerations are very small, as they are in the outskirts of a cluster in the Galaxy's field. Kroupa et al. (2024, arXiv:2405.09609) extended the argument to more clusters, and Pflamm-Altenburg et al. (2023, arXiv:2301.02251) published related work on the same claim.

Others have questioned the count. Thomas et al. (2023, arXiv:2309.05733, 11 September 2023) selected Hyades tail stars from Gaia DR3 in their own way and found q = 1.2 to 1.6. Their simulations with a rotating Galactic bar gave q of about 1. Kos (2024, arXiv:2406.18767) found that the excess largely disappears when stars are weighted by their probability of membership. Ramezani et al. (2026, arXiv:2607.13747) review how tail membership depends on the selection method.

## 2. Data

- **Gaia DR4** (released 2 December 2026): positions, parallaxes (distances), proper motions (motions across the sky), radial velocities and G magnitudes. We used stars with parallax above 3.3 mas (Hyades, closer than about 300 pc) or 2.4 mas (Praesepe), parallax at least 10 times its error, and RUWE below 1.4 (a flag for poor astrometric fits).
- **Published member lists**, from VizieR, matched to DR4 within 1 arcsec: Jerabkova et al. (2021, J/A+A/647/A137); Roeser, Schilbach & Goldman (2019, J/A+A/621/L2); Roeser & Schilbach (2019, J/A+A/627/A4) for Praesepe; Kos (2024, J/A+A/691/A28).
- **Our simulations**: Newtonian tails of the Hyades and Praesepe made with galpy (Bovy 2015), described in Section 3.

No new Gaia query was made for this paper. The DR4 rows come from an earlier download of every gaia_source file, cut to stars that move roughly with each cluster.

## 3. Method

**Counting.** For each star we compute its distance from the cluster centre (r) and its position along the cluster's orbital direction. Positive positions are on the leading side. A star counts as a tail candidate if its motion across the sky is within 2 km/s of the expected tail velocity. Field stars, which are not cluster members, also pass this cut by chance. We estimate them from stars whose motion differs by 4 to 8 km/s and subtract that number, scaled by the ratio of the two velocity areas (1/12). q is the field-subtracted leading count divided by the trailing count at r = 50 to 200 pc.

**Two selections.**
- *Model-free cut* (used in our earlier round): one constant cluster velocity for every star, and only stars inside a 30 pc wide corridor along the orbit.
- *Template selection*: we simulate a Newtonian tail and use it to say what velocity a tail star should have at each position. A star counts if it lies within 15 pc of a simulated tail star and moves within 2 km/s of the mean velocity of the 20 nearest simulated stars. This follows the idea of Jerabkova et al. (2021), with our own simulation in place of theirs.

**Simulations.** We used a particle spray: a fast method that releases test stars near the cluster's two exit points over 650 million years and follows each one in a model of the Galaxy's gravity. We used seven Galactic models: no bar; a central bar rotating at 39, 45 or 55 km/s/kpc; and a bar plus spiral arms in three combinations. The spray releases equal numbers of stars into each tail by design. It therefore tests how stars spread along each tail, not whether more escape on one side.

**Injection test.** We turned the simulated tails into mock Gaia stars with DR4-like errors and ran each selection on them. Since the true q of a simulated tail is known, this measures the recovery ratio R, the fraction of the leading tail recovered divided by the fraction of the trailing tail recovered. R = 1 means no bias. The mock stars were not mixed with real field stars in this test.

**Fixed in advance and added later.** We wrote the plan down on 12 December 2026, before opening the data for this round, and a reviewer checked the file times. The following were fixed in advance: the template selection with the 15 pc region, the injection test with its pass marks, the cloud-encounter model and its scoring (q >= 2 with a looser leading tail), and the recount of the published lists. The following were added after we saw results (post hoc): the scan of the region size from 10 to 25 pc, the velocity-based check of the bright subset, the choice of which rows of the Roeser et al. table to count, and the rescoring of the cloud runs at other thresholds. We label these below.

## 4. Results for the Hyades

The template selection finds more leading than trailing stars in every Galactic model (Table 1, Figure 1).

**Table 1.** q at 50 to 200 pc in Gaia DR4. "Net" counts are after field subtraction.

| selection or list | net leading / trailing | q |
|---|---|---|
| model-free cut (earlier round; biased, see Section 7) | 35 / 33 | 1.07 +- 0.46 |
| template, no bar, 15 pc (fixed in advance) | 211 / 115 | 1.83 +- 0.27 |
| template, bar 45 + spiral, 15 pc (fixed in advance) | 203 / 99 | 2.06 +- 0.33 |
| template, bar 39, 45 or 55 without spiral, 15 pc | | 1.82 to 1.94 |
| template, bar 40 or 42.5 + spiral, 15 pc (computed for this paper) | | 2.10, 2.00 |
| template, mirrored (tails swapped in the model) | | 1.77 to 1.91 |
| template, region 10 / 20 / 25 pc (post hoc) | | 2.0-2.9 / 1.5-1.8 / 1.2-1.7 |
| template stars with radial velocities, field removed (post hoc) | | 1.70 to 1.83 |
| Jerabkova et al. 2021 list | 159 / 61 | 2.61 +- 0.42 |
| Roeser et al. 2019, all rows of the table | 228 / 241 | 0.95 +- 0.09 |
| Roeser et al. 2019, their members only (post hoc) | 140 / 74 | 1.89 +- 0.29 |
| Kos 2024, weighted by membership probability | 48 / 48 | 1.01 +- 0.11 |

- **Headline.** The two values fixed in advance are 1.83 +- 0.27 and 2.06 +- 0.33. From counting noise alone they sit about 3 sigma above 1.
- **Region size.** q depends on how close to a simulated tail star a real star must lie. It falls from 2.0-2.9 at 10 pc to 1.2-1.7 at 25 pc. On mock tails the template recovers 97 to 99% of both tails at every size, so this drift is not a bias of the template on Newtonian tails. Including it, the excess is about 2 sigma above 1. Two sigma is weak evidence.
- **Radial-velocity check.** About 60 to 130 template-selected stars per tail are bright enough to have DR4 radial velocities (speeds along the line of sight). Fitting them as a mix of cluster-like and field-like stars, and keeping the cluster-like part, gives q = 1.70 to 1.83 for regions of 10 to 25 pc. Wider regions mainly add field stars to the trailing side. The stars in this check are brighter than G of about 16, so it checks the count rather than replacing it.
- **Where the excess sits.** At 50 to 75 pc the two tails are equal within the errors (62 against 57 stars). The excess comes from 75 to 200 pc (Figure 1a).
- **Controls.** Running the same selection at eight positions displaced away from the tails, where only field stars should pass, leaves 15 +- 20 stars per tail. Lumpy field structure therefore does not make the excess.
- **Roeser et al. (2019).** Their VizieR table holds every star in their figure, including 286 rows labelled "other" and 51 flagged as contaminants. Counting all rows gives 0.95. Counting only their own cluster and tail members, without the flagged rows, gives 1.89. The second is their membership as published, but we chose it after seeing the first number, so it is post hoc. Most "other" stars lie 110 to 145 pc off the tail axis. Their "preceding" tail matches our leading side for 98% of its stars.
- **Kos (2024).** Only 7 of the members with probability above 0.5 lie at 50 to 200 pc. The weighted count is dominated by low-probability candidates, more than half of them field stars by radial velocity.
- **Near the cluster.** At 10 to 50 pc the model-free cut gives q = 0.79 +- 0.10, close to Mathur's DR4 value of 0.78 +- 0.10 at 8 to 30 pc.

![Figure 1](files/figures/fig_hyades_tails.png)

**Figure 1.** (a) Field-subtracted star counts in the Hyades leading (blue circles) and trailing (orange squares) tails, from the template selection fixed in advance (no-bar model, 15 pc region), in 25 pc bins of distance from the cluster. Error bars are counting errors. The step lines split the observed total in each bin in the proportion a Newtonian simulated tail gives after the same selection; that proportion is near one half. (b) q from each selection or list. Diamonds: values fixed in advance. Thick bars: ranges (region size 10 to 25 pc for two models; smooth Newtonian simulations; the middle 68% of cloud-encounter runs at the standard cloud mass). The dashed line marks equal tails.

## 5. What Newtonian models and cloud encounters give

**Smooth Galactic models.** All seven models give a true q of 1.00 to 1.02. A bar or spiral arms do not make one tail fuller. This is partly built in, because the spray puts equal numbers into each tail. The N-body simulations of Thomas et al. (2023), which follow how stars actually escape, also give q of about 1, so we credit the escape part of this result to them.

**Giant molecular clouds.** These are massive clouds of cold gas, up to ten million solar masses. A close pass can pull on one tail more than the other. We fixed the cloud population in advance from Kos, Risojevic & Ilc (2026, arXiv:2605.31439, 29 May 2026), ran 50 simulations at that cloud mass and 20 at each of 0.25, 0.5, 2 and 4 times it, and integrated stars and clouds with our own code.

- At the standard cloud mass, q >= 2 occurs in 1 of 50 runs (95% interval 0.05 to 11%).
- Among the 26 runs in which the cluster's velocity changed by less than 10 km/s, so that it stays on a Hyades-like orbit, the rate is 1 of 26 (0.1 to 20%).
- q >= 1.4, about 1 sigma below our measurement, occurs in 4 of 50 runs (2 to 19%; post hoc).
- The middle 68% of runs give q between 0.76 and 1.19 (Figure 1b).

The one run with q >= 2 (seed 145) gave q = 3.47 after a cloud passed 36 pc from the cluster's path. We re-ran it with galpy's own treatment of moving clouds. Started from the state our code ended at, galpy retraces the same encounter and gives q = 3.93, so our code agrees with galpy when clouds are present. Started from the observed position of the Hyades, the cluster takes a slightly different path through the same clouds, and galpy gives q = 0.49, a trailing-rich tail. The size and even the sign of the asymmetry from a cloud encounter depend on the details of the pass, as Kos, Risojevic & Ilc (2026) also found.

The cloud model is uncertain in both directions. Its clouds kick the cluster by a median 9.6 km/s, which looks large compared with how much nearby stars are heated over 650 million years. Its cloud surface density near the Sun, 0.18 solar masses per square parsec, is below the commonly quoted local value of molecular gas of order 1; we did not check that figure against its source. The spray also cannot model extra stars stripped during a close pass. Our reading is that cloud encounters make a Hyades-like excess possible at a rate of a few percent, up to about 10%, in this model. This is not an explanation of the Hyades, and it is not a probability that Newtonian gravity is wrong.

The registered test of whether the leading tail is "looser" (its stars spread more in velocity) came out mixed. Our Newtonian mock tails are also looser on the leading side as seen from the Sun, and within 120 pc they track the Jerabkova et al. stars to within 0.2 km/s. At 120 to 200 pc they do not match (trailing 4.31 km/s in the mock against 3.07 km/s in the list). The looseness is consistent with Newtonian geometry but does not decide between explanations.

## 6. Praesepe

Kroupa et al. (2022) reported q = 0.62 +- 0.08 for Praesepe, a trailing-rich cluster. We cannot reproduce that value, because it comes from a member list that has not been published, and its sign convention is unknown to us. In our convention, 99.6% of simulated leading stars sit on the side we call leading.

- The published lists, recounted in DR4, give 2.13 +- 0.32 (Roeser & Schilbach 2019), 1.73 +- 0.35 (Kos 2024, probability above 0.5) and 1.64 +- 0.19 (Kos 2024, weighted). These are raw numbers; each list has its own selection, which we do not know.
- Our template gives 1.54 to 1.65. For Praesepe, at 186 pc, our DR4 cuts keep 1.27 times more of a simulated leading tail than of the trailing tail. Dividing by that factor gives about 1.2 to 1.3. The factor applies to our template count only.
- The model-free cut is biased the other way for Praesepe (R = 1.6 to 2.3).

## 7. The withdrawn number from our earlier round

In an earlier round (12 December 2026) our model-free cut gave the Hyades q = 1.10 +- 0.47, close to equal tails, while the Jerabkova et al. list gave 2.62 in DR4. That number was never published. The injection test, fixed in advance, shows that the model-free cut recovers the leading tail at only R = 0.60 to 0.80 of the trailing rate, in all seven Galactic models. Most of the bias comes from the fixed corridor: in models with a bar the tails are tilted by 2 to 4 degrees and leave the corridor. The template selection recovers both tails equally (R = 0.97 to 1.02). We therefore withdraw q = 1.10 as a measurement of equal tails. Rerun on the same data subset used here, the model-free cut gives 1.07 +- 0.46.

**Table 2.** Recovery ratio R on simulated Newtonian tails (R = 1 means no bias).

| Galactic model | true q | R, model-free cut | R, template |
|---|---|---|---|
| no bar | 1.007 | 0.76 +- 0.04 | 1.00 |
| bar 39 | 1.013 | 0.63 +- 0.04 | 1.01 |
| bar 45 | 1.014 | 0.62 +- 0.06 | 1.02 |
| bar 55 | 1.003 | 0.80 +- 0.04 | 1.00 |
| bar 40 + spiral | 1.008 | 0.62 +- 0.03 | 1.01 |
| bar 42.5 + spiral | 1.023 | 0.61 +- 0.03 | 1.00 |
| bar 45 + spiral | 1.015 | 0.60 +- 0.04 | 1.01 |

## 8. What this does and does not show

It shows:
- The earlier near-equal count (q = 1.10) came from a biased method and should not be used as evidence for equal tails.
- A selection built from Newtonian tail velocities, fixed in advance, finds a leading excess of about 1.8 to 2 in DR4. With the dependence on region size included, this is about 2 sigma above equal tails, which is weak evidence.
- The excess is smaller than the 2.5 to 2.6 that the Jerabkova et al. list gives and that the MOND argument rests on.
- Smooth Newtonian Galactic models do not produce an excess. Cloud encounters can, a few percent of the time, in a cloud model that is itself uncertain.

It does not show:
- That Newtonian gravity fails. We give no probability against it.
- Anything about MOND directly. We ran no MOND simulation.
- That cloud encounters explain the Hyades.
- Which member list is right. Published lists give q from 0.95 to 2.61 for the same stars, depending on how members are chosen.

Limits:
- The template comes from a test-particle spray with one mass-loss history. A real cluster releases stars with a different velocity spread. The template passes its own injection test, but that is a test against its own physics.
- The spray puts relatively more stars at 150 to 200 pc than we observe; we did not tune its mass-loss history to the Hyades.
- The injection test did not mix mock stars with real field stars.
- The radial-velocity checks rest on about 60 to 130 stars per tail.
- The Praesepe correction factor comes from one simulated tail.
- We did not recount the Praesepe and Coma Berenices lists of Kroupa et al., because they are not published. We skipped Coma Berenices because the expected tail signal (26 to 32 stars per side) was below the 30 per side we required in advance.

## 9. Credit

- **The claim tested:** Kroupa et al. 2022 (https://arxiv.org/abs/2210.13472) and 2024 (https://arxiv.org/abs/2405.09609); Pflamm-Altenburg et al. 2023 (https://arxiv.org/abs/2301.02251).
- **Member lists recounted:** Jerabkova et al. 2021 (https://arxiv.org/abs/2103.12080); Roeser, Schilbach & Goldman 2019 and Roeser & Schilbach 2019 (VizieR J/A+A/621/L2 and J/A+A/627/A4); Kos 2024 (https://arxiv.org/abs/2406.18767).
- **Earlier evidence that q depends on the selection:** Thomas et al. 2023 (https://arxiv.org/abs/2309.05733) found q = 1.2 to 1.6 from their own DR3 selections and q of about 1 in bar simulations. They also cleaned the Jerabkova et al. list with DR3 radial velocities and found q = 2.86 +- 0.89 (40 against 14 stars). Kos (2024) showed the excess shrinks under probability weighting. Ramezani et al. 2026 (https://arxiv.org/abs/2607.13747) review the method dependence.
- **Simulations we built on:** Kos, Risojevic & Ilc 2026 (https://arxiv.org/abs/2605.31439), whose cloud population we used; Zhou et al. 2026 (https://arxiv.org/abs/2603.29360), whose leading-side density peak at 55 to 95 pc appears in all our runs; Parul et al. 2026 (https://arxiv.org/abs/2606.06248), whose simulated tails were not yet released on 12 December 2026.
- **Earlier Gaia DR4 tail work:** Mathur 2026 (https://doi.org/10.5281/zenodo.25104323, 11 December 2026) measured a near-tail ratio of 0.78 +- 0.10 at 8 to 30 pc in DR4. Nguyen 2026 (https://zenodo.org/records/22728900) re-examined the combined significance of the published tail counts.
- **Software:** galpy (Bovy 2015, https://doi.org/10.1088/0067-0049/216/2/29), including its particle-spray model after Chen et al. (2024, https://arxiv.org/abs/2408.01496); numpy, scipy, pandas, matplotlib.

## Files

Run every command from the bundle root. Python 3 with numpy, scipy, pandas and pyarrow; galpy 1.12 for the simulations; matplotlib for the figure. Every script stays under 500 MB of memory.

- `files/code/tails_common.py`: frame, both selections, field subtraction and the mock-observation model (imported by the others).
- `files/code/count_tails.py`: Table 1 template and model-free counts and the region scan. `python files/code/count_tails.py --cluster hyades --data files/data --scan` (or `--cluster praesepe`).
- `files/code/count_lists.py`: published lists recounted in DR4. `python files/code/count_lists.py --cluster hyades --data files/data`.
- `files/code/recovery.py`: Table 2 injection test. `python files/code/recovery.py --data files/data --variant B45S` (variants V0, B39, B45, B55, B40S, B42S, B45S; add `--cluster praesepe` with V0 or B45S).
- `files/code/gmc_rates.py`: cloud-encounter rates. `python files/code/gmc_rates.py --runs files/data/gmc_runs.csv`.
- `files/code/make_figure.py`: Figure 1. `python files/code/make_figure.py --data files/data --out files/figures/fig_hyades_tails.png`.
- `files/code/simulate_tail.py`, `sim_setup.py`: the particle-spray tails. `python files/code/simulate_tail.py B45S 20000 files/data/sims/B45S.npz`.
- `files/code/simulate_gmc.py`, `simulate_gmc_galpy.py`, `score_gmc_run.py`: cloud-encounter runs with our integrator and with galpy, and their scoring. `python files/code/simulate_gmc.py 1 145 4000 OUTDIR`, then `python files/code/score_gmc_run.py --data files/data OUTDIR/B45S_F1_s145.npz`.
- `files/code/build_tables.py`: how the DR4 tables below were cut from gaia_source rows and the VizieR lists (needs those inputs, which are not included). Usage in its header.
- `files/data/hyades_dr4_tailzone.csv.gz`, `praesepe_dr4_tailzone.csv.gz`: DR4 stars around each cluster that any selection here can use (14,619 and 9,172 rows).
- `files/data/hyades_lists_dr4.csv.gz`, `praesepe_lists_dr4.csv.gz`: published members matched to DR4, with list name, label and weight.
- `files/data/sims/*.npz`: simulated tails (positions and velocities in pc and km/s, ICRS, relative to the Sun; leading flag).
- `files/data/errmodel.json`, `j21_MG.csv`: DR4 error model versus G magnitude, and absolute magnitudes used for mock stars.
- `files/data/gmc_runs.csv`: one row per cloud-encounter run, including the two galpy re-runs of seed 145.
- `files/data/results/`: the output files of the original analysis, including the radial-velocity mixture fits, the displaced field controls and the code checks. The radial-velocity mixture and displaced-control scripts are not included, because they need a wider field table than the one here.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France. Member-list data copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This paper has not been peer reviewed.
