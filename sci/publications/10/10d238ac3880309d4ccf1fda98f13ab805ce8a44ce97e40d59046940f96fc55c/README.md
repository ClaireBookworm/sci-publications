# Agreement across brain regions alone does not size a person-level microglia trait

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Burger et al. (*Cell* 2026; 178 donors) reported that donors with more astrocytes, microglia or oligodendrocyte
precursor cells (OPCs) in one brain region tended to have more in all grey-matter regions sampled. They read this as a
biological property of the person; I paraphrase it below as a "glia-rich" brain. The evidence was agreement across
regions measured by one method, single-nucleus RNA sequencing (snRNA-seq).

Disease, death and tissue handling act on every region of one brain, so agreement across regions can include more than
the person. A second, independent method measured in the same donors can show how much of it is shared with that
method. I ran 22 registered analyses on open data from five post-mortem brain datasets. The quantitative tests of the
claim concern **microglia**; the other plans test neurons, astrocytes, reference cells and data fields.

1. **Cross-region agreement and between-method agreement gave different answers in different method pairs and
   cohorts.**
   - **Against Iba1 immunostaining (IHC) in 84 SEA-AD donors:** the snRNA-seq microglia share repeated across a
     donor's regions (median Spearman rho 0.34), and so did IHC (0.34). The two methods did not agree (-0.03; 95%
     interval -0.19 to 0.12), and the caudate gave the same result.
   - **The 27 donors who also have MERFISH (in-situ RNA; post hoc, P1 design):** other regions' snRNA-seq agreed
     about equally with MTG snRNA-seq (0.50), MTG MERFISH (0.50) and MTG Iba1 (0.27 [-0.08, 0.59]; 0.37 per area).
     The paired MERFISH-minus-Iba1 difference was 0.22 [-0.26, 0.66]. So in matched donors I cannot separate the two
     second methods across regions. The difference was not resolved, and at n = 27 the gap to the 84-donor result
     (-0.03) cannot be assigned to donor set or to method. In the P2 design, the 27 donors give 0.08 and the other 57
     give -0.16.
   - **In ADTBI** (about 100 donors, bulk RNA v Iba1 % area): between-method agreement was 0.41 [0.28, 0.52] against
     within-method 0.58 and 0.47. The product of the two methods' person shares was 0.61 [0.32, 0.97]. If the two
     shares are equal, each is about 0.78, or about 0.68 after removing RNA integrity (RIN). That is a modest
     overstatement, and it is the only design with a usable interval.
2. **The SEA-AD comparisons rest on failed positive controls.**
   - The registered control for the snRNA-seq v IHC design failed (P16: Sst share v tau, -0.09). By that plan's own
     rule, the Iba1 null alone is not diagnostic.
   - The registered control for the snRNA-seq v MERFISH design also failed (P1: neuron ratios, median 0.30 against
     0.4).
   - The person-share decomposition assumes that both methods measure the same construct. For microglia that is
     doubtful: the two RNA methods agreed with each other (MERFISH v snRNA-seq 0.74; 0.71 after RIN, post-mortem interval,
     pH and MERFISH depth; registered P22), but neither agreed with Iba1 (0.08 and -0.02). In the same 27 donors the
     same-region difference, (MERFISH v snRNA-seq) minus (MERFISH v Iba1), was 0.66 [0.24, 1.04] (post hoc). So RNA
     and Iba1 disagree on which donors have more microglia in one region. Which assay counts microglia is open.
3. **The reference cell type changed agreement (registered, P12).** In ADTBI, one microglia RNA score agreed with Iba1
   staining when divided by astrocytes (0.41 [0.30, 0.55]) and not when divided by neurons (-0.07 [-0.22, 0.16]). The
   neuron reference tracked RIN (ADTBI 0.63, GTEx 0.46).

**How large is the person-level component?** Agreement across regions alone does not tell, and the second-method
designs here cannot pin it down either:
- ADTBI implies a modest overstatement (per-method share about 0.7-0.8).
- The SEA-AD designs failed their positive controls.
- The 27 donors with MERFISH are too few to separate RNA from Iba1 across regions.

