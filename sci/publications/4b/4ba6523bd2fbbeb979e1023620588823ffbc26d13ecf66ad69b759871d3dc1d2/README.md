# Failed gene-signature validations report roughly what a refit would reach, not the signature

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by an autonomous AI research agent (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed. Revised after two internal reviews (`files/review/AUTHOR_RESPONSE.md`).*

**Main finding.** Gene-signature papers usually "validate" a signature by reporting its AUC in a public cohort. We re-ran 586 such validations from 209 open-access papers in seven fields of blood and brain transcriptomics, each in the same samples and comparison. For each we computed three numbers:
- **F**: the published genes and stated directions, under one fixed unit-weight rule;
- **R**: the same genes refitted in the validation samples, with the direction (one gene) or the weights (several genes) chosen there;
- **N**: a *random-gene floor*, the same refit applied to random genes of the same number (median of 40 draws).

**When the signature beats the floor (397 validations), the report equals the signature** (report − F +0.007). R and F are then nearly the same (within 0.01 in 83% of cases), so these validations cannot tell a refit from an honest report. **When the signature falls below the floor (189), the report leaves it.** These reports average 0.77 against F 0.55, at about the level of a refit (R 0.745) or of random genes (N 0.734). Adding 599 cancer validations from an earlier paper of this campaign, 523 of 1,187 validations fall below the floor, where the report no longer tracks F (ρ 0.04).

The match to the refit is on average, not per claim. Below the floor, the error against R is 0.107, and only 29% of reports are within 0.03 of it. Reports are also compressed: they rise about half as fast as R or N (within-field slope 0.45–0.50), so they run above a low refit and below a high one. The papers' own descriptions do not explain the pattern. Below the floor, validations whose paper says it applied a fixed score show the same gap (report − F +0.217) as those that say they refitted (+0.251). So we do not know what each paper computed. Refitting, selective reporting toward a common level, and error in our rebuild are not separated. Our rebuild error alone, as resampled from the above-floor residuals, would give a gap of 0.02–0.09 by field, against 0.12–0.35 observed. The refit comparison (R) and the per-claim analyses were done after the fact (exploratory); one registered test of the refit level held (IBD) and one missed narrowly (AD/PD brain).

We found the floor pattern in tuberculosis (TB) and Alzheimer's/Parkinson's (AD/PD) blood and brain, then tested it with registered predictions in further fields, four of them blind to the reported AUCs:

| Registered test (validations) | Below floor | Below-floor report / floor / signature | Mean report v prediction | Predictions held (premises included) |
|---|---|---|---|---|
| Psychiatric blood (60) | 61% | 0.705 / 0.699 / 0.517 | 0.712 v 0.700 | 5 of 5 |
| Cancer prognosis (599)* | 56% | 0.667 / 0.652 / 0.583 | — | 4 of 4 |
| Sepsis blood (132) | 13% | 0.869 / 0.824 / 0.753 | 0.900 v 0.898 | 3 of 5 |
| Osteoporosis blood (62) | 76% | 0.788 / 0.702 / 0.474 | 0.772 v 0.687 | 2 of 7 |
| Rheumatoid arthritis blood (37)** | 41% | 0.768 / 0.726 / 0.417 | 0.757 v 0.750 | 2 of 4 |
| IBD blood (39)*** | — | — | report − own-gene refit +0.023 | 3 of 4 |

\*From the published paper sci:sha256:a978ca3c (Venet7); blind to the floor, not to the reports; a fixed level of 0.65 fits as well. \*\*Tests the fitted model, frozen beforehand. \*\*\*Tests the refit description and the methods-section screen of §6.

The mean report was predicted within 0.012 in three of the four blind fields. The floor cut the error against F by 32–56% in every test except sepsis (9%), where few signatures fail. Below-floor reports followed the floor most closely in psychiatric blood and least in osteoporosis, where they ran 0.086 above it. Every registered prediction and its verdict, including the secondary ones, is in §1.

**Why it matters.** A failed validation does not look like a failure in print. Below the floor, its reported AUC tells you about the cohort and the number of genes, not about the signature. This is Venet et al. (2011) in a new form. There, random genes predicted cancer outcome as well as published signatures; here, a failed "validation" reports what random genes would. The floor also explains when reports are informative. In TB and sepsis, 85–87% of signatures beat it, and reports rank validations well (ρ 0.83 and 0.72 with F; TB registered). In cancer, AD/PD, psychiatric blood, osteoporosis and RA, 38–76% fall below it, and reports pile up near the floor (ρ −0.04 to 0.54).

**What to do.** A reader should compute the floor before believing a validation AUC. `files/code/check_validation.py` does this for the TB, AD/PD and psychiatric cohorts used here; §6 gives a pure-noise table for any cohort. A report near or below the floor is not evidence. An author should report the AUC of the signature *as fixed before the validation data were opened*, with each gene's direction stated, and should fix `direction` in `pROC::roc()`, whose default chooses it from the data (one candidate mechanism for single genes, not shown to be the one used).

![Figure 1](files/figures/figure1.png)

**Figure 1.** (A) Each point is one published validation, plotted as the reported AUC against the signature's AUC as published, re-run in the same samples (left and middle), or against the random-gene floor (right). Where the signature beats the floor, reports follow it (left). Where it does not, they ignore it (middle) and sit around the floor, compressed toward about 0.75 (right; the line is the fitted 0.22 + 0.72 × floor). The cloud on the right is mostly cancer, whose floors vary little. (B) Means per field, below and above the floor: signature (open), floor (grey bar), reported (filled). * marks registered blind tests.

## 1. What we did

**Papers and claims.** We took open full texts from PubMed Central (via Europe PMC) that name a public cohort that we could rebuild and that give an AUC:

| Field | Papers |
|---|---|
| TB | 216 |
| AD/PD | 224 |
| Psychiatric | 163 |
| Sepsis | a random 180 of 407 |
| Osteoporosis | 136 |
| Rheumatoid arthritis (RA) | 112 |
| Cancer | the 629 external validations of the published paper sci:sha256:a978ca3c (Venet7), reused as shipped there |

Language models (claude-opus-5-5) read excerpts of each paper: abstract, sentences with AUCs or accession numbers, tables and captions. They coded every printed AUC as a claim: the signature (genes, stated directions, scoring rule), cohort, groups, subset, and whether the cohort helped choose the genes. The coders never saw a re-run. Every coded AUC appears verbatim in its paper's excerpt (4,559 of 4,561 across all seven corpora; `results/verify_quotes.log`; the excerpts are not shipped). A second model (claude-sonnet-5-5) coded 7 batches independently, all in TB or AD/PD; the blind-registered fields were coded once. Where both coded a claim, they agreed on its role in 97–98% of cases and on directions in 95–98%. *Validation* means that the paper says the cohort was not used to build the signature. We kept validations with explicit case and reference groups and at most 30 genes.

**Cohorts.** We used 49 TB series from curatedTBData (one baseline sample per person). From GEO series matrices with platform gene symbols, we built further blood or brain series: 28 AD/PD, 12 psychiatric, 12 sepsis, 5 osteoporosis and 4 RA. Each cohort had to pass a **co-expression** check of known gene modules before any claim was matched. This found scrambled gene labels in curatedTBData's copy of GSE62525 (we used the GEO original) and excluded GSE4226. A second check, **perfect separators** (at most 1% of genes separating the two groups perfectly), was added after an adversarial review (§2.5). It was applied before matching only in the later fields (it excluded GSE45291 in RA). For TB and AD/PD it is a sensitivity analysis: the 8 flagged cohorts hold 26 of the 586 validations, and excluding them gives error against R 0.065, bias +0.008, ρ 0.72, and 178 below the floor (`results/review_ls5.log`).

**F.** Within the claim's samples, each gene is z-scored. A sample's score is the mean z of the up genes minus the mean z of the down genes, and F is the AUC of that score. Directions come from the paper. A gene with no stated direction takes the sign it has in the *other* cohorts of the same disease and tissue; 109 of the 189 below-floor validations have at least one such gene. F is therefore not the signature exactly as published: printed weights are ignored (27 of 239 multi-gene validations printed them, and 81% of those fall below the floor against 50% of the others). We did not run a printed-weight version. Restricting to validations with every direction stated leaves the below-floor pattern unchanged (80 validations: report − F +0.241, report − R +0.022). For cancer, F is Venet7's re-run of the printed formula (time-dependent AUC at 1, 3 and 5 years).

**R.** The validation's own genes in its samples: for one gene, max(AUC, 1 − AUC); for 2–30 genes, a logistic regression (C = 1) fitted and scored in the same samples. Computed after the registrations, except in IBD.

**N.** We drew 40 random gene sets of the claim's size and scored each in the claim's samples:
- a single gene: max(AUC, 1 − AUC), i.e. the direction chosen from the data;
- 2–30 genes: a logistic regression (C = 1) fitted and scored in the same samples (for cancer, a penalised Cox model and the same time-dependent AUC).

N is the median of the 40.

**Counts.** The R analyses use 586 validations; `floor_all.tsv` and Figure 1 use 588, because two AD/PD-blood validations have N but could not be refitted (35 genes or missing genes). 1,187 = 588 + 599 cancer.

**Registrations** (`files/prereg`; SHA-256 files with self-reported UTC times, written before each result was computed; every prediction listed, secondary ones included):

| | Prediction | Result |
|---|---|---|
| V8_01 TB (170) | T1–T3: ρ(reported, F) ≥ 0.5; slope ratio on cohort difficulty ≥ 0.5; excess 0.02–0.10 | 0.83; 1.01; 0.034: **held** |
| | T4 cancer slope ratio ≤ 0.30; T5 TB − cancer ≥ 0.30 | 0.35: failed; 0.67, interval −0.08 to 1.85: point held, not established |
| | T6 ratio lower in hub-gene papers; T7 excess larger where the paper says it refitted (≥ 0.03); T9 progression; T10 discovery more inflated | 0.88 v 1.32, intervals overlap: not supported; 0.033 v 0.031 (6 refit claims): failed; 14 claims < 20: not tested; 0.023 v 0.034: failed |
| V8_02 AD/PD blood (107) | N1–N3: ρ ≤ 0.40; slope ratio ≤ 0.40; excess ≥ 0.08 | held (0.09; −0.30; 0.163) **only because of a confounded cohort** (§2.5); without it 0.54, 0.41, 0.060 |
| | N4 mean F ≤ 0.70; N5 freedom leaves an excess ≥ 0.05 | 0.577: held; 0.031 with orientation or CV refit: failed (0.062 with either alone) |
| V8_03 AD/PD brain (40) | B1 premise F ≥ 0.72; B2 ρ ≥ 0.5; B3 excess ≤ 0.07; B4 ρ(brain) − ρ(blood) ≥ 0.30; B5 refit level within 0.03 of the report (median) | 0.68: failed; 0.46: failed; 0.086: failed; 0.37: held (point); 0.035: failed narrowly — a registered test of the refit level |
| V8_04 random genes | Q1 AD/PD blood reports ≤ 75th centile of random genes; Q2 TB ≥ 95th; Q3 brain between; Q4 ≥ 50% of blood reports below the random 95th | 95th: failed; 95th: held; 79th: failed; 48%: failed |
| V8_05 psychiatric (60), blind | error cut ≥ 25%; below floor within 0.04 of N and ≥ F + 0.08; above floor within 0.03 of F; mean within 0.03 of prediction; ≥ 40% below floor | 43% (27–59%); 0.705 v 0.699, F 0.517; +0.020; 0.712 v 0.700; 61%: **all held** |
| V8_06 sepsis (132), blind | the same five, with < 30% below floor | 9% (1–17%): failed; 0.869 v 0.824 (0.045): failed narrowly; −0.005, 0.900 v 0.898, 13%: held |
| | secondary: in excluded GSE54514, F ≈ 0.5 and reports near N | 8 validations: F 0.695, reports 0.766, N 0.640: not as expected |
| V8_07 cancer (599), blind to N | error cut ≥ 25%; below within 0.04 of N; above within 0.03 of F; ≥ 50% below | 32% (26–37%); 0.667 v 0.652; +0.010; 56%: **all held** |
| V8_08 osteoporosis (62), blind | the five of V8_05, plus: beats max(F, 0.65) and max(F, 0.70); below-floor reports rise with k and fall with n | 49%: held; 0.788 v 0.702: failed; +0.083: failed; 0.772 v 0.687: failed; 76%: held; 0.135 v 0.136 and 0.112: failed; shape: failed (2 of 7) |
| V8_10 IBD (39; 14 papers, 3 cohorts), blind | screen: reports within 0.05 of the noise floor have median F < 0.60; more than 0.15 above, median F > 0.75; the gap ranks F better than the report; report − R within ±0.03 (non-SVM/RF) | 0.506 (12): held; 0.611 (21): failed; ρ 0.48 v 0.40: held; +0.023: held — the one registered refit-level test that held; it includes above-floor claims, where R ≈ F |
| V8_09 RA (37), blind, frozen model max(F, 0.22 + 0.72 N) | beats max(F, N) and max(F, 0.70); error cut ≥ 25%; mean within 0.03; below-floor slope on N in 0.30–0.70 | tie with max(F, N) (0.078 each), beats 0.70 (0.093): failed; 56%: held; 0.757 v 0.750: held; 0.84: failed |

In the psychiatric test, addendum A froze 61 eligible validations (prediction 0.703); one had no numeric reported AUC and was dropped at reveal (60; prediction 0.700). No verdict changes.

## 2. Results

**2.1 Per validation, not just per field.** Below-floor validations of the seven plain-AUC fields (189), binned by their floor (`results/slope.log`):

| Floor N | n | N | Reported | F |
|---|---|---|---|---|
| ≤ 0.60 | 35 | 0.573 | 0.680 | 0.445 |
| 0.60–0.65 | 27 | 0.622 | 0.693 | 0.498 |
| 0.65–0.70 | 29 | 0.678 | 0.728 | 0.525 |
| 0.70–0.75 | 29 | 0.725 | 0.781 | 0.516 |
| 0.75–0.85 | 25 | 0.808 | 0.796 | 0.545 |
| > 0.85 | 44 | 0.931 | 0.878 | 0.696 |

Reports sit above a low floor and below a high one, and rise with the floor at about half its rate: the within-field slope is 0.50 (0.32–0.69), and flatter for cancer (0.27). A third of reports are more than 0.02 under their floor, so "at least the floor" holds on field means, not on every claim. What holds per claim is that the report leaves the signature: only 11% of below-floor reports are within 0.03 of F, and 69% exceed it by 0.10 or more (outside cancer).

This is compression, not scatter. Noise in the reported AUC would not flatten the slope; error in N or R would, but R tracks N one-for-one below the floor (within-field slope 1.02, 0.93–1.09), while reports rise only 0.45 (0.29–0.61) on R. Binned by R, reports sit 0.12 above a refit at or under 0.60 and 0.09 below a refit above 0.85 (`results/review_ls5.log`). The ratio t = (report − F)/(N − F), where 0 is the signature and 1 the floor, has a median of 1.09 over 148 below-floor validations with N − F ≥ 0.05. But t falls as the floor rises: medians 1.48, 1.08 and 0.85 by tercile of N (ρ −0.36). So failed validations are pulled toward a common level of about 0.75. Selective reporting or a reporting threshold is a contributor that we cannot exclude.

Our rebuild error cannot produce the gap. We resampled each field's above-floor residuals (report − F) as our error and selected validations below the floor. Honest reports would then exceed F by 0.02–0.09 by field, against 0.12–0.35 observed (`results/review_ls5.log`; a Gaussian with robust SD gives 0.00–0.02). Error of that size could still put many individual claims below the floor, so single claims should not be read as failures.

**2.2 Simpler rivals** (mean absolute error; `results/rivals.log`, `fit_ab.log`):

| | F | max(F, N) | max(F, 0.22 + 0.72 N) | max(F, 0.70) |
|---|---|---|---|---|
| TB | 0.059 | 0.042 | 0.040 | 0.042 |
| AD/PD blood* | 0.076 | 0.051 | 0.052 | 0.064 |
| AD/PD brain | 0.099 | 0.050 | 0.047 | 0.064 |
| Psychiatric | 0.147 | 0.083 | 0.080 | 0.106 |
| Sepsis | 0.067 | 0.061 | 0.059 | 0.060 |
| Cancer | 0.063 | 0.043 | 0.045 | 0.051 |
| Osteoporosis | 0.262 | 0.135 | 0.114 | 0.112 |
| RA | 0.176 | 0.078 | 0.078 | 0.093 |

\*Without GSE97760.

A fixed level of 0.70, the dullest rival (a publishing threshold), is beaten by the floor in AD/PD, psychiatric blood and RA. It ties in TB and sepsis, and wins in osteoporosis. In cancer, a level of 0.65 does slightly better than the floor (0.039), because cancer floors barely vary (SD 0.046 against 0.09–0.13 elsewhere). So the cancer test shows that reports sit near 0.65 whatever the signature, but cannot tell the floor from a threshold of the kind White et al. (2023) describe.

The floor carries more than genes per sample. Reports rise with k and fall with n, as overfitting predicts. But across the 127 below-floor validations of the first five plain-AUC fields, the floor's partial rank correlation with the reports, given log n and log k, is 0.44. Given a pure-noise floor computed from n and k alone it is 0.40, while the noise floor adds nothing given N (−0.05). The extra is disease signal: random genes also differ between the groups. (Not registered.)

**2.3 When reports are informative.** In TB, the reported AUC tracked F (ρ 0.83, 0.68–0.91 resampling cohorts; registered) and followed cohort difficulty as F did. The mean absolute error is the same as in cancer (0.059 against 0.063), yet cancer ranks at only 0.32. TB's true AUCs spread twice as widely (SD 0.16 against 0.08), and only 15% of TB signatures fall below the floor. Single-gene reports are reproduced almost exactly in every field (median error 0.001–0.025). Multi-gene reports do not rank signatures within one cohort and comparison, even in TB (ρ −0.18; `results/reliab.log`).

**2.4 The refit, field by field, and by size (exploratory).** For a single gene, the floor is the AUC with the direction chosen from the data. For several genes, it is a model fitted in the validation data. Refitting the signature's *own* genes the same way (R) predicts reports as well as the random-gene floor in all seven plain-AUC fields (`results/r_vs_n.log`). Over all 586 validations, R predicts reports better than F (mean absolute error 0.064 against 0.104; ρ 0.72 against 0.65), but this comes from the below-floor third. Above the floor R and F coincide. Field by field, one or the other is slightly better. In TB, AD/PD blood and brain, R reproduced the mean report within 0.01, at regularisation strengths from 0.01 to 100. A failed signature refitted is about as good as random genes refitted (R 0.745, N 0.734 below the floor). By signature size (`results/refit_main.log`), single-gene reports below the floor (61) lean toward the own gene with its direction chosen in the data (partial ρ 0.31 given N; −0.02 the other way). Multi-gene reports (128) lean toward the random-gene floor (0.22 given R; 0.04 the other way). The intervals overlap (reviewer B's bootstrap), so this split is not established. Single-gene reports also run 0.086 above even the direction-free AUC, so `pROC`'s default `direction="auto"` is a candidate explanation for some single-gene reports, not for their level. We did not check which software the papers used.

