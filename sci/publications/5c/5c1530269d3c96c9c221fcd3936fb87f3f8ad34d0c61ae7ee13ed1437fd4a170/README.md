# The strongest genetic variants for epigenetic clocks do not move a protein clock

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Epigenetic clocks estimate age from DNA methylation. Genetic variants that make a clock read older are now used to find genes that cause aging, and drug targets against it. If these variants change aging in general, they should also change age as measured in some other way. We tested this in other people and with another method: a clock built from 1,459 blood proteins, in 44,351 people [12]. It contains no methylation. Each extra year that it reads goes with a 13% higher risk of death.

**They do not move it.** We sorted 36 loci of four epigenetic clocks into two groups before we looked. For each year that a variant adds to its epigenetic clock, protein age changes by **−0.009 years [−0.046, 0.027]** in one group and **−0.006 years [−0.043, 0.031]** in the other. That is at most about two and a half weeks, or three and a half if the true clock effects are two-thirds of the estimates. The test was able to see small effects: it had 97% power for a tenth of an equal effect on both clocks, and about 50% for a twentieth. The strongest one, at *NHLRC1* and *TPMT*, adds 1.1 years to the Horvath clock (IEAA: its age acceleration after adjustment for estimated blood-cell counts) and 0.01 ± 0.04 years to protein age. Yet these two genes have been named as aging genes or drug targets [2, 3].

What do the variants change, then?

- **Over a third change the ruler** (17 of 46 loci, if clocks that share a locus are counted separately). A clock is a weighted sum of methylation sites (CpGs). A variant that sets methylation at one of these sites moves the clock even if nothing else in the body changes. With nothing fitted, the clock's published weight times the variant's published effect on the CpG predicts the effect on average: at 19 loci all signs agree, with slope 0.99 (single loci: predicted / observed from 0.34 to 1.5). For variants that the GWAS did not choose, the slope is lower, 0.65 to 0.85. And these *ruler* variants do not move other epigenetic clocks. Without the part through the other clock's own CpGs, they have 8% [−2%, 17%] of the effect of other variants (without *NHLRC1*, which is over-predicted; −2% with it).
- **Most of the rest are also blood-count variants.** Of 22, 15 are associated with a blood-cell count. For rulers it is 2 of 15, close to random variants (8%). But 7 of the 22 are not, and they move other epigenetic clocks about as much.

So over a third of the loci act on the clock's own CpGs, most others are also blood-count loci, and neither kind moves this protein clock. This does not show that the others have nothing to do with aging. A blood-count association does not exclude aging of the blood: the loci include *TERT* and *TET2*, and eight of the fifteen were found with IEAA, which is already adjusted for blood cells. Such aging may be invisible to a clock of plasma proteins. But a causal test that mixes in the rulers can point to the wrong gene, and can hide a real effect.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) 37 loci (the 36 and *TET2*): effect on the variant's own epigenetic clock, and on protein age, with 95% intervals. Orange, rulers; blue, the rest. Dashed: an equal effect on both clocks, in standard deviations; nobody expects this. Dotted: the effect if these variants followed the published genetic correlation of the whole genome, with similar heritabilities. (B) 46 loci; horizontal, the effect predicted from the clock's own CpGs within 1 Mb. (C) Effect of each variant on epigenetic clocks with no CpG within 1 Mb, as a fraction of its effect on its own clock; bars are medians.

## The named genes

One study [3] names seven high-confidence genes. Five of them, at four loci, sit at rulers:

| Gene | Found with | The clock's own CpG | Predicted / observed effect | Effect on own clock (IEAA), years | Effect on protein age, years |
|---|---|---|---|---|---|
| *NHLRC1*, *TPMT* [2, 3] | IEAA, PhenoAge | cg22736354 | 1.15, 1.00 | 1.08 | 0.01 ± 0.04 |
| *SELP* [3] | IEAA | cg01459453 | 1.25 | 0.26 | 0.02 ± 0.02 |
| *RIPPLY3* (*DSCR6*) [3] | IEAA | cg13460409 | 1.12 | 0.29 | −0.02 ± 0.02 |
| *EDARADD* [3] | IEAA, PhenoAge | cg09809672 | 1.12, 1.00 | 0.20 | 0.01 ± 0.02 |