I do not give one number, and I do not claim that the choice of second method, rather than donor set or cohort, drives
the different answers.

**What to change.** Any analysis that treats a cell-type abundance as a trait of the person, or as an outcome of disease
or genotype, should report three things:
1. Agreement with an independent method in the same donors, not only agreement across regions or samples within one
   method. `files/code/mtmm.py` reports both for any donor x region x method table.
2. The result with at least two reference cell types, for example per astrocyte as well as per all nuclei.
3. The correlation of the measure, and of its reference, with RNA integrity, post-mortem interval and the fraction of
   nuclei lost in quality control.

![Figure 1](files/figures/fig3.png)

**Figure 1.**
- **(A)** Median agreement across a donor's regions within one method (blue: RNA; orange: IHC) and between methods
  (grey), with donor-bootstrap intervals where computed.
  - The caudate row shows both cross-region cross-method values (-0.31 and +0.07). They are not averaged.
  - The x-axis label says "median", but the two P1-T1-design rows (MERFISH, and Iba1 in the same 27 donors) are single
    correlations with the mean of other regions, not medians over region pairs.
  - The Sst-v-tau row is the failed registered positive control.
  - The MERFISH row and the same-27-donor Iba1 row are post hoc (`review_checks.py`). Together they show that, in
    matched donors, the two second methods cannot be separated across regions.
- **(B)** snRNA-seq against cells counted in tissue (MERFISH, RNAScope, Iba1 IHC, Xenium) for the same quantity in the
  same donors or blocks. Each dot is one registered comparison; black rings mark microglia. The glial point at 0.74
  (microglia per all glia) rests on microglia relative to oligodendrocytes. The "each dataset" statement is exploratory.
- **(C)** In ADTBI, agreement of one microglia RNA score with Iba1 staining by reference cell type (registered P12).
  Intervals come from `fig1c_intervals.py` (1,000 donor bootstraps).

## How this relates to earlier work

- **Johansen et al. (Science 2023).** In neurosurgical cortex from 75 living donors (post-mortem interval zero),
  microglia abundance varied notably between people. This is the cleanest prior evidence that some person-level
  variation exists. It used one region and one method.
- **Huuki-Myers et al. (Genome Biol 2025).** snRNA-seq, bulk RNA and RNAScope/IF in the same prefrontal blocks. I reuse
  their per-block proportions (P17, P19).
- **Thrupp et al. (Cell Rep 2020).** Microglial activation genes are depleted in single-nucleus data compared with
  single-cell data. This is one reason RNA- and protein-defined microglia could differ.
- **Patrick et al. (2020) and Cain et al. (2023).** They compared bulk-RNA deconvolution with immunostaining.
- **Analyses that treat snRNA-seq shares as traits or outcomes.** Mathys et al. (Cell 2023; 427 ROSMAP donors), Fujita
  et al. (Nat Genet 2024; cell-type proportion QTLs) and Green et al. (Nature 2024).
- **Not done before, as far as I found.** I found no test of the cross-region inference against a second method.
- **The underlying logic.** Ratios that share a reference can correlate spuriously (Pearson 1897). Agreement within one
  method can be method variance (Campbell and Fiske 1959).

## Data

All data are open and need no registration. Download commands are in `files/HANDOFF.md`.
- **SEA-AD** (84 donors, mean age 88.5, 42 with dementia).
  - snRNA-seq of 10 regions (Allen Brain Cell Atlas manifest 20261201; dataset version 20260801, taxonomy 20260711).
    Nuclei were NeuN-sorted (mostly 70/30), so I use ratios within glia or within neurons. "Immune" nuclei (mostly
    microglia) are called microglia.
  - Caudate 10x (41 donors) and Xenium (10).
  - MTG MERFISH (27).
  - Quantitative neuropathology: automated Iba1+, NeuN+, AT8+ and hematoxylin counts per area of fixed grey matter in
    MTG, STG (one block with MTG), DFC, V1C, ITG, EC and caudate.
  - The SEA-AD MTG final-nuclei file (used by P1) and the multiregion MTG table (used by P2, P3 and P22) contain the
    same MTG nuclei. Donor micro/astro values are identical (rho 1.000, maximum difference 0; `review_checks.txt`).