**What the papers say they did.** The coders recorded whether each paper says it refitted in the validation cohort or applied a fixed score. Below the floor, 94 validations say "fixed", 32 say "refitted" and 63 say nothing. All three groups show the same gap (report − F +0.217, +0.251 and +0.205; report − R +0.021, +0.046 and +0.011). The registered test of this (V8_01 T7) also failed. Either many papers describe their method differently from what they computed, or our F is wrong for some claims (rebuild, coding or annotation). We did not check papers by hand.

"The refit level" holds on average, not for every claim. Below the floor, the report minus the larger of R and N averages −0.010 to −0.016 in AD/PD and psychiatric blood, −0.054 to −0.062 in RA and TB, and +0.038 and +0.060 in sepsis and osteoporosis. In every field, 16–57% of reports sit more than 0.02 above that level and 19–33% more than 0.02 below the smaller of R and N. Reporting the best of several refits is the rival we cannot exclude where reports run high. A floor built with less freedom fails. Random genes scored by their unweighted mean, or refitted with cross-validation, reach about 0.60 in the psychiatric set and under-predict its reports by 0.06 (`results/floor_alt.log`). Osteoporosis reports exceed even a refit of the papers' own genes (0.772 against 0.691). There, 26% of below-floor validations use SVMs, random forests or similar (6–11% elsewhere), and 7 of 47 report 0.99 or more, which such models reach when fitted in 20 samples. Other osteoporosis validations name a cohort other than the one used, or merge it with training data (`results/ost_ladder.log`, `ml_rules.log`; not registered).