(± is one standard error.) The study says that its evidence for *NHLRC1*, *SELP* and *RIPPLY3* came mainly from variant effects on methylation. It does not list the CpGs, so we could not check if it tested a clock against its own parts. A sixth gene, "*ZNF373A*" on chromosome 10, may be *ZNF37A*; that region acts on two Hannum CpGs from far away. We did not assess the seventh, *PLDN*. *NHLRC1* looks well supported, because two clocks find it, but these clocks share the CpG. *TPMT* breaks down common immune drugs, so a wrong claim has a cost. [2] called the evidence mixed and asked for functional work.

Rulers can still affect health through a gene nearby. Variants near *TPMT* have links to atrial fibrillation and immune disease [2], and *SELP* and *KLF14* lie near known disease variants. That does not make them aging variants.

By our rule, GrimAge has no ruler in *cis* at this sample size; McCartney et al. found a shared signal with a GrimAge CpG at one of four loci. Its three loci have strong effects on blood (all p < 10⁻⁶⁰, post hoc), so the assumptions of a causal test are doubtful there too, as the authors of one such test said [7].

## A European reference misses rulers

We first called new African-American loci "not rulers". That was an error. The European CpG reference [8] did not contain the lead variants. At most loci it gave no prediction, and a missing entry is not a zero. At four loci it had a nearby variant to use instead, and the prediction was small and had the correct sign in only two. So a reference from another ancestry can be wrong as well as missing. With an African-American reference [9], all eight loci with a prediction have the correct sign. Seven of 28 new loci are rulers, if CpG variation is measured in African Americans; none are with European values, as we had pre-registered. One PhenoAge site (cg13509147) hardly varies in our European cohorts (SD 0.02) but varies much in African Americans (SD 0.14). One allele near it adds 2.6 years.

**Do ruler alleles explain the GrimAge difference between groups? No.** African Americans read about three years older on GrimAge in one national study of 288 people [10]. With CpG variation measured in African Americans, the different frequencies of ruler alleles predict −0.16 years [−0.82, 0.42] for GrimAge (with the registered European values: 0.05 [−0.23, 0.38]). If we also keep African-specific alleles (post hoc), it is 0.0 [−0.8, 0.8]. For the other clocks the estimates are between −0.4 and 0, but the intervals reach 1.2 years. The method uses the one best variant of 248 to 287 of 926 GrimAge CpGs. The alleles push in both directions and cancel. So they are not a reason to dismiss the GrimAge gap. They do add noise to one person's reading: an SD of 0.5 to 1.3 years in African Americans.

## What was known

McCartney et al. [1] found shared signals with clock CpGs at 20 of 49 loci, so the number of rulers is not new. Their abstract says that loci are "independent of those reported to regulate DNA methylation levels at constituent clock CpGs"; in the text this is about four loci, and later work did not use the 20. The protein-clock study [12] removed protein-clock signals that came from a single protein, which is the same idea; it left three. It also looked up its three loci in the epigenetic clocks: the *TET2* allele that raises protein age had nominally higher PhenoAge, and the *BRCA1* allele had lower IEAA. This is the closest earlier test, in the other direction. It also found a weak genetic correlation with the epigenetic clocks over the whole genome (0.17–0.19, intervals from about 0 to 0.36). So some shared signal may exist, but in weak variants and not in the strong ones that people use. McCartney et al. also found that a GrimAge score from variants over the whole genome goes with shorter parental life (p = 6 × 10⁻¹⁶ for fathers). That result is against a reading in which clock genetics never touches aging. The score uses all variants, and GrimAge contains a marker of smoking. New here: the test of the strong variants, the prediction with nothing fitted, its absence in other clocks, and what this means for named genes. A 2026 preprint [4] shows that 62% of clock CpGs have a genetic effect, and says that the effect on a clock's reading "remains to be measured". Others showed that such effects differ between ancestries [11]; we found no estimate in years.

## How we did it