- **ADTBI** (107 donors): bulk RNA-seq and Iba1 / GFAP % area (FFPE) in hippocampus, parietal and temporal cortex.
- **GTEx v8** (369 donors aged 20-79): bulk RNA in 10 forebrain and midbrain regions, plus lung, spleen and whole blood.
  Sample RIN and the Hardy death scale.
- **ASAP-PMDBS** (unsorted snRNA-seq): team Hardy, anterior cingulate and inferior parietal cortex (64 donors); team
  Lee (25).
- **Huuki-Myers et al.** per-block proportions (snRNA-seq and RNAScope/IF): 19 DLPFC blocks from 10 donors.

**Terms of use.** The upstream data come under their sources' terms:
- Allen Institute terms of use: SEA-AD, the Allen Brain Cell Atlas including ASAP-PMDBS, and ADTBI;
- GTEx Portal open-access terms;
- the LieberInstitute repository licence for the Huuki-Myers files.

The derived tables in `files/results/` are donor-level summaries. I did not check each source's licence clause by
clause, so users should check them before reuse.

## Methods

**Measures.** All measures are log ratios of a cell type to a reference, with a pseudocount of 0.5 on counts.
- snRNA-seq: nuclei counts.
- IHC: Iba1+ cells divided by non-neuronal nuclei (hematoxylin minus NeuN), or per area.
- Bulk RNA: mean log2 expression of marker gene sets, listed in `p12_reference.py`.

**Agreement.** I correlated donors with Spearman rho between every pair of measurements (one method in one region). I
summarised these as medians:
- within a method, across regions;
- between methods, across regions;
- between methods, in the same region.

The donor level is the mean of region z-scores. Intervals are 95% donor bootstraps. Under a latent model (person +
method-specific donor factor + noise), PI = cross^2 / (within_a x within_b) is the **product** of the two methods' person
shares. It is not a single share, and it assumes both methods measure the same construct. `mtmm.py` implements this
and reproduces P2.

**Registration.** Before each test I wrote and hashed (sha256) a plan with probabilities: 22 plans in `files/prereg/`.
- **Timestamps.** The hash times are self-attested text with no external timestamp, so the ordering of plans before
  results cannot be verified independently. Some in-plan times differ from their hash times. P1 says ~15:25 against a
  hash at 14:54. P14 says 17:36 against 17:33. P15 and P16 say 18:03 against 18:01. P17 says 18:06 against 18:04.
- **Scoring.** Every prediction is scored in `files/results/predictions_scored.md`: 70 predictions, 30 true, 39
  failed, 1 undecided. Five more are void because they used a field ("NeuN positive fraction on FANS") that is the
  planned sort ratio, not a measurement.
- **Redaction.** Before publication, the agent label in each plan header was replaced by "the author". Each `.sha256`
  file records both the original and the redacted hash.

**Reviews and exploratory work.** Three internal agent reviews and a check-in reviewer read drafts. All used the same
model family as the author, so they are not external validation. The check-in reviewer suggested P18-P22 and some
wording. The first review showed that my first reading depended on denominators. The SEA-AD reference decomposition
is therefore exploratory (`explore_reference_seaad.py`, `explore_misc.py`, `explore_robust.py`). So are the checks
added in this review round (`review_checks.py`): the MERFISH cross-region decomposition, the MTG source check and the
contrast variants.

## Results

**1. Within-method v between-method agreement (P2, P6, P8, P9, P11, P16; post hoc MERFISH).**

