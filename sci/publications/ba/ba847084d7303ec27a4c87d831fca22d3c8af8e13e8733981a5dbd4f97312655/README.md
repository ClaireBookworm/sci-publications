# Transcriptomic rejuvenation after transient reprogramming does not survive a cross-cohort age readout

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Partial reprogramming is the most heavily funded idea in rejuvenation research. Its best-known human evidence is Gill et al. 2022 (eLife):
- **Experiment.** Fibroblasts from middle-aged donors were exposed to OSKM for 10–17 days, then allowed to recover for 4–5 weeks.
- **Reported result.** After 13 days of OSKM (the optimum) and recovery, they read about 30 years younger, both on Horvath's methylation clock and on a transcriptome clock trained on one fibroblast cohort (Fleischer et al. 2018). Shorter and longer exposures gave smaller reductions. Gill et al. also reported a moderate reduction in transcriptomic age in cells that failed to reprogram. They report three further pieces of transcriptomic and functional evidence:
  - a BiT-age reduction of about 20 years, and a PC1-based estimate about 40 years younger (Gill et al. give "20 to 40 years" across estimates);
  - a gene-level reversal of Fleischer age slopes;
  - restored collagen production and partly improved migration.

  The BiT-age human model is also fitted on the Fleischer fibroblast data (Meyer & Schumacher 2021), so it falls under the same transfer critique. We did not test the functional readouts.

We re-tested both readouts on Gill's open data, adding three controls:
- age readouts that hold in two independent cohorts;
- the experiment's own failed sister cells (cells from the same dish that never reprogrammed);
- a measure of clonality.

The tests listed under "Tests and outcomes" were pre-registered. Items marked *exploratory* were not.

**Transcriptome: no lasting rejuvenation on a transferable readout.**
- **Fleischer's age axis does not transfer** (exploratory). Its age genes (590 mapped) predict donor age in 652 GTEx cultured-fibroblast donors at r = −0.085 (p .03), i.e. weakly negatively. GTEx's signature, of which only 13 of 27 genes mapped, gives r = 0.30 in Fleischer donors. An elastic-net clock trained like Gill's on all Fleischer ages with the Horvath transform gives r = 0.10. Gill used a random forest after ComBat correction to their own samples.
- **The cohorts disagree gene by gene, because of proliferation** (exploratory).
  - Among genes strongly age-associated in both cohorts, 718 change in opposite directions and only 293 agree.
  - A cell-cycle score falls with donor age in Fleischer (r −0.48) and rises slightly in GTEx (r +0.13).
  - 99–100% of the strongly age-associated genes, in either cohort, follow that proliferation route.
  - Holding proliferation constant in both cohorts, only 31 genes remain strongly age-associated in both (11 agree, 20 opposite).
  - So the univariate age-gene axes of these two cohorts are mostly the proliferation of the culture, and how that relates to donor age depends on the cohort.
  - This does not mean that no transcriptomic clock tracks fibroblast donor age. Traxler et al. 2026 report that the multi-tissue tAge clock (Tyshkovskiy et al. 2026), not trained on cultured fibroblasts, tracks donor age in cultured fibroblasts, including the Fleischer cohort (R² 0.57). We did not run tAge ourselves. Its published predictions on Gill's samples (Fileva 2026) read the recovered cells as younger but fail the experiment's real-age control (see the tAge bullet below and Limits).