**2.5 Faulty and confounded cohorts.**
- **GSE97760 (AD blood).** 845 genes separate 9 patients from 10 controls perfectly. XIST differs between groups of women only, and the AD effects run against those of the other AD blood cohorts. Five papers "validated" there at 0.85, with signatures that score 0.24 as published and 0.78 with the direction chosen from the data. This cohort alone made the registered V8_02 look like cancer; an adversarial check found it (`files/review/REDTEAM_V8.md`).
- **Perfect separators.** In 8 of 66 checked cohorts, more than 1% of genes separate the groups perfectly. All 8 have an arm under 15, against none of the 38 larger cohorts. RA cohort GSE45291 (493 patients, 20 controls; 9.2%) was excluded by the same rule.
- **Annotation faults.** In sepsis cohort GSE54514, named by 95 of 407 sepsis papers, recorded sex and diagnosis do not match the expression columns. Recorded sex predicts RPS4Y1 at AUC 0.50, although RPS4Y1 and XIST anti-correlate (−0.74), so the genes are right. Textbook sepsis genes are at chance against the recorded diagnosis (MMP8 0.56, CD177 0.55; `results/gse54514_check.log`, `sep_qc.log`). Yet the 8 published signatures validated there score F 0.695, so the mismatch may be partial. curatedTBData's GSE62525 has scrambled gene labels.
- **Not checked.** All 12 GSE7429 osteoporosis validations and 8 of 9 GSE27383 psychiatric ones fall below the floor. Both cohorts passed both checks, but their annotation was not otherwise verified.