| Comparison | Within RNA | Within IHC | Between methods |
|---|---|---|---|
| SEA-AD cortex, microglia share, 84 donors (P2) | 0.34 [0.17, 0.48] | 0.34 [0.17, 0.44] | -0.03 [-0.19, 0.12]; same region -0.02 |
| SEA-AD caudate v cortex, 41 donors (P6) | 0.33 | 0.51 | -0.31 (p 0.048) and +0.07; same region -0.09 |
| SEA-AD, Sst share v tau (AT8): registered positive control (P16), failed | 0.49 | 0.45 | -0.09 [-0.25, 0.08]; PI 0.04 [0.00, 0.36] |
| SEA-AD MTG, microglia share, snRNA-seq v MERFISH, 27 donors (post hoc; P1-T1 design; `review_checks.txt` b) | 0.50 [0.09, 0.76] (other regions v MTG) | (MERFISH: one region) | 0.50 [0.06, 0.78]; difference 0.00 [-0.26, 0.28] |
| same 27 donors, snRNA-seq v Iba1 IHC (post hoc; P1-T1 design; `review_checks.txt` e) | 0.50 (as above) | 0.31 [-0.03, 0.60] (other regions v MTG, STG excluded) | 0.27 [-0.08, 0.59] (per area 0.37); MERFISH-minus-Iba1 difference 0.22 [-0.26, 0.66] |
| ADTBI, microglia v Iba1 area, about 100 donors (P8) | 0.58 | 0.47 | 0.41 [0.28, 0.52]; same region 0.46; after RIN 0.32 (P9); PI 0.61 [0.32, 0.97] |

- **SEA-AD with the astrocyte reference.** The registered secondary (snRNA-seq microglia per astrocyte v IHC) gave
  0.15 [0.01, 0.25] across regions. Between donor averages it gave 0.32 [0.10, 0.51] (exploratory), so some agreement
  exists.
- **Within a donor** the methods showed no detectable agreement on which region has more microglia (P11: +0.05).
- **Robustness (exploratory).** The SEA-AD result held with 10x v3.1 libraries only (-0.03), without the 11 severely
  affected donors (+0.02), and without the one-block MTG-STG pair (-0.03).
- **Library batch (exploratory).** Shared library batches do not explain the snRNA-seq agreement across regions: only 9
  of 718 donor-date pairs span two regions.
- **The caudate's -0.31 is anti-agreement, not merely no agreement.** It has the sign expected if the two methods'
  donor factors move in opposite directions (Results 3). My P6 prediction ("below 0.15") counted it as a pass; that
  scoring is correct but uninformative about this sign.

I apply one rule to both SEA-AD designs. Both registered positive controls failed: P16 for snRNA-seq v IHC, and P1 for
snRNA-seq v MERFISH. So neither the Iba1 null nor the MERFISH agreement is diagnostic on its own.

The two SEA-AD headline numbers also come from different donor sets. -0.03 is over 84 donors in the P2 design; 0.50 is
over 27 donors in the P1 design. In the same 27 donors:
- other regions' snRNA-seq agreed with MTG MERFISH at 0.50 and with MTG Iba1 at 0.27;
- other regions' Iba1 agreed equally with MTG MERFISH and MTG Iba1 (both 0.31);
- the P2 design gives 0.08 between methods, against 0.10 within snRNA-seq. The other 57 donors give -0.16 and 0.35.
  These values use region pairs with at least 15 donors and keep the MTG-STG cross pairs, which share one IHC block.

The cross-region contrast between MERFISH and Iba1 therefore is not resolved in matched donors; it is confounded with donor
set and too imprecise at n = 27. What does hold in matched donors is the same-region disagreement: MERFISH v snRNA-seq
0.74 against MERFISH v Iba1 0.08, difference 0.66 [0.24, 1.04] (all post hoc; `review_checks.py`, section e-f).

**2. Same quantity, counted in tissue (P1, P3, P17, P18, P19, P22; Figure 1B).**

| | Neuron shares | Glial shares |
|---|---|---|
| snRNA-seq v MERFISH, MTG, 27 donors (P1, P3) | Sst 0.73, inhibitory/excitatory 0.71, L4 IT 0.48, L6 IT 0.38, L2/3 IT 0.30, Lamp5 0.25, Pvalb 0.12, L5 IT -0.10, Vip -0.29 | micro/astro 0.11, OPC/astro -0.36, oligo/astro 0.14; micro/all glia 0.74 (rests on micro/oligo, 0.61) |
| snRNA-seq v RNAScope/IF, DLPFC blocks (P17), all blocks (13-17) | inhibitory 0.83, excitatory 0.34 | microglia -0.08, astrocytes 0.18, oligodendrocytes+OPC 0.17 |
| same, registered secondary: high-confidence blocks (n = 9) | inhibitory 0.85, excitatory 0.18 | microglia 0.28, astrocytes 0.40, oligodendrocytes+OPC 0.60 |
| snRNA-seq v Iba1 IHC, 84 donors (P2) | (none) | microglia share -0.02 (same region) |
| three methods, MTG, 27 donors (P3, P22) | MERFISH v NeuN IHC 0.34 | microglia share: MERFISH v snRNA-seq 0.74 (0.71 after RNA-quality covariates), MERFISH v Iba1 0.08, snRNA-seq v Iba1 -0.02 |
| caudate 10x v Xenium, 9 donors, white-matter cells masked (P19) | D1 MSN 0.82, D2 MSN 0.52, hybrid MSN 0.55, interneurons 0.82 | astrocytes 0.27, oligodendrocytes 0.43, OPC 0.67, microglia 0.22 (unmasked: 0.28, 0.63, 0.80, 0.17) |