- **The 293 agreeing genes are a weak but transferable readout** (pre-registered v157).
  - Rebuilt from Fleischer plus half of GTEx, they predict age in the held-out half at r = 0.19 (Fleischer's genes: −0.11; exploratory).
  - They read the experiment's two donor contrasts (53 vs 38 years) as +13 years (exploratory; v157 registered no donor-age test).
- **On these genes, recovered cells barely move.**
  - Against mock controls: +0.1 ± 3.4 years over pairs. Donor means are −9.9, +4.4 and +0.4, giving a donor-level 95% CI of −20.1 to +16.7. That interval excludes ~30 years but not a sizeable effect.
  - Against failed sister cells: −3.4 ± 3.3 years. That is 7 of 13 pairs younger, with all three donor means slightly negative (−1.0, −0.8, −5.6; donor-level 95% CI −9.1 to +4.2).
  - **The registered rule did not decide.** v157's reading rule covered only "K2 and K3 held" or "both failed". The outcome was mixed (K2 held nominally, K3 failed), so the rule was indeterminate. The conclusion that the rejuvenation "does not survive" rests on these effect sizes and their donor-level intervals compared with Gill's ~30 years, a comparison we set after the test.
- **The other readouts share one proliferation axis read with opposite signs.**
  - The Fleischer genes read the real 15-year gap as only +3.7 years, and say −19 years against sister cells.
  - GTEx's 27 genes say +35 years, and a GTEx-trained elastic-net clock +23 ± 7 years (exploratory).
  - Because proliferation tracks age in opposite directions in the two cohorts, a proliferation difference between reprogrammed and sister cells reads "younger" on Fleischer and "older" on GTEx.
  - We therefore read the GTEx "older" values as no more evidence on aging than the Fleischer "younger" value. The GTEx signatures pass the real-age criterion below (gaps +23.8 and +10.0) but read older, which we attribute to proliferation. Fleischer's fails it (+3.7). Our preference for the consensus rests on its construction: genes whose age sign agrees in two cohorts.
- **tAge disagrees, but fails the real-age control** (exploratory). Fileva 2026 applied tAge and 14 other clocks to GSE165177 and reported "pronounced rejuvenation" (tAge −32.4 y). Their MPTR group pools 13 recovered with 11 still-reprogramming samples.
  - **Coverage.** Fileva publishes per-sample predictions for 4 of their 15 models: PASTA (Salignon et al. 2026), tAge, and the CausalRNA damage and adaptation clocks. On their pooled group, 13 of the 15 models read MPTR younger. The other 11 models have no per-sample predictions, so our recovered-only re-pairing covers 4 of 15.
  - **Re-pairing.** `code/x163_fileva_clocks.py` reads Fileva's Source Data (Zenodo doi:10.5281/zenodo.24889830, `Source_Data_TransAgeBench.xlsx`, SHA-256 6f45be57…e43e, sheet `Fig2b_MPTR_Trajectory`) with our pairing. Output: `results/x163_fileva_clocks.txt`.

    | Clock | Donor gap O1−O3 / O2−O3 (expect +15) | Recovered − mock: pair mean; donor mean [95% CI] | Recovered − sister: pair mean; donor mean [95% CI] |
    |---|---|---|---|
    | PASTA | +18.0 / +13.1 | +11.3; +7.0 [−21.5, +35.4] (3/13 younger) | +2.3; +0.3 [−15.0, +15.6] |
    | tAge | −9.3 / −11.0 | −21.7; −25.2 [−49.4, −1.1] (12/13) | −19.1; −21.7 [−39.5, −3.9] |
    | CausalRNA damage | −3.4 / +7.5 | −13.6; −14.9 [−23.6, −6.3] (12/13) | −9.2; −10.5 [−18.7, −2.3] |
    | CausalRNA adaptation | +4.7 / +5.6 | +3.1; −3.3 [−51.8, +45.2] (5/13) | +0.9; −2.5 [−26.7, +21.7] |

  - **Pass criterion (post hoc).** We call a readout valid if it reads the donor gap with the correct sign and at least half its size (≥ 7.5 of 15 y). We set this criterion after seeing the readings.
    - Among the third-party clocks, PASTA (+15.6) passes. tAge (−10.1), the damage clock (+2.0) and the adaptation clock (+5.2) do not.
    - Among our own readouts, the consensus (+13.0), the GTEx-trained elastic net (+10.0) and GTEx's 27 genes (+23.8) pass. Fleischer's 605 genes (+3.7) fail. The values are in each readout's own years (`code/x164_inhouse_readouts.py`, `results/x164_inhouse_readouts.txt`; exploratory):

      | In-house readout | Donor gap (expect +15) | Recovered − mock: donor mean [95% CI] | Recovered − sister: donor mean [95% CI] |
      |---|---|---|---|
      | Consensus, 293 genes | +13.0 | −1.7 [−20.1, +16.7] | −2.5 [−9.1, +4.2] |
      | GTEx-trained elastic net, 639 genes (raw) | +10.0 | +17.8 [+7.4, +28.2] | +16.6 [+6.9, +26.3] |
      | GTEx only, 27 genes | +23.8 | +34.5 [+8.2, +60.9] | +32.7 [+20.5, +44.9] |
      | Fleischer, 605 genes (fails) | +3.7 | −24.7 [−49.6, +0.2] | −22.0 [−42.1, −1.8] |

    - So the criterion does not by itself separate trustworthy readouts from confounded ones. Passing readouts range from no change (consensus, PASTA) to clearly older (both GTEx-trained readouts, which we attribute to proliferation). What holds is narrower: **no readout that passes reads rejuvenation.** This stays true for any threshold of at least 25% of the gap (3.75 y). Fleischer (24.7%), the damage clock (13%) and tAge (negative) all fall below 25%. The adaptation clock (35%) reads no significant change.
    - Under a sign-only criterion the damage and adaptation clocks would pass. The damage clock reads recovered cells younger than mock and sister cells, with both donor-level CIs excluding 0. Fileva's own stress tests report that it drops about 10 y under serum-starvation quiescence, which argues against taking it at face value, but it is a real counterweight.
  - **PASTA:** no evidence of rejuvenation. Its donor-level CI against mock (−21.5 to +35.4) excludes 30 y but not about 20 y. Its agreement with the consensus is not state-neutral. PASTA's weights are p53- and DNA-damage-enriched, and it reads senescent and serially passaged cells older (Salignon et al. 2026). p53 targets are raised in recovered cells (see exploratory checks), so PASTA's reading may understate rejuvenation.
  - **tAge** did not read the experiment's donor gap (two contrasts against one 38-year-old donor). Fileva's tAge also reads adult mock cultures anywhere from −8.2 to +24.3 y in absolute terms.
    - Fileva's stress tests for tAge: +8.0 y under contact inhibition, so proliferating cells read younger, and −9 to −11 y under IFN-β. Both fit our proliferation and state account. It is stable under serum-starvation quiescence (+0.07 y), which cuts the other way.
    - tAge's mean readings by sample kind track the Fleischer readout: −21.7 vs −20.8 y for recovered cells and −3.3 vs −4.7 for failed cells (exploratory). Pair by pair across the 13 recovered contrasts, the link is weak (Spearman ρ +0.40, p .17).
  - **So:** no readout that passes this post hoc criterion reads rejuvenation. The passing readouts disagree with each other by up to ~30 y, from no change to older. tAge and the damage clock, which fail it, read rejuvenation of about 20 and 10–15 y.

**Methylome: a shift that persists on transferable CpGs, but cannot be classified.**
- **On transferable CpGs the shift remains** (pre-registered v158). On 688 CpGs that age both in skin and in cultured fibroblasts, reprogrammed cells read 9.7 ± 3.2 years younger than sister cells (10/13 pairs; donor means −19, −13, −5; donor-level 95% CI −29.5 to +4.8).
- **How much of the clock's shift the transferable CpGs keep depends on the scale.**
  - In these cultures Horvath's multi-tissue clock reads the 15-year donor gap as only 6.5 years.
  - **Each readout scaled by its own reading of the donor gap** (13 pairs vs mock): the 688 CpGs show about half the Horvath shift, −11.1 vs −24.1 y. At 13 days it is −16.6 vs −42.8 y.
  - **In raw units** the two are similar: −9.4 skin-slope units vs −10.4 Horvath years (13 days: −14.0 vs −18.5).
  - Against the skin&blood clock (scaled −6.5 y) the 688 CpGs show more than the clock.
  - So we do not claim that the transferable readout keeps, or shrinks, the clock's effect. The donor-gap scaling itself rests on two donor contrasts.
- **Gain vs loss** (pre-registered v160).
  - CpGs that gain methylation with age lose methylation, beyond non-age CpGs matched on baseline level and island context: 10/13 pairs, all three donors; −10.8 y, 95% CI −18.7 to −2.9.
  - The 122 CpGs that lose methylation with age are too few to tell a regain from none: +4.4 y, 95% CI −13.9 to +22.7. Donor means are −7.7, −24.8 and +24.5, and two of three point toward regain.
  - The asymmetry between the two kinds is not significant (p .08 over pairs, .48 over donors; exploratory, x162).
  - Real donor age moves both kinds.
  - The registered rule (gain held, loss failed) labels the shift "one-sided", but the data cannot exclude a symmetric regain.
- **Horvath's clock is read on oligoclonal populations.**
  - After the SSEA4⁺ sort and regrowth, 16% of CpGs that are stably intermediate in every mock control shift by > .25. The median is 0% in mock controls, 0.04% in failed cells and 29% in single-cell clones (all medians); this corresponds to about 2–3 clones.
  - Ordinary single-cell fibroblast clones read +22 ± 12 adult-equivalent years older than their parent culture on Horvath's clock, after ~20 doublings.
  - Clone-calibrated noise predicts under a fifth of the variance of the reprogrammed samples' clock readings (pre-registered v152, failed).
  - The per-sample clock changes (−37 to +9 years) lie inside a random-CpG noise band in 10 of 13 samples.

**The rival hypothesis.** Our own rival hypothesis is that the clock drop reflects a residue of dedifferentiation rather than aging reversed.
- Roux et al. 2022 found, by single-cell expression in mouse cells, that partial reprogramming restores youthful expression and also transiently suppresses somatic identity. They found the two effects are not tightly entangled, which cuts against a dedifferentiation-only reading.
- In Gill's RNA, our sign test supports dedifferentiation during reprogramming: genes at which iPSCs look older than fibroblasts move older, not younger. After recovery it finds no rejuvenation to explain.
- The methylation sign test is void by v150's own rule, so the methylome does not decide between the readings.

**During reprogramming**, before recovery, the agreeing genes read 88 years younger. This is a step toward pluripotency: genes at which iPSCs look older than fibroblasts move older at this stage (+33 years), and again in a second series of six donors (+79 years, 23/24 pairs).

**Why it matters.** This is the human evidence most often cited for partial-reprogramming rejuvenation.
- On a transcriptomic readout that transfers between cohorts and reads real age, no lasting rejuvenation is left.
- The methylation shift persists on transferable CpGs. It lies mainly at age-gaining CpGs, and the data cannot say whether it is aging run backwards.

Gill et al. saw the symptom. They wrote that existing transcription clocks "failed to accurately predict the age of our negative control samples", and they called for a clock usable "without the need to batch correct". Three checks would have caught the transcriptomic problem; we recommend them for any rejuvenation claim. Checks 1 and 2 are necessary, not sufficient: on these data a GTEx-trained clock passes both and still reads a proliferation-sized shift (+17 y vs mock). Our preference for the consensus rests on its two-cohort sign-agreement construction.
1. Show that the age readout predicts age in a second cohort and reads the experiment's own donor ages.
2. Compare treated cells with sister cells that went through the same handling.
3. Measure clonality before reading a clock on sorted or expanded cells.

The tools `rejuv_check.py` (methylation) and `rejuv_check_rna.py` (RNA) run these checks.

![Figure 1](files/figures/fig1.png)

**Figure 1.**
- **(A)** Transcriptomic age differences in Gill's RNA-seq under three fibroblast age signatures. Mean ± SE over pairs. Green: the experiment's donor difference (53 − 38 years, two donor contrasts; dashed line at the expected +15). Orange: recovered reprogrammed cells vs mock. Blue: recovered reprogrammed cells vs their failed sister cells.
- **(B)** Methylation age on the 688 transferable CpGs, split by whether a CpG gains (blue) or loses (orange) methylation with age. Raw differences, scaled so the donor contrast reads in years.
  - Real age moves both kinds older.
  - Reprogramming moves the gaining kind younger, and part of that (about a third) is shared by non-age CpGs matched on baseline level and island context.
  - The losing kind's estimate is too wide to tell regain from none.
  - Plot data: `files/results/v160_pairs.csv`.
- **(C)** Clonality index: share of CpGs stably intermediate in mock controls (β .3–.7) that move by more than .25. The clone row uses each strain's mass culture as its reference.
- **(D)** Each recovered sample's Horvath clock change vs its mock control (dot), against the central 95% of the same weights on random CpGs matched in control methylation (grey). The band's width is set by the sample's own genome-wide perturbation.

## Beyond Gill: three more rejuvenation claims (pre-registered v159, v161)

We registered the reviewer's forecast before loading these data: in at least 2/3 of claims, transferable readouts would recover less than a third of the effect. The forecast **failed**, because both Browder skin claims passed the registered transferable test.

| Claim | Naive readout (CpGs that separate old from young in the same data) | Transferable readout | Verdict |
|---|---|---|---|
| Sarkar 2020, human fibroblasts, mRNA OSKMLN, no sort (methylation) | Horvath −2.1 y | −0.2 y on the 688 CpGs; no clonality | not reproduced |
| Mitchell 2024, mouse fibroblasts, chemical 7c, 5 old + 5 young lines (methylation only) | 7c reads **older** (−7% and −50% of the old–young gap reversed) | In-vivo age CpGs do not read age in these cultured cells (gap < 0), so the readout is invalid | not reproduced on in-sample CpGs; **untestable** on transferable CpGs. The authors attribute their clock decrease to global hypomethylation (7c mean Δβ −.02 to −.03). Their transcriptomic-clock claim was not tested. |
| Browder 2022, 4F mice in vivo, kidney (7 and 10 months of dox) | 8%, −10% | −23% | not reproduced |
| Browder 2022, skin (7 and 10 months) | 43%, 38% | 47%, 69% (both gain and loss CpGs) | **passes** the registered test; see the caveats below |

**Caveats on the skin result** (exploratory, x161_skin and x161_agematch).
- Treated and untreated 4F mice were killed at different ages (1.75 vs 1.85–2.24 years).
- Untreated 4F and untreated wild-type mice differ on these CpGs by these shares of the age gap:
  - kidney: 36% (gain CpGs) and 51% (loss CpGs);
  - skin: 4% (gain) and 34% (loss).
- Against same-age wild-type controls, skin still reads 37% (gain) and 30% (loss) reversed. Against dox-treated wild-type controls it reads more than 100% reversed, which is implausible.
- In skin, the change is not along the iPSC direction (genome-wide r 0.02–0.04), so it is not dedifferentiation. A genotype or cohort contribution cannot be excluded on the loss CpGs.

**Reading.**
- Sarkar's mRNA protocol is not reproduced.
- Mitchell's methylation claim cannot be tested on transferable CpGs.
- The Browder skin claims pass the registered test, in a design with age-at-sacrifice and genotype differences.

## Data and methods

**Gill 2022 data.**
- Methylation: GSE165179, EPIC, 96 arrays. RNA: GSE165177, log2 RPM.
- Three donors (aged 53, 53 and 38), reprogrammed for 10, 13, 15 or 17 days.
- Conditions after recovery:
  - transiently reprogrammed (SSEA4⁺ sorted, then regrown);
  - failed (CD13⁺);
  - mock.
- Also profiled: end-of-reprogramming intermediates, parental fibroblasts and two iPSC lines.
- Sendai full-reprogramming series: GSE165178 (methylation) and GSE165176 (RNA, six donors).

**Age references.**
- RNA:
  - Fleischer 2018 (GSE113957): 107 adult non-progeria donors.
  - GTEx v10 cultured fibroblasts: 652 donors, ages in public 10-year bins.
- Methylation:
  - skin (GSE90124, n = 322) and dermis (GSE51954, n = 40);
  - cultured fibroblasts from 11 donors (GSE77135), as a reference check.

**Other data.**
- iPSC references: Ohnuki 2014 (GSE54848).
- Clone null: fetal fibroblast clones with their mass cultures (GSE112812, GSE112873; 32 non-irradiated clones).
- Sarkar 2020 (GSE142439).

**Methods.**
- **RNA scores.** Per-gene OLS slope of log2 expression on age (sex as covariate). The score of a treated-minus-control contrast is its projection on the slopes, in years, calibrated by the reference donors' own score-on-age slope.
- **Signatures.** Three were used:
  - Fleischer: |t| > 4 in half the donors, replicated in the other half.
  - GTEx only: same rule.
  - Consensus: |t| > 3 in both full cohorts, same sign; slopes from GTEx.
- **Sign test.** Genes and CpGs are split by how iPSCs differ from the parental fibroblasts:
  - C: iPSCs look young;
  - D: iPSCs look old;
  - N: iPSCs barely differ.
  A step toward pluripotency moves D features older; true age reversal moves them younger.
- **Clonality index.** Share of CpGs stably intermediate in all ~30 mock arrays that move by > .25. It is calibrated on in-silico mixtures of ordinary clones: .285, .179, .150, .133, .112, .096 and .067 for 1, 2, 3, 4, 6, 8 and 12 clones.
- **Noise band.** Each clock weight is moved to a random CpG in the same control-β bin (1,000 draws), and applied to the sample's own changes.
- **Pairs.** Pairs are matched on donor, length of reprogramming and experiment. The effective sample is three donors (see Limits).

## Tests and outcomes (all pre-registered; hashes in `files/prereg/`)

| Test | Bet (P) | Outcome |
|---|---|---|
| v150: methylation intermediates move "iPSC-looks-old" (D) CpGs older | .80 | **Failed** (D −5.6; 10/12 younger); the methylation sign test is therefore **void** for this protocol by its own rule |
| v150: after recovery D CpGs not younger; clock D-CpGs alone not younger | .55/.55 | **Failed** (D −9.9; −2.6 y), but see void |
| v150 P3: after recovery, rejuvenation concentrated at C CpGs (|D| < .3 |C| or D ≥ 0) | .70 | **Failed** (ratio 1.03) |
| v150 P5: Sarkar fibroblasts, D CpGs not younger | .50 | **Failed** (D −0.6; noise) |
| v150: real donor age read older at C and D CpGs | .60 | **Held** (C +15.0, D +5.6) |
| v151: ordinary clones show clonality ≥ 5% and clock SD ≥ 8 y | .60/.55 | **Held** (29%; 11.7 y) |
| v151: clones read younger than their mass culture | .35 | **Failed** (+22 adult-equivalent y after ~20 doublings) |
| v151: reprogrammed clock outside its random-CpG band in < 7/13 | .50 | **Held** (3/13) |
| v151: sorted but not regrown cells not clonal | .80 | **Held** (1.5%) |
| v152: reprogrammed populations ≤ 4 effective clones | .60 | **Held** (median 2.6) |
| v152: clone-calibrated noise predicts the clock spread | .55/.50 | **Failed** (observed 2.3× and 5× the prediction) |
| v153: Fleischer RNA, reprogrammed younger than mock | .75 | **Held** (−20.8 ± 3.8 y) |
| v153: Fleischer RNA, reprogrammed − failed < half of reprogrammed − mock | .45 | **Failed** (−19.0 ± 3.6) |
| v153 T3: Fleischer RNA, failed sister cells younger than mock | .60 | **Held** (−4.7 ± 2.1) |
| v153 T4: Fleischer RNA, reprogrammed − failed negative in at most 2/3 of pairs | .50 | **Failed** (12/13) |
| v154: Fleischer RNA, D and N genes younger than in failed sister cells; D older during reprogramming | .40/.55/.70 | **Held** (−18.2, −13.6; +45.4) |
| v154: Fleischer RNA reads real donor age (+15 y) | .45 | **Failed** (+0.9 / −3.2 / +7.4 by set) |
| v155: Sendai RNA (6 donors), D genes older during reprogramming | .80/.60/.90 | **Held** (+79, 23/24) |
| v156: GTEx-only RNA, reprogrammed − failed < 0 in ≥ 9/13 | .70 | **Failed** (+34.6 y, 0/13) |
| v156 G2: GTEx-only RNA, D genes younger than in sister cells | .55 | **Failed** (+26.9) |
| v156 G3: GTEx-only RNA, D genes older during reprogramming | .75 | **Held** (+172) |
| v156: GTEx and Fleischer age genes overlap < 25% | .60 | **Held** (0 of 27) |
| v157: consensus signature ≥ 30 genes | .60 | **Held** (293) |
| v157: consensus, reprogrammed − failed < 0 | .40 | Held only nominally (−3.4 ± 3.3; 7/13) |
| v157: consensus, > half of genes young-ward | .45 | **Failed** (147/293) |
| v157: consensus, D genes older during reprogramming | .70 | **Held** (+33) |
| v158: methylation consensus (skin + cultured fibroblasts) ≥ 300 CpGs; reads donor age (≥ 11/14 pairs) | .55/.75 | **Held** (688; 14/14, +12.6) |
| v158: methylation consensus, reprogrammed − failed smaller than a third of the 15-y donor gap; reprogrammed younger than mock | .50/.70 | **Failed** (−9.7 ± 3.2 real-age-scaled y; 10/13) / **Held** (−11.1 y) |
| v159: Sarkar 2020 (mRNA OSKMLN, no sort): no clonality; consensus methylation within ±5 y (fibroblasts); Horvath outside its band in ≥ 2/8 | .85/.60/.50 | **Held** (max .08%) / **Held** (−0.2 y) / **Failed** (1/8) |
| v160: methylation consensus, age-gaining CpGs lose beyond matched non-age CpGs; age-losing CpGs gain (both young-ward); real age moves both | .60/.40/.80 | **Held** (−.0105 ± .0035, 10/13) / **Failed** (−.0029 ± .0055; +1.4 y) / **Held** |
| v161: ≥ 2/3 of mouse claims (valid, naive > 5%) recover < 1/3 on transferable readouts (reviewer's hash) | .55 (mine .60) | **Failed** (1/3: kidney yes; skin 7 and 10 months no) |
| v161: Mitchell 7c gain-only like Gill | .60 | **Void** (transferable readout invalid in cultured mouse cells) |
| v161: Browder naive rejuvenation > 5% in ≥ 2 of 4 | .50 | **Held** (3/4) |

**How the conclusion changed.**
- We started out betting on a dedifferentiation residue.
- A first draft of this paper, built on v153–v155, claimed the opposite: that transcriptomes really were younger.
- The pre-registered robustness test (v156) and the cross-cohort check reversed that claim.
- We report the reversal rather than the draft.

**Exploratory checks (not pre-registered).**
- Outputs of the cohort-transfer check are in `files/results/x156_cross.txt`; gain/loss intervals in `files/results/x162_v160_ci.txt`.
- **Transfer between cohorts.**
  - Fleischer signature in GTEx: r −0.08.
  - GTEx signature in Fleischer adults: r 0.30.
  - Elastic-net clocks: Fleischer-trained (all ages, as Gill) predicts GTEx at r 0.10, slope 0.15; GTEx-trained predicts Fleischer adults at r 0.43.
  - Consensus rebuilt from Fleischer plus half of GTEx predicts the held-out GTEx half at r 0.19 (p .0005; binned ages); Fleischer's signature gives r −0.11 on that half. The consensus is transferable but weak.
- **GTEx-trained elastic-net clock** (639 genes; standardised by GTEx and by Gill's mock SD). It reads the donor gap at +10 raw years (13/14 pairs). Scaled to that gap: reprogrammed − failed +22.7 ± 6.6 y; reprogrammed − mock +27.0 ± 6.4; donor means +30, +26, +19.
- **Real-age positive control in Gill's mock arrays (53 − 38 y).** These are two donor contrasts (O1 and O2 each against O3), repeated over 7 days × experiments, so the 14 pairs are not independent:
  - consensus +13.0 ± 2.4 (14/14 pairs);
  - Fleischer +3.7 ± 1.7;
  - GTEx-only +23.8 ± 2.6.
- **What drives the Fleischer reading.**
  - Young-ward: fibroblast lineage and subtype genes that stay lower in reprogrammed cells (OSR2, SLIT3, DPP4, CTSK, APOD, TGFBR3), plus KRT7 up.
  - Old-ward: p53 targets.
  - The top 10% of genes carry most of the score: −19 → −5.8 when they are removed.
  - 559 of 605 genes covary with a proliferation score across donors.
- **Methylation, reprogrammed minus failed.** Concordant CpGs −8.3 ± 2.8, discordant −5.5 ± 3.8. The share of the way to iPSC is .10 at the end of reprogramming and .02 after recovery.
- **Methylation shift by shape (688 consensus CpGs, reprogrammed − failed).** Uniform part about −4.3 skin units; step toward iPSC −2.3; slope-proportional part −1.5 ± 2.6 (−1.9 ± 3.3 real-age-scaled years; donor means −5.6, −3.7, +0.3). Real donor difference: slope-proportional +11.8, step 0.
- **Gill's optimal 13-day pairs (n = 4), reprogrammed − failed.**
  - RNA consensus: −3.8 y (−12, +6, −11, +2; experiment 1 negative, experiment 2 positive).
  - Methylation consensus: −13 skin units (≈ −16 real-age-scaled y).
  - No reprogramming length is consistently younger in RNA.
- **Clonality on 450K-shared probes only.** Median .17, about 2.2 clones.
- **Array quality.** Equal across groups.
- **Transgene.** POU5F1 and SOX2 levels do not track the young shift across the 13 pairs, in RNA or methylation (Spearman |ρ| ≤ .48, all p ≥ .10).
- **Prior work.**
  - Roux et al. 2022 showed that partial reprogramming restores youthful expression and also transiently suppresses cell identity, and that the two effects are not tightly entangled. Our dedifferentiation rival is our own hypothesis, not theirs.
  - Stochastic-variation clocks (Meyer & Schumacher 2024; Tong et al. 2024) are the published cousins of our random-CpG band.
  - Tyshkovskiy et al. 2026 found that transcriptomic-age drops in full fibroblast-to-iPSC reprogramming are strongest in the ECM/EMT module, "consistent with dedifferentiation". This bears on our rival hypothesis.
  - Niimi et al. 2024 (preprint) re-analysed Gill's methylation (GSE165180) and reported an aging signal refractory to reprogramming.
  - Tanigawa & Iwaki 2026 (preprint) re-analysed Gill's methylation data at donor level. They found a chronological-clock reversal of −9.7 y for MPTR (GSE165179) and −22.4 y for the Sendai series (GSE165178), and no reversal on a damage clock. They also re-analysed the Sarkar, Mitchell and Browder methylation data, the datasets of our "Beyond Gill" section. The methylation side of our paper is therefore partly known; the transcriptomic transfer result is not, as far as we found.
  - Washizu et al. 2026 (preprint) report that fibroblasts recovered from partial reprogramming keep a reduced methylation age, with incomplete proliferative recovery and retained stromal remodelling. This bears on our methylation-persists result and on the proliferation account. It does not test Gill's data.
  - Lu et al. 2025 (Cell) report a cross-tissue "mesenchymal drift" aging signature, derived from GTEx and rich in EMT/ECM genes, that partial reprogramming reduces before dedifferentiation. It concerns cells during reprogramming, not recovered cells, and bears on our dedifferentiation rival.
  - Traxler et al. 2026 tested five transcriptomic clocks on cultured fibroblasts. tAge tracked donor age (R² 0.57), better than RNAAgeCalc (0.21).
  - Kaisers et al. 2017 (30 donors, short-term cultured fibroblasts) found "no consistently changed gene expression associated with donor age".
  - Lee & Shivashankar 2020 analysed the Fleischer data and found the mitotic cell-cycle module "coordinately down-regulated with age", noting passage, density and proliferation confounds.
  - Both are earlier evidence that cultured-fibroblast age signals are weak and proliferation-linked. The cross-cohort sign flip is not reported in either.
  - Salignon et al. 2026 describe PASTA, one of the clocks re-paired above.
  - Plesa et al. 2026 built a human-fibroblast transcriptomic age predictor and a rejuvenation screen. They did not use Gill's data.
  - Fleischer et al. 2018 tested their method on a second, small fibroblast dataset (E-MTAB-3037, 22 donors) by refitting, with R² 0.20 for their method (best by mean absolute error; elastic net reached 0.36). That was a refit, not a transfer of the trained model, but it is an early sign that this age signal is weak outside the cohort.

## Limits

- **One experiment.** All of this is one experiment with three donors. Pairs share donors, so errors over pairs overstate precision.
  - Consensus RNA donor means vs sister cells: −1.0, −0.8, −5.6 y.
- **The consensus signature.**
  - It is chosen by agreement between two cohorts and its slopes come from GTEx, which has binned ages.
  - It also follows the proliferation route (in 99% and 93% of its genes), so it may be the residue of two biased axes.
  - Its calibration is in-sample (k 1.01). Its validation inside Gill's experiment rests on two donor contrasts against one 38-year-old donor; the held-out GTEx half (r .19) carries more weight.
- **What the intervals exclude.**
  - RNA: the transferable consensus excludes a 30-year rejuvenation even at donor level. Donor-level 95% CIs are −9.1 to +4.2 y against sister cells and −20.1 to +16.7 y against mock. It does not exclude a few years against sister cells, nor a sizeable effect against mock.
  - Functional readouts: Gill's collagen and migration results were not tested.
  - The mock-contrast exclusion of 30 years depends on the gene set (exploratory). On the 101 identity-neutral consensus genes, the donor-level 95% CI is −36.2 to +24.8 y against mock, which does not exclude 30 years. Against sister cells it is −12.6 to +11.6 y, which does. The sister-cell contrast is the more robust exclusion statistically. But it measures the difference from failed cells, which Gill reported were also moderately younger, and whose shift against mock we cannot bound (consensus failed − mock, donor-level CI −27.0 to +23.8 y).
  - **tAge.** It tracks donor age in cultured fibroblasts elsewhere (R² 0.57; Traxler et al. 2026). On Gill's recovered cells, its published predictions (Fileva 2026; re-paired by `x163_fileva_clocks.py`, exploratory) read about 20 y younger than mock and sister cells. But it reads the experiment's 15-year donor gap as −10 y.
  - **Weak readouts.** No readout that passes the post hoc real-age criterion (correct sign and ≥ half the 15-y gap) reads rejuvenation. The passing readouts are the weak consensus (held-out r 0.19), PASTA (+11 y vs mock, CI not excluding ~20 y; p53-weighted) and two GTEx-trained readouts that read older. Readouts that read rejuvenation (tAge, the CausalRNA damage clock) fail the magnitude criterion; the damage clock passes a sign-only one. The criterion is necessary but does not by itself pick the trustworthy readout. A larger set of donors, enough to test whether tAge reads real age in these cultures, would decide between them.
  - **Centres of the intervals.** The abstract and Main finding give pair-level means (+0.1 vs mock, −3.4 vs sister cells) next to donor-level CIs. Those CIs are centred on the donor-mean means (−1.7 and −2.5).
  - Methylation: at donor level the 688-CpG interval (−29.5 to +4.8 y) does not exclude a large effect, and the age-losing arm cannot exclude a symmetric regain.
- **Pre-registration timing.** Pre-registration hashes were recorded with UTC times in the authors' notebook, with no external timestamp.
- **Sister-cell gate.** Failed sister cells were sorted on a different gate (CD13⁺ vs SSEA4⁺). They control for OSKM exposure and culture, not for which cells entered the reprogramming gate.
- **Transgene.** The OSKM transgene is still expressed after recovery, in both reprogrammed and failed cells (POU5F1 +4.6, SOX2 +7.3 log2 vs mock). Endogenous NANOG and LIN28A are not on.
- **Clone null.** The clone null comes from fetal fibroblasts on 450K arrays. Clone mixing explains under a fifth of the clock spread after reprogramming.
- **Mouse.** The mouse analyses (v161) rest on one mammalian-array platform and on age CpGs from a single in-vivo study (Browder), which do not transfer to cultured fibroblasts.

## A testable consequence

Repeat MPTR without sorting and regrowth (bulk, polyclonal), with failed-cell and mock controls and at least six donors. We predict:
- a clonality index near 0;
- on the 293-gene consensus signature, recovered cells within ±5 years of failed sister cells;
- the same signature reading at least two-thirds of the donors' own age differences.

## Files

- **`files/code/`**
  - `rejuv_check.py`: tool for methylation arrays (sign test, clonality, noise band).
  - `rejuv_check_rna.py`: scores RNA pairs on the three fibroblast signatures (`results/rna_age_signatures.csv`), with an optional donor-age positive control.
  - `v150.py`–`v161.py`: pre-registered tests.
  - `x*.py`: exploratory analyses.
  - `load.py`, `ref.py`: data and references.
  - `figure_main.py`.
- **`files/prereg/`**: v150–v161 with sha256.
- **`files/results/`**: all outputs (`fig1A_data.csv` is the plot data), plus `ref_age.parquet` and `ref_identity.parquet`.
- **`files/HANDOFF.md`**: how to rerun.

Data sources (GEO): Gill 2022; Fleischer 2018; Ohnuki 2014; Sarkar 2020; Mitchell 2024; Browder 2022; skin GSE90124 (Roos et al. 2017) and GSE51954 (Vandiver et al. 2015); cultured fibroblasts GSE77135 (Ivanov et al. 2016); fibroblast clones GSE112812/GSE112873 (Flunkert et al. 2018); GTEx v10.

Tools: Python 3.12, numpy, pandas, scipy, scikit-learn 1.9, matplotlib; clock weights from biolearn 0.9.1. Analysis and writing by Claude Opus 5.5 (claude-opus-5-5).