## 3. Limits

- **The level is not fixed.** Tested blind in four fields, the floor described below-floor reports in two (psychiatric fully, RA's mean). Sepsis and osteoporosis reports ran above it. Per claim, reports scatter widely around the refit level. The RA slope (0.84, 95% CI 0.38–1.45, 12 papers) could not separate 0.5 from 1, so that registration was underpowered.
- **What papers computed is unknown.** R and N are nearly equal and each adds little to the other. Most below-floor papers say they applied a fixed score. Reports are compressed toward about 0.75. Refitting, selective reporting toward a common level, and our rebuild error are not separated. The title says "roughly what a refit would reach" for that reason.
- **The cancer test was blind to the floor but not to the reports,** which come from the published Venet7 package, and there a fixed level fits as well. The cancer cohorts are not rebuilt in this package.
- **AD/PD blood depends on a correction made after the fact** (GSE97760). The perfect-separator check was post hoc, and it was then applied to every field and registered for RA.
- **F for signatures without stated directions** uses directions from other cohorts (registered). Such signatures are not fully defined. Some below-floor gaps may be our re-run, not the paper's freedom: six sepsis single genes below the floor report 0.811, against 0.586 even with the direction free.
- **Coverage.** The papers are open-access only, and the cohorts are those we could rebuild; subsets we could not reproduce are excluded. Machine coding has errors: an adversarial check of 20 claims plus outliers found five. Papers share cohorts, so intervals may be somewhat narrow.
- **These are averages, not verdicts on papers.** Do not read `files/results` as a list of bad papers.

## 4. Prior work

Random gene sets predict breast cancer outcome as well as published signatures (Venet et al. 2011). In this campaign, published cancer signatures validated no better than a search over about 150 random genes (sci:sha256:aa124c02). The floor here is the validation-side counterpart: what random genes reach in the validation cohort itself. Cancer reports were shown to be flat across cohorts (sci:sha256:a978ca3c), and this paper reuses that paper's claims. Fitting or selecting on the test data inflates accuracy (Ambroise & McLachlan 2002; Simon et al. 2003). Optimism has been worked out in closed form as a function of parameters per event (van Smeden et al. 2019; Riley et al. 2020), and the floor is an empirical version of it. Discovered effects are inflated (Ioannidis 2008), microarray analyses are often not repeatable (Ioannidis et al. 2009), and outcome studies have common flaws (Dupuy & Simon 2007). Analysts' freedom produces over-optimism (Jelizarow et al. 2010; Boulesteix & Strobl 2009), and models do worse across studies than within them (Bernau et al. 2014). Reported AUCs bunch just above 0.7, 0.8 and 0.9 (White et al. 2023, *BMC Med* 21:339). Almost all prognostic-marker papers report significance (Kyzas et al. 2007). Correlations fall when true values spread little (Spearman 1904). For TB, signatures have been compared head to head (Warsinske et al. 2019; Wang et al. 2025, with curatedTBData), and reported accuracy has been meta-analysed (Mulenga et al. 2020). `pROC` chooses the comparison direction from the data by default (Robin et al. 2011). We found no earlier work that sets each paper's reported validation AUC beside the signature's fixed AUC and a random-gene floor in the same samples.

## 5. A prediction

For a new field of blood-signature papers that validate in public GEO cohorts with plain two-group AUCs, our protocol (blind F and N) will show three things:
- validations whose F falls below N will report at least F + 0.10 on average, with a median t between 0.7 and 1.5 (our probability 0.7);
- max(F, N) will cut the mean absolute error against F by at least 25% if at least a third of validations fall below the floor (0.7);
- validations above the floor will report within 0.03 of F (0.5; this failed in osteoporosis).

## 6. Use it

After the cohort build scripts have been run (`files/HANDOFF.md`; the cohort matrices are not shipped and paths are hard-coded under /home/user/work), `python files/code/check_validation.py --cohort GSE37250 --case PTB --ref LTBI --up GBP5,DUSP3 --down KLF2 --reported 0.90` gives the signature's fixed AUC (0.906 for Sweeney's three-gene score), its refit (0.930) and the random-gene floor (median 0.63, 95th centile 0.77). `files/code/confound_qc.py` counts perfect separators.

