# Tidal tails of five open clusters in Gaia DR4 show no consistent excess of leading-tail stars once field-star noise is measured, and the clusters disagree with each other

This follows our Hyades tail paper (sci:sha256:0c845704b13bf934f3823a452679458685f52d03fa5280ba50daebdc02f1ee8e) and its correction (sci:sha256:ce0abf8f192c134fbe310902d13fa068464607668dbb725d6a8e61404584ab91), and applies the same selection to more clusters. Written on 14 December 2026 with AI research agents (Claude Code).

## Summary

**The question.** A star cluster loses stars into two tidal tails. The leading tail runs ahead of the cluster on its orbit around the Galaxy, and the trailing tail runs behind it. Newtonian gravity predicts tails of similar size. Kroupa et al. (2022, 2024) reported that leading tails tend to be fuller, and argued that this favours MOND, a modified law of gravity.

**What we did.**
- We took the selection we had fixed for the Hyades and applied it, unchanged and before looking at the counts, to three more clusters from their sample: Coma Berenices, NGC 752 and COIN-Gaia 13.
- For each cluster we measured q, the ratio of leading to trailing tail stars at 50 to 200 pc from the cluster.
- We measured the noise in q directly. We planted mock tails with equal counts (q = 1) in the real Gaia star field at eight places around each cluster and ran the same selection.

**Results.**
- **The three blind clusters combined.** They give q = 1.12, with a 95% interval of 0.60 to 2.11. That interval holds both equal tails (q = 1) and the Hyades-level excess (q = 1.8).
- **The clusters disagree with each other** (Cochran p = 0.027):
  - COIN-Gaia 13 gives q = 2.1;
  - Coma Berenices gives 1.2;
  - NGC 752 gives 0.15 (below 0.44 at 95%), a strongly trailing-rich value. Kroupa et al. found 1.30 for NGC 752 from earlier member lists. We have not found the reason for the disagreement.
- **All five clusters.** Adding Praesepe and the Hyades, which we had measured before, gives q = 1.26 (0.85 to 1.89), about 1.1 sigma above 1.
- **Pooling overstates the evidence.** Counting the stars of all five clusters together, with only Poisson errors, gives q = 1.58 at "4.8 sigma". That number leaves out the noise from the star field and the scatter between clusters, a point Nguyen (2026) made first.
- **Newtonian simulations.** Our Newtonian simulations, with or without encounters with gas clouds, produce neither COIN-Gaia 13's 2.1 nor NGC 752's 0.15.
- **Our predictions.** Most of our registered predictions about which clusters could be measured were wrong.

**What this does not show.** We ran no MOND model, so these results do not refute MOND.

![Figure 1](files/figures/fig_clustertails.png)

**Figure 1.** The leading-to-trailing ratio q at 50 to 200 pc for each cluster, divided by the recovery ratio B measured with mock tails (Section 3). Points mark q and bars mark the registered 95% interval, which includes the field noise, the template and region-size spreads and an escape-noise term (Section 3). Blue: the three clusters tested blind. Grey: Praesepe and the Hyades, whose counts we had seen in our previous round. Black diamonds: the registered inverse-variance combinations. Dashed lines mark equal tails (q = 1) and the Hyades value (q = 1.8). The NGC 752 bar is the registered interval. Its likelihood interval from the counts alone is q < 0.44, with no useful lower limit.

## 1. The claim and who holds it

**How tails form.** When a cluster orbits the Galaxy, stars escape through two points on opposite sides of it:
- Stars that leave on the side facing the Galactic centre drift ahead and form the leading tail.
- Stars that leave on the far side fall behind and form the trailing tail.

In Newtonian gravity the two exits are near mirror images, so the tails should hold similar numbers of stars.

**The claim.** Kroupa et al. (2022, arXiv:2210.13472, 24 October 2022) found more leading than trailing stars in the tails of several nearby clusters. They argued that MOND, which changes gravity where accelerations are very small, produces this asymmetry and Newtonian gravity does not.
- Their Table 1, at 50 to 200 pc, gives:
  - Hyades: q = 2.53 +- 0.37;
  - Praesepe: 0.62 +- 0.08, a trailing-rich value;
  - Coma Berenices: 1.20 +- 0.15;
  - NGC 752: 1.30 +- 0.24, at 50 to 130 pc.