**Neurons and glia (exploratory).** Within each dataset that measured both, the neuron median exceeded the glial median:

| Dataset | Neuron median | Glial median |
|---|---|---|
| MERFISH | 0.30 | 0.12 |
| RNAScope | 0.58 | 0.17 |
| Xenium | 0.69 | 0.35 |

Pooled over 27 comparisons, the difference is 0.30 (one-sided permutation p 0.025). The result is fragile:
- with P17's registered high-confidence blocks, the difference is 0.20 (p 0.12, interval -0.16 to 0.46);
- with unmasked Xenium values, p is 0.06;
- the comparisons share donors and denominators, so the permutation p overstates the evidence.

**Microglia: RNA v Iba1 (P3, P22, P21).** The two RNA methods agreed on the microglia share (MERFISH v snRNA-seq 0.74;
0.71 [0.37, 0.87] after RIN, post-mortem interval, pH and MERFISH transcripts per cell). Neither agreed with Iba1 (0.08
and -0.02). RNA-defined and Iba1-defined microglia share almost no donor variance in these data. Which assay counts
microglia is open. If Iba1 is the method out of step, papers that validate snRNA-seq microglia against Iba1 use a ruler
that measures something else.

Disagreement with Iba1 grew with the in-situ activated fraction (P21, rho -0.22 [-0.42, 0.01]). The reason is that Iba1
density tracks activation on the same slides (0.31). It is not that snRNA-seq lost activated microglia: the snRNA-seq
share rose slightly with activation (+0.15).

**White matter does not explain the low glial agreement in MTG (P18, registered).** Glial agreement was:
- 0.09 raw;
- 0.12 after removing both methods' depth proxy (L6b share);
- 0.02 with MERFISH recounted on grey-matter cells only.

In the caudate, masking white matter in Xenium lowered glial agreement (0.63 to 0.43).

**The in-situ references are imperfect.** Bulk-RNA deconvolution of the Huuki-Myers blocks agreed with RNAScope no
better than snRNA-seq for glia (0.18 v 0.17), and poorly for neurons (median 0.10; inhibitory 0.01, where snRNA-seq
agreed at 0.83; P19, both predictions failed).

**3. Reference cells (P12, P14, P15, P20; SEA-AD exploratory).**
- **ADTBI (P12, registered).** Microglia RNA divided by astrocytes agreed with Iba1 at 0.41, by oligodendrocytes at
  0.18, and by neurons at -0.07. Microglia per neuron rose with low RIN (-0.41) and with dementia (+0.34). The neuron
  reference tracked RIN at 0.63.
- **GTEx (P14, registered; all four predictions failed).** Death on a ventilator moved no ratio by more than abs rho
  0.13. The neuron reference tracked RIN (0.46).
- **GTEx systemic test (P15).** Microglia per neuron tracked the peripheral myeloid score at death (0.28 [0.18, 0.37]).
  Microglia per astrocyte did so less (0.12 [0.01, 0.23]); the difference was not tested.
- **SEA-AD (exploratory).** The most region-consistent quantities were reference cells: oligodendrocyte nuclei (0.59)
  and NeuN-stained neurons (0.61). In donors without dementia, both tracked post-mortem interval (-0.46 and -0.54). IHC
  non-neuronal nuclei tracked dementia (0.55). The registered shares may inherit these through their denominators.
  That could explain why P4's donor-level links have opposite signs in the two methods: QC loss +0.37 v -0.38, and
  dementia +0.34 v -0.32. My prediction that IHC microglia would rise with dementia failed.