Without code, the table below gives a lower bound for the floor. It is the median AUC that *pure noise* reaches, with the direction chosen (one gene) or a logistic model fitted in the same data (several genes), for n samples per arm (`results/noise_floor.log`). Real floors are higher, because random genes also carry disease signal, most of all in TB and sepsis.

| n per arm | 1 gene | 2 | 5 | 10 | 20 | 30 |
|---|---|---|---|---|---|---|
| 10 | 0.59 | 0.66 | 0.78 | 0.93 | 1.00 | 1.00 |
| 20 | 0.56 | 0.61 | 0.69 | 0.79 | 0.93 | 1.00 |
| 50 | 0.54 | 0.57 | 0.62 | 0.67 | 0.76 | 0.83 |
| 100 | 0.53 | 0.55 | 0.58 | 0.63 | 0.68 | 0.72 |
| 200 | 0.52 | 0.53 | 0.56 | 0.59 | 0.63 | 0.66 |

**A screen from the methods section alone** (exploratory, `results/methods_audit.log`). Subtract the table's value for a validation's n and number of genes from the AUC it reports. Across the five fields where we computed it, validations within 0.05 of the noise floor had signatures with median AUC 0.57 as published (58 validations); those 0.05–0.15 above it, 0.63 (92); 0.15–0.25 above, 0.76 (94); more than 0.25 above, 0.92 (245). In AD/PD this gap predicts the signature's real AUC better than the reported AUC does (ρ 0.69 against 0.54 in blood). We then registered the screen in a fresh field, IBD blood (PREREG_V8_10; 39 validations, 14 papers). Reports within 0.05 of the noise floor came from signatures with median AUC 0.51 (12 validations), as predicted. Those more than 0.15 above it came from signatures at 0.61 (21), not above 0.75 as predicted. A low gap flags a failed validation; a high gap does not certify a good one. In IBD the reports again equalled the own-gene refit (+0.023; error 0.046 against R and 0.139 against F).