**Data.** Clock GWAS in 34,710 Europeans and 6,195 African Americans [1] (median per variant in the files: about 28,900 and 5,647); variant effects on CpGs in blood from 27,750 Europeans [8] and 961 African Americans [9]; protein age [12]; parental lifespan [5]; nine blood counts [6]; clonal haematopoiesis [13]. The African-American files are inflated (lambda 1.15–1.22), so some of their 28 new loci, 19 of which have no own CpG within 1 Mb, may be false. No epigenetic-clock cohort is UK Biobank, as far as we know. We excluded the HLA region.

**Sorting.** The prediction is the sum, over the clock's own CpGs within 1 Mb, of (clock weight) × (CpG standard deviation in blood) × (variant effect on the CpG). Standard deviations come from 1,228 people in three open cohorts. If the prediction is at least half of the observed effect, the variant is a ruler. The cut-off hardly matters: the ratio was 0 or at least 0.34. At three of the 27 other loci the ratio is 0 only because the reference has no entry; without them the protein result is the same (−0.012 [−0.051, 0.027]). We merged neighbors within 3 Mb.

**Pre-registration.** We fixed tests and bets with a hash before we looked (`files/prereg`, v48–v54). The times are our own; there is no outside timestamp. A reviewer who checked in on the work proposed the protein test and the African-American reference. The table gives the main tests; **`files/SCORECARD.md` scores every bet**, including 18 that failed. Merging came after the first European result (unmerged: 19 of 51). The 8% is post hoc; the pre-registered form is Figure 1C. *TET2* was left out of the protein test in advance, because [12] already reports it.

| Test | Result | Verdict |
|---|---|---|
| **Protein age:** IEAA rulers | −2% [−8%, 4%] of an equal effect | held (no effect) |
| **Protein age:** other IEAA variants above zero | 2% [−5%, 10%] | **failed** (no effect) |
| **Protein age:** pooled; difference between groups | rulers −1% [−6%, 4%], others −1% [−6%, 4%]; p = .9 | held for rulers; **failed** for others |
| *TET2* as positive control | p = .11 | **failed**; [12] shows that its *TET2* variant is not the clock's |
| Clock signal is higher near own than other clocks' CpGs | 1.7×, 2.7×, 1.4×; GrimAge 1.07 [0.97, 1.18] | held in 3 of 4, as bet |
| Rulers are at least half of loci | 37% | **failed** |
| Predicted size and sign | slope 1.05, 21 of 21 signs (unmerged) | held |
| Rulers do not move other clocks | 0.06 against 0.47 (unmerged) | held |
| African Americans: rulers keep their sign | 16 of 16 | held |
| African Americans: other clocks | −0.005 against 0.23 | medians held; rank test p = .047 one-sided, .094 two-sided |
| Size, for CpG variants *not* chosen by the GWAS | slopes 0.81, 0.85; 0.72, 0.65 | held for IEAA, Hannum; **failed** for PhenoAge, GrimAge (bar 0.8–1.2) |
| The same predictions on the wrong clock | 11 of 12 within 0.15 | **failed** in one (−0.26) |
| **A fifth score (DNAm PAI1), second attempt†, African Americans:** size | slope 0.72 [0.52, 0.92], p = 2 × 10⁻¹² | held; but none of its ten loci is a ruler by the European reference |
| The same on three other clocks | 0.01, 0.00, 0.04 | held |
| Blood counts | 15 of 22 against 2 of 15, p = .001 | held |
| Lifespan: IEAA rulers | log hazard +0.003 per year [−0.006, 0.012] | held (no effect), but other variants showed no clear effect either |
| Lifespan: other IEAA variants | +0.008 [−0.007, 0.023], heterogeneity p = .018 | not decided |
| Variants for blood clones raise IEAA, beyond three known loci | p = .29 | **failed** |
| New African-American loci by the European reference | 2 of 4 signs | not decided (minimum 5) |
| African-American reference: three named signs; all signs | 3 of 3; 8 of 8 | held |
| African-American reference: at least 4 of 28 rulers | 0 (European SD, as registered); 7 (African-American SD) | **failed** as registered |
| Ruler alleles shift a clock by 1 year between ancestries | at most 0.32 | **failed** |

† We first registered this test on the European file. We opened it, and the slope was 0.00. Then we found that the file mixes units (next section), declared the test void, and registered it again on the African-American file, which we had not seen, with a wider bar (0.3–1.0 for 0.5–1.0).