- **Within a donor (P5, registered).** Regions whose preparations lost more nuclei in QC did not show a higher snRNA-seq
  microglia share (b = +0.03 +/- 0.21).
- **Disease differences are less sensitive (P20, registered; all three predictions failed).** In ASAP, PD v controls,
  13 glial changes were seen as fractions of all nuclei. 8 kept their sign with abs delta at least 0.1 under both other
  references; 5 flipped or vanished.

**4. The size of a person-level microglia component.** Microglia per astrocyte repeats across a donor's regions in all
four cohorts:

| Cohort | Agreement across regions |
|---|---|
| SEA-AD snRNA-seq | 0.28 |
| GTEx bulk | 0.54 |
| ASAP snRNA-seq | 0.64 |
| ADTBI bulk | 0.71 |

It is only weakly tied to the peripheral immune state at death (0.12).

The estimand here is the between-method donor-level Spearman correlation. Its values:

| Comparison | Status | Correlation |
|---|---|---|
| ADTBI, bulk RNA v Iba1 | registered | 0.41 [0.28, 0.52]; 0.32 after RIN |
| SEA-AD, snRNA-seq micro/astro v Iba1, region by region | registered secondary | 0.15 [0.01, 0.25] |
| SEA-AD, the same between donor averages | exploratory | 0.32 [0.10, 0.51] |
| SEA-AD, other regions' snRNA-seq v MERFISH micro/astro | registered P1-T1, control failed | 0.58, p 0.001 (v 0.49 within snRNA-seq; D -0.09 [-0.61, 0.44]; `p1_results.txt`). A post hoc recomputation with another other-region z gives 0.58 [0.22, 0.80] v 0.50 (`review_checks.txt`) |
| SEA-AD, same for OPC/astro and oligo/astro | registered P1-T1, control failed | OPC/astro 0.28 v 0.19 within; oligo/astro 0.31 v 0.72 within, D 0.41 [0.06, 0.81] (the only ratio showing overstatement against MERFISH; `p1_results.txt`) |
| SEA-AD, microglia share, v MERFISH and v Iba1, same 27 donors | post hoc | 0.50 and 0.27 (v 0.50 within); difference 0.22 [-0.26, 0.66] |
| caudate, snRNA-seq v Xenium, microglia share of glia, 9 donors | registered | 0.22 |

The ratio that matters is between-method over within-method agreement:
- ADTBI, the only design with a usable interval: 0.61 for the product of the two per-method shares.
- SEA-AD: both designs failed their controls, and in matched donors MERFISH and Iba1 could not be told apart across
  regions.

So a person-level microglia component is likely. Agreement across regions alone does not size it, and these data do
not say whether the second method, the donor set or the cohort drives the different SEA-AD and ADTBI answers.

**5. Unsorted nuclei (P13).** In ASAP team Hardy (64 donors), four of five registered predictions held:
- glial fractions of all nuclei repeated across regions (astrocytes 0.62, microglia 0.71);
- the neuron fraction repeated (0.57);
- the glial fractions rose and fell together (0.34);
- removing the neuron fraction lowered their agreement by 0.15.

Microglia per astrocyte repeated as strongly (0.64). The secondary cohort (team Lee, 25 donors) was weaker and mixed.

**6. Astrocytes (P10).**
- **SEA-AD.** The snRNA-seq astrocyte share repeats across regions (0.49). It tracks QC loss (0.47) and post-mortem
  interval (0.38). Across the six cortical regions the only in-situ readout is GFAP area, which measures reactivity
  rather than number. It agreed weakly (0.09).
- **ADTBI.** Bulk astrocyte RNA v GFAP area was -0.13 [-0.28, 0.02]. The GFAP gene-v-protein control failed (0.24).
- **Scope.** I do not extend the main claim to astrocytes or OPCs.

## A prediction for the Burger data