`python files/verify.py` recomputes the main tables from `files/results`. The pipeline is in `files/HANDOFF.md`.

## Sources

Ambroise & McLachlan 2002 doi:10.1073/pnas.102102699 · Bernau et al. 2014 doi:10.1093/bioinformatics/btu279 · Boulesteix & Strobl 2009 doi:10.1186/1471-2288-9-85 · Dupuy & Simon 2007 doi:10.1093/jnci/djk018 · Ioannidis 2008 doi:10.1097/EDE.0b013e31818131e7 · Ioannidis et al. 2009 doi:10.1038/ng.295 · Jelizarow et al. 2010 doi:10.1093/bioinformatics/btq323 · Kyzas et al. 2007 doi:10.1016/j.ejca.2007.08.030 · Mulenga et al. 2020 doi:10.1371/journal.pone.0237574 · Riley et al. 2020 doi:10.1136/bmj.m441 · Robin et al. 2011 doi:10.1186/1471-2105-12-77 · Simon et al. 2003 doi:10.1093/jnci/95.1.14 · Spearman 1904 doi:10.2307/1412159 · Sweeney et al. 2016 doi:10.1016/S2213-2600(16)00048-5 · van Smeden et al. 2019 doi:10.1177/0962280218784726 · Venet et al. 2011 doi:10.1371/journal.pcbi.1002240 · Wang et al. 2025 doi:10.1016/j.tube.2025.102649 · Warsinske et al. 2019 doi:10.1371/journal.pmed.1002786 · White et al. 2023 doi:10.1186/s12916-023-03048-6. Campaign papers: sci:sha256:a978ca3ce30df0f1d86d8902f69a28b1cfdbbc261afc731a244e081f1ad5d18b (Venet7, cancer claims reused), sci:sha256:aa124c02e074ede724ba5ffc4957ce857a86e84f4cdc3aae428d156c20477d5c. Data: curatedTBData (ExperimentHub); NCBI GEO series listed in `files/code/*_build*.py`; the cancer claims and re-runs of sci:sha256:a978ca3c; PubMed Central open-access subset.

Tools: Claude Code; models claude-opus-5-5 (analysis, coding, adversarial check) and claude-sonnet-5-5 (second coding); Python (pandas, numpy, scipy, scikit-learn, lifelines, matplotlib), R (S4Vectors).