## A units error in one source file

The deposited European GWAS of DNAm PAI1, a methylation score for a clotting protein (GCST90014291), mixes units. Its standard errors imply a trait SD of about 9 at 76% of variants and about 2,600 at the rest, with nothing between. So one or a few cohorts in small units hold almost all the weight at common variants. This would explain why the authors found a heritability of only 0.02 and could not replicate known PAI1 loci. **Do not use this file for causal analysis.** The other files that we used pass the same check (`files/code/unitcheck.py`).

## Limits

- The protein test has no positive control at a single locus. It is one protein clock in one biobank of Europeans. GWAS effects are over-estimated at their own hits, so the true limits are a little wider (upper limits 0.04 and 0.05 years, if the true effects are two-thirds of the estimates). The low ends of the published genetic correlations are not excluded.
- Protein age and epigenetic age agree little in people, too. A variant that speeds one kind of aging and not the other would look like this.
- We looked for other effects only in epigenetic and protein clocks, nine blood counts and lifespan. Two rulers (*NDUFS5*, *SCAP*) do change a blood count.
- A slope near 1 is for loci that the GWAS chose. Without that choice it is 0.65–0.85, so a prediction can be a third too large.
- "Not a ruler" does not mean "aging", and a variant can be a ruler that no reference shows. Some Hannum loci (chromosome 10) act on clock CpGs from far away.
- The studies share cohorts. Sharing cannot explain why other clocks stay still.
- A variant can also disturb the array probe itself. At 3 of 15 ruler CpGs (*SELP*, *ARHGAP22*, *CYP2J2*), a common variant within 50 bases changes the CpG's own clock about as much as the lead variant, so the effect may be a probe artifact. Illumina lists a variant in the probe for 4 of 15 ruler CpGs (27%), against 12% of all clock CpGs. It is not the general explanation. For a clock, both are measurement.

## What to do, and a prediction

Before you use a clock variant as evidence about aging, run `files/code/rulercheck.py` and drop the rulers. It takes seconds. It needs the clock's weights, the variation of each CpG in blood, and the internet. It is valid only for European data, and it says "not testable" when the reference has no entry.

**Prediction.** We found no open GWAS of DunedinPACE. With about 35,000 Europeans, one will find loci at *SYNGR1* (22:39.75 Mb, cg24268161) and *GPR133* (12:131.52 Mb, cg13586425), and neither will move GrimAge or PhenoAge (this half is already true: all p > .15). If both are absent, our account is wrong for that clock. Full list: `files/results/dunedinpace_predicted_rulers.csv`.

## References

1. McCartney et al. 2021, *Genome Biol* 22:194. 2. Mavromatis et al. 2023, *Nat Commun* 14:2236. 3. Zhang et al. 2026, *Clin Epigenetics*, doi:10.1186/s13148-026-02184-z. 4. Lim 2026, arXiv:2609.17801. 5. Timmers et al. 2019, *eLife* 8:e39856. 6. Vuckovic et al. 2020, *Cell* 182:1214. 7. Morales Berstein et al. 2022, *eLife* 11:e75374. 8. GoDMC: Min et al. 2021, *Nat Genet* 53:1311. 9. GENOA: Shang et al. 2023, *Nat Commun*, doi:10.1038/s41467-023-37961-4. 10. DeAngelis et al. 2025, *Int J Environ Res Public Health* 22:837 (abstract read). 11. Cruz-González et al. 2025, *eLife* 105343; Meeks et al. 2024, bioRxiv 2024.08.26.608843 (both read in summary). 12. Mörseburg et al. 2025, *npj Aging* 11:30; data doi:10.17863/CAM.116389. 13. Kar et al. 2022, *Nat Genet*, doi:10.1038/s41588-022-01121-z. Clock weights: biolearn 0.9.1; we do not ship those of PhenoAge and GrimAge (`files/THIRD_PARTY_NOTICES.md`).

Research tools: Claude Code; model claude-opus-5-5. To rebuild the main numbers and Figure 1 in seconds: `python files/code/quickcheck.py`. All steps: `files/HANDOFF.md`.