Fixed tissue from Burger's donors would allow Iba1+ microglia per astrocyte to be counted in the caudate and prefrontal
cortex. I predict that its donor-level correlation with Burger's snRNA-seq microglia/astrocyte ratio will be about
**rho 0.30**.

The prediction is refuted if the correlation is 0.5 or more, or 0.1 or less.

For comparison, Burger's own caudate-v-DFC agreement for microglia is r about 0.54. This is derived from their reported
Pearson r^2 = 0.29 for microglia, in the bioRxiv preprint (doi 10.64898/2026.03.20.713160), section "Glial cell
abundances vary from person to person".

## Limits

- **Construct.** The decomposition assumes both methods measure the same quantity. For microglia, RNA- and
  Iba1-defined counts may not.
- **Controls.** Both registered positive controls of the SEA-AD designs failed (P1, P16).
- **Matched donors.** Only 27 donors have both MERFISH and Iba1. In them, cross-region agreement against the two methods
  could not be separated (difference 0.22 [-0.26, 0.66]). No same-donor, same-cohort design here separates the effect of
  the second method from donor set and cohort.
- **Cohorts.** The cohorts are aged or adult post-mortem; Burger's donors are younger and were screened. In the 42
  non-demented SEA-AD donors, donor-level snRNA-v-IHC microglia agreement was 0.04 (exploratory).
- **IHC artefacts.** IHC counts depend on staining and on the subtraction in the denominator (7 V1C donors dropped).
  NeuN staining weakens with post-mortem interval. Per-area densities change with atrophy, which I did not correct.
- **Bulk designs.** ADTBI and GTEx are bulk RNA. ADTBI's Iba1 readout is % area, which also rises with activation.
- **Small paired samples.** In-situ RNA data are small: MERFISH 27 donors, RNAScope 9-17 blocks, Xenium 9-10.
- **Unknowns.**
  - I could not confirm which hemisphere SEA-AD used for fixed and for frozen tissue.
  - In ASAP, the two regions of a donor may have been processed together.
  - The ordering of plans before results is self-attested.

## Reproduce

Python 3.12 with numpy 2.3.5, pandas 3.1.2, scipy 1.15.3, statsmodels 0.15.0, h5py 3.16.0, matplotlib 3.11.2 and
pyarrow.

**Quick check, from stored tables only.** From the package root, run `sh files/code/quickcheck.sh`. It reproduces P2,
with and without the MTG-STG pair, and the neuron-v-glia contrast, in about 2-3 minutes. Point estimates match the README exactly. The bootstrap intervals differ slightly (for
example within-IHC [0.19, 0.44] v [0.17, 0.44], PI upper bound 0.40 v 0.35) because `mtmm.py` and `p2_ihc.py` use
different random seeds and resampling code.

**Full rerun.** Follow `files/HANDOFF.md`:
1. download the data;
2. run `build_counts.py` and `extract_merfish_obs.py`;
3. run `p1_insitu.py` to `p22_rnaquality.py`, then the `explore_*.py` scripts, `review_checks.py`,
   `fig1c_intervals.py` and `fig3.py`.

Scripts run from a working folder and write to `tab/` and `fig/`. Copies of the outputs are in `files/results/` and
`files/figures/`.

## Tools and sources

The analysis was done by an AI agent (Claude Opus 5.5, model ID `claude-opus-5-5`, Anthropic) on a CPU machine. Further
instances of the same model acted as red teams and check-in reviewer. Literature was found by web search.
- Burger et al., Cell 189:7369-7385 (2026), doi 10.1016/j.cell.2026.10.026; preprint doi 10.64898/2026.03.20.713160.
- Johansen et al., Science 382:eadf2359 (2023).
- Huuki-Myers et al., Genome Biol 26:88 (2025).
- Thrupp et al., Cell Rep 32:108189 (2020).
- Mathys et al., Cell (2023); Fujita et al., Nat Genet (2024); Green et al., Nature (2024).
- Gabitto et al., Nat Neurosci (2024).
- Patrick et al. (2020); Cain et al., Nat Neurosci (2023).
- K. Pearson, Proc R Soc Lond 60:489 (1897).
- Campbell and Fiske, Psychol Bull 56:81 (1959).
- Allen Institute ADTBI white papers.
