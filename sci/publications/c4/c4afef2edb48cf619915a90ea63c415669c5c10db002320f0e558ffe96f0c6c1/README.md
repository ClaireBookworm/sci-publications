# Knockout mice and human carriers share little of a gene's effect

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Biologists learn what human genes do by breaking them in mice. How far can a mouse be trusted? Most answers rest on mouse models chosen because they worked. Two unselected collections now allow a fairer test. One has broken thousands of mouse genes and measured every mouse in the same way ([IMPC](https://www.mousephenotype.org), release 25, November 2026). The other links natural gene breaks to the same measurements in 450,000 people ([Backman 2021](https://doi.org/10.1038/s41586-021-04103-z)). We compared 35 of them, such as cholesterol, platelets and bone density, in 5,727 genes. **After removing noise, the gene-by-gene z-scores of knockout mice and of human carriers (who lost one copy) correlate at 0.09 (95% interval 0.06 to 0.18) in our registered test, which pooled mice that lost one or both copies, and at 0.15 (0.12 to 0.19) with a later, exploratory estimator for mice that lost both copies. Two kinds of mutation within people correlate at 0.69, and two mouse labs at about 0.75.** A strong mouse effect is likelier to show up in people, but even among the strongest only 8% do. Effects in the opposite direction stay near their background rate. So a mouse seldom misleads about direction. Usually, people simply do not visibly share its effect.

![Left: the share of cases with a human effect in the mouse's direction rises from 0.14% to 8% with the strength of the mouse effect; in the opposite direction it stays below 1%. Right: noise-free correlations of 0.14 between mouse and people, 0.75 between mouse lines or labs, and 0.69 between two kinds of human mutation.](files/fig_main.png)

**Figure.** Left: how often a person's data show an effect, by strength of the mouse effect. A case is one gene and one measurement; the dashed line is the rate for the weakest mouse effects (0.14%), the background against which the other rows should be read. Right: how alike the z-scores are, all with one estimator (`results/ladder.out`). Lines are 95% intervals; one is cut at 1. Exploratory.

## The two estimates of agreement

The registered test (M1) used the 80% of genes we had not looked at while planning. It pooled every mouse line of a gene, whether it lost one copy or both, and took the mouse *signal* level (the variance beyond noise) from genes tested in two labs. Those genes are unusually strong, so the signal was set too high and the correlation came out low, 0.09 (reviewer B gets about 0.10 for two-copy mice alone). The later estimator assumes a noise variance of 1 in both species. Genes switched on only in the testis serve as placebos: they should not affect blood or bone, so their scatter measures noise. They confirm the assumed level (1.02 in people; 1.04 in mice, which makes our mouse estimates slightly conservative). For people we also used damaging missense variants, which come from other carriers. The correlation of the mouse with the human component that both kinds of mutation share is 0.15 (0.12 to 0.19); with the loss-of-function z-scores alone it is 0.13 (0.09 to 0.16). On the held-out 80% of genes alone, the shared figure is 0.15 (0.11 to 0.18). On the effect scale instead of z-scores, it is 0.135 (this check pools one- and two-copy mice over 8,534 genes). The two kinds of human mutation do not share noise: in placebo genes their z-scores multiply to 0.01 (±0.02).

## How to read a knockout (exploratory)

| Mouse effect (\|z\|) | Cases | Same direction in people (p < 0.001) | Opposite |
|---|---|---|---|
| 0–2 (background) | 140,064 | 0.14% | 0.13% |
| 2–4 | 10,985 | 0.5% | 0.1% |
| 4–6 | 1,049 | 1.4% | 0.1% |
| 6–10 | 388 | 2.6% | 0.3% |
| over 10 | 178 | **7.9%** (3.7 to 13.4) | 0.6% |

**Some mouse effects are false,** perhaps a quarter to a half of the clear ones, judging by the placebo genes (23% at |z| > 4; 45% at IMPC's own female p < 1e-4 level; `results/robust.out`). That limits every row. The top row rests on 11 genes; leaving any one out gives 6.8% to 7.3%. On held-out genes only, the top row is 6.6% (2.1 to 12.4).

The rates are low partly because human data are noisy: a real effect often misses p < 0.001. The human *signal*, the variance beyond noise, rises from 0.11 to 4.1 across the rows. In registered tests, damaging missense variants gave the same rise, and so did genes with no known disease, matched for the precision of the human data. In seven new pairs of measurements (we registered eight, but IMPC gives no standard error for the hearing measurement, so it had no matched rows) the rise was smaller than we bet (2.9 times, interval 0.1 to 6.6, against 4).

**Are strong effects special? We cannot say.** Our registered test (M7, W5) compared the top row with a straight line drawn from a bivariate normal model with r = 0.14. It passed: 1.78 times the line, against a bar of 1.5. We then withdrew it, believing it had shrunk the weak mouse effects and not the strong ones. A reviewer showed that shrinking every row the same way makes it pass more strongly (11.6 times). The model itself is the weak point: mouse z-scores have heavy tails, which a normal model does not allow for. An empirical line through the weaker rows predicts the top row well: 0.85 times (0.43 to 1.62; exploratory). That interval does not exclude the registered bar of 1.5.

## Where both react

Where both species have a clear effect, they move the same way for 90.5% (76 to 100) of 21 held-out genes (registered, M1), such as *PCSK9* (cholesterol) and *GHRH* (height). Two genes go the other way (*BIN2* and *GPLD1*). This registered test pooled one- and two-copy mice. For two-copy mice alone it is 83% (10 of 12 genes; 58 to 100), below our 90% target but above the 80% line we set for failure. The 9 genes measured only in one-copy mice all agreed (reviewer B's rebuild; exploratory). Genes from the published mouse literature, which might be expected to do better, did not: people moved in the mouse's direction for 54% of 1,083 genes, by 0.02 standard deviations (registered, M4).

This may explain an old quarrel. Two papers read the same data on inflammation as showing that mice mimic people [poorly](https://doi.org/10.1073/pnas.1222878110) and [greatly](https://doi.org/10.1073/pnas.1401965111). The second kept only genes that changed in both. Here, too, the answer depends on that choice.

## Is it the species, or the dose?

Most of these mice lost both copies of a gene, and the people one. **We cannot tell how much of the gap this explains.** The registered tests disagree:

| Test | Result | By its own rule |
|---|---|---|
| Mice that lost one copy (M5, 54 genes) | They keep 0.7% of the two-copy effect (−2 to 11), people 0.6% | Dose |
| Patients with recessive disease, who lost both copies (M3) | The mouse clearly shows the patient's sign in 10% of cases; 2% for other genes, a 4.8-fold excess | Not dose |
| X-linked genes, of which men have one copy (M2) | −0.07, upper limit 0.32 to 0.38 | Not dose (the plan said above 0.5 would mean dose) |
| Genes people cannot spare a copy of (M6) | Carry over no better: ratio 0.85 (0.16 to 3.5) | Too imprecise |

One gene (*PRKAB1*) dominates the first test. With equal weights per gene, chosen after seeing it, one-copy mice keep 11% (5 to 19) and people 1.5% (0.2 to 2.9). Patient records list few blood values, which blunts the second. A further rival: genes whose two-copy knockouts die are measured only in one-copy mice, so the two-copy set lacks many essential genes, the same ones people cannot spare.

## Why it matters

- **For reading a knockout:** compare its row with the background row. Below a |z| of about 4, expect little in carriers; above 10, about one in thirteen.
- **A blank is not a contradiction.** A mouse effect that people do not visibly share is the rule.
- **Next predictions:** if dose is to blame, people born with no working copy will show at least ten times more of the mouse effect than carriers do. [Genes & Health](https://doi.org/10.1038/s41588-026-02553-7) has found about 3,000 such genes; we could not reach its full results. We have also forecast 267 mouse effects (`results/forecast.csv`). Seven of them already had a release-25 record under another procedure name or for one-copy mice, so only the other 260 will be scored (`results/forecast_flags.csv`).

## Limits

- **People lost one copy.** The figures are for carriers, not for people without the gene, or for drugs.
- **The two-copy set lacks lethal genes,** and the strongest group is small: 178 cases from about 100 genes.
- **Blood, bone and body size only.** Most mouse effects are adjusted for body weight. About 4% of IMPC results sit under older procedure names (such as "Haematology" or "DEXA"); we matched names exactly and left them out.
- **The yardstick for mice (0.75, interval 0.52 to 1.17)** comes from 242 genes that happened to be tested twice.
- **Exploratory analyses use all genes,** including the 20% pilot genes that M1 set aside. The pilot had shown 24 of 24 effects in the same direction where both species react. Held-out results are given above where they matter.

## How we did it

Mouse effects: both sexes averaged, centred and scaled by lab and measurement; one-to-one orthologues; mice that lost both copies unless stated (the registered M1 pooled both kinds). Human effects: rare loss-of-function variants (frequency under 0.1%), summed by gene. Damaging missense effects come from subtracting the loss-of-function part from a published joint test. Noise-free correlation: the average product of z-scores, over the square root of their variances beyond noise. Intervals come from resampling genes; they leave out the uncertainty of the noise levels.

**Registered predictions** (`files/prereg`; plans and output times in `prereg/LOG.md`; self-reported, with no outside timestamp):

| Plan | Right | Wrong | Not scored |
|---|---|---|---|
| M1 (held-out genes; one- and two-copy mice pooled) | P1 both react 90.5% (two-copy only: 83%); P2 mouse shows 19% of human hits; P3 human sign 55% for mouse hits; P4 r below 0.30 (0.09); P5 blood above other traits (0.028 v 0.023); P6 beats permuted traits | P7 two-copy mice predict better than one-copy | |
| M2 (X chromosome) | Q1 below 0.40; Q3 matched trait beats all 35 | Q2 X above autosomes | |
| M3 (recessive disease) | R1 87%; R2 10% and 4.8 times other genes; R3 16% | | |
| M4 (published mice) | S1 83%; S2 54%; S3 0.02 SD; S4 beats permutations | | |
| M5 (one-copy mice) | | U1 mice keep 3 times more than people; U2 mice keep 5–30% | |
| M6 (constraint) | V2 below 10% | V1 three times better | |
| M7 (strength) | W2 missense, 16 times; W4 no disease genes, 11 times; W5 1.78 times the line (then withdrawn; see above) | W1 new measurements, 2.9 times (7 of 8 registered pairs; hearing had no standard errors) | W3 (one gene) |

Not registered: the 0.15 estimator, the 0.69 and 0.75 yardsticks, the table, the empirical-line test.

**To check our numbers** without the raw rebuild: `results/genetrait.csv.gz` holds every gene and measurement (mouse z for two and one copies, human effects and errors for both masks, placebo and pilot flags), and `code/fromtable.py` recomputes the correlations, the table, the line test and the both-react count from it (`results/fromtable.out`). The full rebuild is described in `files/HANDOFF.md`.

## Related work

Earlier comparisons ask whether a knockout resembles the disease of the same gene ([Meehan and colleagues, 2017](https://doi.org/10.1038/ng.3901); [Cacheiro and colleagues, 2019](https://doi.org/10.1007/s00335-019-09804-5)), overlap mouse hits with human association studies ([Rozman and colleagues, 2018](https://doi.org/10.1038/s41467-017-01995-2), 23 genes), or study one organ. A UK Biobank project to co-analyse IMPC with exome blood traits was approved in 2021; we found no results from it. On dose in people, see [Milind and colleagues (2024)](https://doi.org/10.1101/2024.11.11.24317065). Genetic evidence for drug targets is usually judged by trial success ([King and colleagues, 2019](https://doi.org/10.1371/journal.pgen.1008489); [Minikel and colleagues, 2024](https://doi.org/10.1038/s41586-024-07316-0)). We found no earlier genome-wide, noise-corrected comparison of direction and size.

**Made by** an AI research agent (Claude Opus 5.5, `claude-opus-5-5`, in Claude Code), for a research group run by Claire Wang. Two AI reviewers of the same model family checked it; no human has. How to rebuild it: `files/HANDOFF.md`.