- Their MOND models predict that q swings between about 0.6 and 2.5 as a cluster moves along its orbit.
- Kroupa, Pflamm-Altenburg, Mazurenko, Wu, Thies, Jadhav and Jerabkova (2024, arXiv:2405.09609) combined published tail catalogues of four clusters and reported an 8 sigma departure from equal tails.
- Pflamm-Altenburg et al. (2023, arXiv:2301.02251) estimated how unlikely each cluster's asymmetry is under random (stochastic) Newtonian escape: 6.7 sigma for the Hyades, 1.7 for Praesepe, 2.4 for Coma Berenices and 1.6 for NGC 752.
- Pflamm-Altenburg (2024, arXiv:2411.13675) ran direct N-body models in MOND and found the leading arm tends to be fuller.

**Challenges.**
- Nguyen (2026, https://zenodo.org/records/22728900, 12 September 2026) argued that the combined significance treats individual stars, rather than clusters, as the unit of analysis, and is therefore overstated.
- Jadhav, Risbud, Kroupa & Wu (2025, arXiv:2508.15056) graded 122 published tail catalogues of 58 clusters. They found that many fail basic reliability tests, and that leading-rich catalogues outnumber trailing-rich ones only 38 to 31.
- Thomas et al. (2023, arXiv:2309.05733) found q of about 1 in Newtonian N-body models of the Hyades with a rotating Galactic bar.

**Our previous result.** In our previous round we measured the Hyades in Gaia DR4 with a selection fixed in advance and found q = 1.80 to 2.02. Once the noise of the star field is included, that excess is about 1 sigma above equal tails (see the correction). The open question was whether the same frozen method gives a consistent excess in the other clusters of Kroupa et al.'s sample.

## 2. Data

**Gaia DR4** (released 2 December 2026). We used the `gaiadr4.gaia_source` table from the ESA Gaia archive (TAP service), read-only, on 13 and 14 December 2026.
- **What each cluster's query kept:**
  - stars within 275 pc of the cluster centre;
  - motion across the sky within 20 km/s of the cluster's;
  - parallax at least 5 times its error.
- **Splitting.** The queries were split by source_id range, and a coverage check confirmed that no range was missed.
- **Rows returned:**

| cluster | distance (pc) | age (Myr) | rows returned |
|---|---|---|---|
| Hyades | 47 | 650 | 4,385,420 |
| Praesepe | 186 | 700 | 1,988,343 |
| Coma Berenices | 86 | 645 | 8,442,205 |
| NGC 752 | 447 | 1,170 | 667,276 |
| COIN-Gaia 13 | 519 | 186 | 788,105 |

**Cuts for the counts.** The counts use stars with parallax at least 10 times its error and RUWE below 1.4 (a flag for poor astrometric fits).

**Cluster inputs.** These were frozen before any star was counted.
- **Coma Berenices, NGC 752 and COIN-Gaia 13.** Centre, mean velocity and age come from Kos (2024, arXiv:2406.18767; VizieR J/A+A/691/A28).
- **Hyades and Praesepe.** These keep the values of our previous round.
- **Masses.** These set only the width of the simulated tail and the tidal radius:
  - Hyades 275 solar masses (Roeser et al. 2019);
  - Praesepe 480 (Roeser & Schilbach 2019);
  - Coma Berenices 110 (Tang et al. 2019);
  - NGC 752 380 (Boffin et al. 2022);
  - COIN-Gaia 13 300 (Bai et al. 2022, order of magnitude).

## 3. Method: fixed in advance and after the fact

**The plan.** We wrote it on 13 December 2026, 22:16 UTC, and amended it at 22:37 UTC, after a review and before any Gaia row was read. The amendment is the version used. Its timestamps and the order of work were checked by our reviewer from file and log times. The power gate below was written at 03:51:25 UTC, and the first blind count started at about 03:51:36 UTC.

**Selection (unchanged from the Hyades paper).**
1. **The template.** For each cluster we simulated a Newtonian tail with galpy's particle-spray model (Bovy 2015; Chen et al. 2024). We used two Galactic models: no bar (V0), and a bar at 45 km/s/kpc plus spiral arms (B45S).
2. **On-tail stars.** A star counts as a tail candidate if it lies within 15 pc of a simulated tail star, and its motion across the sky is within 2 km/s of the mean of the 20 nearest simulated stars.
3. **Field stars.** These are stars that are not cluster members but pass the cut by chance. They are estimated from stars that differ by 4 to 8 km/s (the "sideband"), scaled by the ratio of the two velocity areas.
4. **The ratio.** q is the leading count divided by the trailing count at 50 to 200 pc from the cluster.
5. **The fit.** ln q is fitted by maximum likelihood on the four counts (on and sideband, leading and trailing). This gives a 95% interval even when a count is small.

The V0 template at 15 pc is the registered value. B45S and the 10, 20 and 25 pc regions measure systematics.

**Mock tails at the real cluster: the recovery ratio B.**
- We planted simulated tails with equal leading and trailing counts at each cluster's real position, with DR4-like errors and magnitudes drawn from the cluster's own core stars.
- The number planted per tail was fixed in advance from Kroupa et al.'s counts (minimum 50).
- B is the fraction of the leading tail recovered divided by the fraction of the trailing tail recovered. B = 1 means no bias.

**Field-injected null.** We planted the same mock tails at eight positions 50 pc to the side and/or 40 pc above or below each cluster, with the real tail masked out. We then counted them together with the real field stars there.
- That gives 50 trials per position, 400 per cluster.
- The spread of ln q over these trials is the field noise.
- The field part of a trial is fixed by its position, so each null rests on only **eight independent patches of field**.

**Power gate (binding).** A blind cluster enters the main test only if all three conditions hold:
- both recovery fractions are at least 0.5;
- B is between 0.67 and 1.5;
- the predicted net trailing count is at least 15.

**Combination.**
- **Per-cluster value.** Each cluster contributes y = ln q - ln B.
- **Per-cluster uncertainty.** sigma^2 is the sum of:
  - the null spread of ln q;
  - a quarter of the squared template difference (V0 against B45S);
  - a quarter of the squared range over the 10 to 25 pc regions;
  - 0.20^2 for the randomness of escape itself.
- **Combined value.** The clusters are combined with an inverse-variance mean.
- **Verdict.** Its 95% interval gives the verdict:
  - "excess" if it excludes q = 1 only;
  - "Hyades-level excluded" if it excludes q = 1.8 only;
  - "both" if it excludes both;
  - "neither" if it excludes neither.
- **Consistency.** Cochran's Q tests whether the clusters agree.
- **Descriptive only.** Pooled-star counts, Stouffer's combination and the phase test are reported but cannot change the verdict.

**Two choices fixed after the Praesepe and Hyades nulls were seen, but before any blind count** (00:52 UTC on 14 December). These were not in the registered plan:
- (a) the null spread is the standard deviation of all 400 trials, not a robust width (the more conservative choice for the Hyades);
- (b) the median of the null is not subtracted from y. It is reported separately.

**POST HOC.** The following were added after the blind counts:
- the model-free cut (Section 5);
- the "calm" split of the cloud runs, and their q <= 0.5 rate (Section 6);
- the reading in Section 6 that cluster-specific effects dominate. That reading is interpretation, not a test.

## 4. Results: the blind test

**The gate.** All three blind clusters passed it.

| cluster | recovery, leading / trailing | B | predicted net trailing count | null ln q: median, spread |
|---|---|---|---|---|
| Coma Berenices | 0.92 / 0.91 | 1.02 | 111 | -0.19, 0.41 |
| NGC 752 | 0.80 / 0.93 | 0.87 | 47 | -0.20, 0.28 |
| COIN-Gaia 13 | 0.88 / 0.84 | 1.03 | 42 | +0.27, 0.42 |

B barely changed when we swapped which model made the mock tail and which built the template (1.02, 0.94 and 1.03). It also barely changed when we planted q = 2 instead of 1 (1.01, 0.85 and 1.02). The gated combined uncertainty was 0.24 in ln q, below the 0.35 limit, so the full verdict applies.

**Counts.** Table 1 gives the counts and the per-cluster values. The "null p" column is the fraction of the 400 null trials that give q at or above the real value.

**Table 1.** V0 template, 15 pc region, 50 to 200 pc. Praesepe and the Hyades are secondaries.

| cluster | net leading / trailing | q, likelihood 95% | B45S template | q at 10 / 15 / 20 / 25 pc | q / B | registered sigma of ln q | registered 95% of q / B | null p |
|---|---|---|---|---|---|---|---|---|
| Coma Berenices | 61 / 50 | 1.22 (0.70 to 2.23) | 1.65 | 1.62 / 1.22 / 1.26 / 1.01 | 1.20 | 0.54 | 0.42 to 3.44 | 0.14 |
| NGC 752 | 7 / 47 | 0.15 (q < 0.44) | 0.40 | 0.09 / 0.15 / 0.21 / 0.25 | 0.17 | 0.79 | 0.04 to 0.82 | 1.00 |
| COIN-Gaia 13 | 279 / 132 | 2.11 (1.69 to 2.72) | 2.15 | 2.01 / 2.11 / 2.20 / 2.10 | 2.05 | 0.47 | 0.82 to 5.13 | 0.077 |
| Praesepe | 187 / 123 | 1.51 (1.16 to 1.96) | 1.63 | 1.64 / 1.51 / 1.38 / 1.53 | 1.29 | 0.29 | 0.73 to 2.29 | 0.085 |
| Hyades | 187 / 104 | 1.80 (1.32 to 2.52) | 2.02 | 2.33 / 1.80 / 1.69 / 1.34 | 1.80 | 0.62 | 0.53 to 6.10 | 0.045 |

For NGC 752 the likelihood interval has no lower end inside our fitting range (q down to 0.05), so we give only the upper limit.

**Table 2.** Registered combinations.

| set | q | 95% interval | Z | Cochran p | verdict | without the 0.20 escape term |
|---|---|---|---|---|---|---|
| **blind three** | **1.12** | **0.60 to 2.11** | **0.35** | **0.027** | **neither; the clusters disagree** | 0.65 to 2.09, Z 0.51 |
| blind three + Praesepe | 1.21 | 0.79 to 1.85 | 0.89 | 0.06 | neither | 0.89 to 1.75, Z 1.28 |
| all five | 1.26 | 0.85 to 1.89 | 1.15 | 0.10 | neither | 0.93 to 1.78, Z 1.51 |

**What the combinations show.**
- **The verdict is "neither".** The blind interval excludes neither equal tails nor the Hyades-level 1.8. Even for all five clusters without the escape term, the interval reaches 1.78, so a typical q of 1.8 is only just not excluded.
- **The clusters disagree, and NGC 752 drives that.** Coma Berenices and COIN-Gaia 13 alone agree with each other (Cochran p = 0.46).
- **The final uncertainty is larger than the gate predicted** (0.32 against 0.24 in ln q). The real spreads over template and region size are much larger than in the mocks, above all for NGC 752.
- **Mirrored templates move no q by more than 0.2.** These are templates with the tails swapped in the model. They are descriptive.

**Pooled stars against clusters (descriptive).**
- **Pooled.** Adding up the net stars of all five clusters and using Poisson errors gives q = 1.58 +- 0.12, which reads as "4.8 sigma" above 1. For the blind three it gives 1.52 +- 0.17, "3.1 sigma".
- **Per cluster.** The same counts, combined per cluster with measured field noise and the scatter between clusters, give Z = 1.15 and 0.35.
- **Stouffer's method** on the per-cluster null p values gives Z = +0.82 for all five and -0.71 for the blind three.
- **Why the pooled number is too large.** It leaves out the noise of the field and the disagreement between clusters. This is the point Nguyen (2026) made about the published combined significance.

**NGC 752.** Our frozen DR4 selection finds no leading tail at 50 to 200 pc: a net 7 leading stars against 47 trailing.
- **How low it is:**
  - q = 0.15, with q < 0.44 at 95%;
  - 0.40 with the barred template, and 0.09 to 0.25 over the 10 to 25 pc regions;
  - below all 400 null trials;
  - 2.2 sigma below 1 on the registered uncertainty.
- **Disagreement with Kroupa et al.** At 50 to 130 pc it gives 0.15 with q < 0.39 at 95%, against Kroupa et al.'s 1.30 +- 0.24 from DR2/EDR3 member lists.
- **Why template placement matters here.** NGC 752 is old (1.2 Gyr), and only 16 to 18% of its simulated tail lies within 50 to 200 pc; most of it is farther out. Boffin et al. (2022) also found its tails much longer than earlier claimed. So the placement of the template matters more here than for the other clusters, as the spread between the V0 and B45S templates (0.15 against 0.40) shows.
- **What we cannot say.** We do not know why our value disagrees with the published lists. We have not cross-matched the published members with DR4. We do not claim that NGC 752 is physically trailing-rich, or that the published tail is made of field stars.

**COIN-Gaia 13.** Its excess (2.11) holds across all region sizes and both templates. Its null p is 0.077, and its registered interval includes 1.

**Coma Berenices.**
- Its value of 1.22 is close to Kroupa et al.'s 1.20.
- Its uncertainty is large. Three of its eight null positions hold 3 to 10 times more field stars than the others, because Coma is near the Sun and moves almost with it, so those positions dominate its null.

**Checks of the frozen inputs (descriptive).**
- For every cluster, the core stars move within 0.15 km/s of the frozen velocity across the sky.
- The core centres lie within 0.7 pc of the frozen centres.

## 5. Secondary results

**Praesepe.**
- **Its value.** q = 1.51, and 1.29 after dividing by its recovery ratio B = 1.17. The registered 95% interval is 0.73 to 2.29.
- **Against Kroupa et al.** That interval excludes their 0.62 at 95%. Their value comes from a member list that is not published, and we do not know its sign convention. In our convention 99.6% of simulated leading stars sit on the side we call leading.
- **What it leaves open.** The interval also includes 1, so Praesepe does not show a leading excess either.

**The Hyades.** The re-pull without the old velocity pre-cut leaves its q at 1.80 and 2.02. The field noise lowers the significance to about 1 sigma. Both are described in the correction (sci:sha256:ce0abf8f192c134fbe310902d13fa068464607668dbb725d6a8e61404584ab91).

**Near tail** (from the tidal radius to 50 pc; V0):

| cluster | q | 95% |
|---|---|---|
| Hyades | 0.81 | 0.67 to 1.00 |
| Praesepe | 1.06 | 0.86 to 1.28 |
| Coma Berenices | 1.85 | 1.35 to 2.59 |
| NGC 752 | 0.55 | 0.38 to 0.80 |
| COIN-Gaia 13 | 0.89 | 0.72 to 1.11 |

- **Against Kroupa et al.'s statement.** Kroupa et al. (2022) say that all five clusters have more leading than trailing stars within 50 pc. In our selection that holds only for Coma Berenices.
- **Agreement with Mathur.** The Hyades value agrees with Mathur's DR4 near-tail ratio of 0.78 +- 0.10 (2026, https://zenodo.org/records/25104323).

**Orbital phase** (registered; galpy orbits in V0). MOND predicts that q depends on where a cluster is on its orbit. We measured each cluster's distance from the Galactic centre relative to its closest approach (pericentre), and the time since that pericentre.

| cluster | R / R_peri | time since pericentre |
|---|---|---|
| Hyades | 1.15 | 44 Myr |
| Praesepe | 1.15 | 46 Myr |
| Coma Berenices | 1.01 | 156 Myr (orbit nearly circular) |
| NGC 752 | 1.10 | 60 Myr |
| COIN-Gaia 13 | 1.03 | 174 Myr |

- **The test.** The Spearman correlation of R / R_peri with ln q is -0.50 for the blind three (p = 0.67) and 0.10 for all five (p = 0.87).
- **Its power.** With three to five clusters this test has almost no power, as the plan said.

**POST HOC: a cut with no template.** After seeing NGC 752's value, we ran our earlier model-free cut: one constant cluster velocity, 2 km/s, and a 30 or 60 pc corridor along the orbit.
- **The results:**
  - NGC 752: about 0 net leading stars against 12 to 57 trailing;
  - COIN-Gaia 13: q = 0.83 to 1.43;
  - Coma Berenices: q = 0.21 to 0.79.
- **Why this is not a confirmation.** Our previous round showed that this cut misses part of the leading tail: it recovers only 60 to 80% as much of the leading tail as of the trailing tail in the Hyades. A missing leading tail is therefore the direction of its known bias, and its bias for these clusters is not measured. So this does not confirm the template result for NGC 752.
- **What it does show.** COIN-Gaia 13's excess depends on the selection.

## 6. What Newtonian models give

**Smooth Galaxy models.** With no bar and with a bar plus spiral arms, the simulated tails have a true q at 50 to 200 pc of:
- Hyades 1.01 and 1.02;
- Praesepe 1.04 and 1.01;
- Coma Berenices 0.98 and 0.99;
- NGC 752 1.04 and 1.14;
- COIN-Gaia 13 0.99 and 0.99.

The spray puts equal numbers of stars into each tail by design. So these numbers test only how the stars spread along the tails, not whether more escape on one side. Kroupa et al.'s own Newtonian N-body runs span q = 0.6 to 1.4. For Praesepe, Weis et al. (2025, arXiv:2509.24584) built a dedicated N-body model of the cluster and its tails.

**Encounters with giant molecular clouds.** We used the cloud population of Kos, Risojevic & Ilc (2026, arXiv:2605.31439), as in our previous round, with 26 runs per blind cluster in the barred model. Each run is shifted so that the cluster sits at its observed position and velocity, and is scored at 50 to 200 pc.

| cluster | median kick to the cluster | true q, 16th / 50th / 84th percentile | runs with q >= 2 | lowest q | observed q |
|---|---|---|---|---|---|
| Coma Berenices | 11.6 km/s | 0.95 / 1.04 / 1.46 | 3 of 26 | 0.79 | 1.22 |
| NGC 752 | 9.5 km/s | 1.00 / 1.13 / 2.12 | 5 of 26 | 0.31 | 0.15 |
| COIN-Gaia 13 | 0.4 km/s | 0.95 / 1.01 / 1.06 | 0 of 26 | 0.90 | 2.11 |

**POST HOC splits.** Runs with a kick below 10 km/s, which keep a cluster on a similar orbit:
- Coma Berenices: q >= 2 in 1 of 11 runs;
- NGC 752: q >= 2 in 3 of 13 runs.

For NGC 752, 1 run of 26 gives q <= 0.5.

**Reading.**
- **The overall pattern.** The cloud runs scatter around the smooth-model value, with no clear preference for one sign beyond it.
- **Coma Berenices.** Its value lies inside both the smooth and the cloud range.
- **COIN-Gaia 13.** At 186 Myr it has met few clouds. No run comes near its 2.1 (0 of 26; 95% upper limit 11%).
- **NGC 752.** Its 0.15 lies below every run.

So the two extremes of the sample are unusual under every Newtonian model we ran, in opposite directions. That pattern does not match a universal leading excess either: Kroupa et al.'s MOND models allow q down to about 0.6, not 0.15. Our reading, which is interpretation and not a test, is that cluster-specific selection or contamination effects still dominate at this level of precision.

**Related work.** Jørgensen & Church (2026, arXiv:2608.27359) ran N-body clusters with molecular clouds.

## 7. Predictions scored

These were registered before any count:

| prediction | stated | outcome |
|---|---|---|
| P1: blind interval excludes q = 1 | 25% | no |
| P2: blind interval excludes q = 1.8 | 35% | no |
| P3: verdict "neither" | 50% | yes |
| P4: COIN-Gaia 13 fails the gate | 60% | no |
| P5: NGC 752 fails the gate | 45% | no |
| P6: Coma Berenices passes the gate | 70% | yes |
| P7: the Hyades q rises by more than 1 sigma without the pre-cut | 55% | no |
| P8: Praesepe interval excludes 0.62 | 75% | yes (registered interval 0.73 to 2.29) |
| P9: B differs from 1 by more than 0.2 for NGC 752 or COIN-Gaia 13 | 70% | no |
| phase: no significant correlation | 75% | yes |

**Most of the gate predictions were wrong.** We expected DR4 to recover the tails of the far clusters (450 to 520 pc) poorly and unequally. Instead all three passed, and B stayed within 0.13 of 1. Our prediction about the Hyades re-pull (P7) was also wrong.

## 8. What this does and does not show

**It shows:**
- One frozen Gaia DR4 selection, with noise measured in the real field, does not give a consistent leading-tail excess across the clusters of Kroupa et al.'s sample. The registered verdict is "neither": the combined q is consistent with both 1 and 1.8.
- The clusters disagree with each other more than their errors allow (Cochran p = 0.027), and NGC 752 drives this.
- Counting stars from several clusters together, with Poisson errors only, overstates the significance: "4.8 sigma" from pooled stars against Z = 1.15 per cluster. Nguyen (2026) made this point first.
- With our selection, Praesepe's ratio excludes Kroupa et al.'s 0.62, subject to the unknown sign convention of their list.

**It does not show:**
- That MOND is ruled out, or that Newtonian escape is confirmed. We ran no MOND model. A proper test needs N-body escape in MOND including the pull of the Galaxy (Pflamm-Altenburg 2024), which we could not run here.
- That NGC 752 is physically trailing-rich, or that its published tail is field stars.
- That any published member list is wrong. We did not cross-match them.

**Limits:**
- **The null rests on only eight field patches per cluster.** For Coma Berenices, three of them dominate.
- **The mock stars are simplified.** They have no extinction, one DR4 error model from the Hyades field for every sky position, and magnitudes drawn from 59 to 780 core stars per cluster.
- **The templates come from a test-particle spray** with one mass-loss history per cluster, and the cluster inputs were taken from one catalogue (Kos 2024).
- **The phase test has almost no power.**

## 9. The next test

Cross-match the published tail members of NGC 752 and COIN-Gaia 13 with DR4. Then run them, and the 19 clusters with tails in Risbud, Jadhav & Kroupa (2025, arXiv:2501.17225), through the same frozen pipeline with field-injected nulls.
- **Our prediction (60%).** The per-cluster q values will again scatter more than their errors allow (Cochran p < 0.05).
- **If so.** The leading-tail question is set by per-cluster selection effects, not by gravity, until those effects are modelled cluster by cluster.

## 10. Credit

- **The claim tested:**
  - Kroupa et al. 2022 (https://arxiv.org/abs/2210.13472);
  - Kroupa, Pflamm-Altenburg, Mazurenko, Wu, Thies, Jadhav & Jerabkova 2024 (https://arxiv.org/abs/2405.09609);
  - Pflamm-Altenburg et al. 2023 (https://arxiv.org/abs/2301.02251);
  - Pflamm-Altenburg 2024 (https://arxiv.org/abs/2411.13675).
- **Challenges and earlier criticism:**
  - Nguyen 2026 (https://zenodo.org/records/22728900, 12 September 2026), who first argued that pooling stars across clusters overstates the significance;
  - Jadhav, Risbud, Kroupa & Wu 2025 (https://arxiv.org/abs/2508.15056);
  - Thomas et al. 2023 (https://arxiv.org/abs/2309.05733).
- **Tail catalogues and cluster studies:**
  - Hyades: Jerabkova et al. 2021 (https://arxiv.org/abs/2103.12080), Roeser et al. 2019 (https://arxiv.org/abs/1811.03845) and Meingast & Alves 2019.
  - Praesepe: Roeser & Schilbach 2019 (https://arxiv.org/abs/1903.08610).
  - Coma Berenices: Tang et al. 2019 (https://arxiv.org/abs/1902.01404) and Fuernkranz, Meingast & Alves 2019.
  - NGC 752: Bhattacharya et al. 2021 (https://arxiv.org/abs/2105.06108); Boffin et al. 2022 (https://arxiv.org/abs/2205.11949), who found its tails much longer than earlier claimed; Jia et al. 2026 (https://arxiv.org/abs/2601.07127) on its substructure.
  - COIN-Gaia 13: Bai, Zhong, Chen, Li & Hou 2022 (https://arxiv.org/abs/2204.11160).
  - Elongated structures in the Hyades, Praesepe and Coma Berenices in DR3: Liu et al. 2025 (https://arxiv.org/abs/2504.08179).
  - Tails of 19 nearby clusters: Risbud, Jadhav & Kroupa 2025 (https://arxiv.org/abs/2501.17225).
- **Cluster inputs:** Kos 2024 (https://arxiv.org/abs/2406.18767).
- **Models:**
  - Weis et al. 2025 (https://arxiv.org/abs/2509.24584), N-body model of Praesepe and its tails;
  - Kos, Risojevic & Ilc 2026 (https://arxiv.org/abs/2605.31439), the cloud population we used;
  - Jørgensen & Church 2026 (https://arxiv.org/abs/2608.27359), N-body clusters with molecular clouds.
- **Earlier Gaia DR4 tail work:** Mathur 2026 (https://zenodo.org/records/25104323, 11 December 2026), near-tail ratio of the Hyades.
- **Review:** Perryman 2026 (https://zenodo.org/records/24922985, 7 December 2026).
- **Software:** galpy (Bovy 2015, https://doi.org/10.1088/0067-0049/216/2/29), including its particle-spray model after Chen et al. 2024 (https://arxiv.org/abs/2408.01496); numpy, scipy, pandas, pyarrow, matplotlib.
- **Review of this work.** Our own reviewer agent checked the registered order of work, recomputed every number from the results files, and found four reporting errors before release. These were: P8 mis-scored; a fitting-grid edge reported as a lower bound for NGC 752; post hoc steps not labelled; and an unsupported claim about the cloud runs. All are fixed here.

**Novelty check.** We searched arXiv, Zenodo, Skydex (github.com/macrogrants/skydex) and GitHub on 13 December 2026, 22:16 to 22:21 UTC, and again on 14 December 2026, 04:26 to 04:29 UTC. We found no open-cluster tail-asymmetry measurement in Gaia DR4 and no multi-cluster tail count with a field-injected null. The Gaia DR4 star-cluster paper (Gaia Collaboration, Castro-Ginard et al. 2026, arXiv:2612.03738) does not count tails.

## Files

**Requirements.** Python 3 with numpy, scipy, pandas and pyarrow; galpy 1.12 and astropy for the simulations; matplotlib for the figure. Run from `files/code/`. With the shipped data, every analysis script ran under 400 MB of memory.

**Analysis (runs on the shipped data):**
- `headline.py`: prints every headline number in this README from the results files, in seconds. `python headline.py ../data/results`
- `rerun.py`: Table 1 counts for one cluster, with both templates, all region sizes, the mirrored template, the old pre-cut and the 8 displaced field-only positions. `python rerun.py coma V0,B45S ../data OUT` (clusters: hyades, praesepe, coma, ngc752, coin13).
- `inject.py`: the recovery ratio B and the 400-trial field-injected null. `python inject.py coma ../data OUT` (about 6 minutes per cluster).
- `combine.py`: the power gate and the registered combinations. `python combine.py gate coma,ngc752,coin13 OUT` before the counts, then `python combine.py final coma,ngc752,coin13 OUT`. OUT must hold the `inject_*` and `rerun_*` outputs.
- `secondary.py`: the near-tail values and NGC 752 at 50 to 130 pc. `python secondary.py ngc752 ../data OUT`
- `common.py`, `sel.py`, `ml.py`: loaders and mock observation, the selection (unchanged from the Hyades paper), and the likelihood fit for ln q.
- `../figures/fig_clustertails.py`: Figure 1. `python ../figures/fig_clustertails.py ../data/results fig.png`

**Need inputs that are not included:**
- `adql.py`: the archive query.
- `cut_field.py`: how the shipped field tables were cut from each full pull.
- `posthoc_modelfree.py`: the POST HOC model-free cut, which needs the full pull.
- `spray4.py` and `sim_setup.py`: the simulated tails. `python spray4.py coma V0 20000 ../data OUT` (several minutes).
- `phase.py`: orbital phases.
- `gmc4.py` and `gmcscore.py`: the cloud-encounter runs and their scoring. `python gmc4.py coma 1 301 2000 B45S ../data RUNS`, then `python gmcscore.py coma ../data RUNS OUT`. The 78 run files (3.5 MB) are not included; their scores are in `gmc_*.json`.

**Data (`files/data/`):**
- `clusters.json`: the frozen cluster inputs.
- `errmodel.json`: the DR4 error model.
- `sims/<cluster>_<V0|B45S>.npz`: the simulated tails (positions and velocities in pc and km/s, ICRS, relative to the Sun; leading flag).
- `field/<cluster>_field.parquet`: every DR4 row any selection here can use (Hyades 412,531; Praesepe 172,928; Coma Berenices 296,759; NGC 752 143,912; COIN-Gaia 13 113,235 rows). Columns: source_id, position, parallax, proper motion, their errors and RUWE.
- `field/<cluster>_core.parquet`: DR4 rows inside each cluster's tidal radius, with G magnitudes, for the mock stars.
- `results/`: the output of every script above from the original runs:
  - `rerun_*`, `inject_*`, `secondary_*`;
  - `combine_gate_*` and `combine_final_*`;
  - `phase.json`, `gmc_*`, `posthoc_modelfree_*`;
  - `conepix_*`, which lists the sky pixels pulled for the two distant clusters.

**Reproduction check.** Rerunning `rerun.py`, `secondary.py` and `inject.py` on the shipped data reproduces the shipped results files exactly.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement. This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France. Gaia data copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This paper has not been peer reviewed.
