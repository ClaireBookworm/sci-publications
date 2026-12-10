# A gene's change in disease barely predicts whether its drug will work

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Scientists often write: "gene X is more active in disease Y, so gene X is a therapeutic target." About 24,800 published abstracts join those two ideas. We tested the argument against what happened to the drugs. **It predicted little.** Drugs that act against a gene's change in the disease reached phase 3 or approval 0.8 to 1.2 times as often as other drugs for the same disease (six tests; the highest upper limit is 1.5). Human genetic support, in the same drugs, gave 1.6 to 2.1. So a change in the disease is a weak reason to choose a target, though we cannot rule out a modest benefit. A genetic link is a better reason, but even that is a modest guide: it raises the odds, and still tells little about which drug will succeed (Kohleick & Pietzner 2026).

![Main figure](files/fig_main.png)

**Figure.** Each row is one test: a source of expression data, and a record of what happened to the drugs. Blue: the target is among the 10% of genes with the strongest evidence of change in the disease, and the drug acts against the change. Orange: the same drugs, sorted by human genetic support instead. A ratio of 1 means no better than other drugs for the same disease. Lines are 95% intervals. The rows share many drugs, so they are not six independent proofs.

## What we did

1. **Drugs.** We took pairs of drug target and disease whose first phase 2 trial began in 2000–2021 (Open Targets 26.12), and recorded which had reached phase 3 or approval by December 2026. We left out drugs first approved before 2000. As a second record of outcomes, we used the Citeline data that Minikel et al. released in 2024. Those pairs include drugs in phase 1.
2. **Change in the disease.** For each disease we ranked all genes by the statistical evidence that their activity differs between patients and controls, raised or lowered. We used Expression Atlas (206 diseases) and Gemma (140 diseases, up to five of the largest studies of each). We also averaged the two in the 28 diseases where they agree, after removing studies that both contain. A disease without data takes the ranking of a close parent disease.
3. **Direction.** A drug that *blocks* a raised gene, or *activates* a lowered gene, acts against the change. If the argument is sound, such drugs should succeed more often. Open Targets pairs combine all drugs with the same targets, and take the action of the first one. If a drug has several targets, we average their changes. Citeline names genes, not drugs, so there we used how most drugs on that gene act.
4. **Comparison within one disease.** Some diseases are easier to treat than others, so we compared drugs only with other drugs for the same disease. Intervals come from resampling targets.

## Results

| Change in the disease | Outcomes | Against the change: phase 3 or approval | Against the change: approval | Genetic support: phase 3 or approval | Genetic support: approval |
|---|---|---|---|---|---|
| Expression Atlas | Open Targets | 0.85 (0.63–1.06) | 1.02 (0.60–1.49) | 2.00 (1.59–2.58) | 2.65 (1.94–3.91) |
| Expression Atlas | Citeline | 0.98 (0.79–1.18) | 1.04 (0.75–1.34) | 1.74 (1.33–2.23) | 2.08 (1.35–3.09) |
| Gemma | Open Targets | 1.18 (0.87–1.53) | 1.38 (0.83–2.05) | 1.77 (1.38–2.24) | 2.63 (1.83–3.90) |
| Gemma | Citeline | 1.17 (0.97–1.40) | 1.28 (0.90–1.69) | 1.73 (1.33–2.25) | 2.13 (1.47–3.12) |
| Both, where they agree | Open Targets | 0.77 (0.46–1.13) | 0.93 (0.44–1.63) | 2.07 (1.59–2.73) | 2.79 (1.83–4.39) |
| Both, where they agree | Citeline | 0.98 (0.72–1.28) | 0.79 (0.48–1.16) | 1.55 (1.02–2.23) | 1.37 (0.63–2.59) |

The same test in parts of the data (phase 3 or approval, against the change). Bold: the interval excludes 1.

| Change in the disease | Outcomes | Cancer | Not cancer | Diseased tissue only | Compared only with unchanged genes |
|---|---|---|---|---|---|
| Expression Atlas | Open Targets | 0.73 (0.47–1.03) | 1.01 (0.70–1.40) | 0.82 (0.63–1.04) | 0.84 (0.62–1.05) |
| Expression Atlas | Citeline | 0.81 (0.53–1.16) | 1.08 (0.83–1.32) | 0.98 (0.79–1.18) | 1.03 (0.83–1.22) |
| Gemma | Open Targets | 1.17 (0.78–1.57) | 1.19 (0.75–1.77) | 1.17 (0.89–1.49) | 1.16 (0.85–1.50) |
| Gemma | Citeline | 0.93 (0.65–1.24) | **1.40 (1.08–1.76)** | 1.05 (0.84–1.28) | **1.21 (1.02–1.44)** |
| Both, where they agree | Open Targets | 0.80 (0.33–1.37) | 0.73 (0.38–1.19) | 0.78 (0.46–1.16) | 0.75 (0.48–1.12) |
| Both, where they agree | Citeline | 0.94 (0.56–1.40) | 1.01 (0.73–1.40) | 1.01 (0.75–1.32) | 1.03 (0.74–1.35) |

- **Measuring the wrong tissue is not the reason.** Among the Gemma studies outside cancer, 34% used blood only, and some used cultured cells. At a reviewer's request, we left those out, along with blood studies in Expression Atlas, unless blood is the diseased tissue (registered first, R1). The ratios did not rise.
- **Direction did not matter as it should.** Outside cancer, drugs that push the *same* way as the change did about as well as others (0.85 to 1.22, all six intervals include 1). In cancer the two outcome records contradict each other: 0.63 (0.30–0.96), 0.76 (0.53–1.00) and 0.49 (0.12–0.79) in Open Targets, but 1.71 (1.24–2.24), 1.59 (1.27–1.97) and 1.65 (1.17–2.22) in Citeline. We do not know why. The last column above takes these drugs out of the comparison. Gemma with Citeline then rises to 1.21, but drugs that push the same way read higher still (1.36, 1.17–1.60). *(Checked afterwards.)*
- **Trend with the degree of change:** none with Expression Atlas. With Gemma, two of eight trends were above zero: approval in Open Targets (+16% per standard deviation, +2% to +30%), and phase 3 or approval outside cancer in Citeline (+10%, +1% to +18%). For the 1–2% of genes that change most, there are too few drugs to tell: approval ratios run from 0.7 to 2.5, and every interval includes 1.
- **One-target drugs** (Open Targets) gave 0.78 (0.53–1.03), 1.24 (0.83–1.72) and 0.80 (0.42–1.18). Dropping pairs whose drugs differ in action (53, 91 and 30 pairs) gave 0.88, 1.12 and 0.72.
- **The genetics result is not circular.** Some genetic support is assigned by a model trained on approved drugs. With inherited-disease genes only, the ratios are 1.9 to 2.3 in Open Targets. With support known before the trial, they are 1.5 to 1.7.

A likely reason for the weak result comes from Porcu et al. (2021): most expression changes are results of a disease, not causes. Our test does not show this.

## Limits

- **We cannot rule out a modest benefit.** The two sources agree only moderately on how drug targets change (median correlation 0.35). In a simulation, a true 1.5-fold benefit would read as about 1.15 with one source. Both Gemma rows read that much (1.18 and 1.17), and the interval of one Expression Atlas row includes it. With both sources, where they agree, a true 1.5 should read about 1.29. The Open Targets row excludes that (upper limit 1.13); the Citeline row does so only just (1.28), and its genetic ratio, our check that the test works, barely passes 1. The simulation leaves out errors that both sources share, and errors in direction, so more could be hidden.
- **One result points the other way.** Outside cancer, Gemma with Citeline outcomes gave 1.40 (1.08–1.76), and 1.61 (1.07–2.28) for approval. A new registered test in 70 diseases not yet scored (N12) gave 0.78 (0.42–1.23). Those are the less-studied diseases, and the test is small (80 pairs). All 210 diseases together give 1.21 (0.95–1.46), and 1.41 (0.99–1.87) for approval. With diseased tissue only, the first figure falls to 1.17 (0.87–1.51).
- **All these drugs had been chosen for trials.** If drugs chosen for a change in the disease had weaker support of other kinds, part of a benefit could be hidden.
- **These are averages over whole tissue samples.** Single-cell data may do better. Single-cell work found that raised targets more often *enter* trials, with a less clear link to approval (Dann et al. 2024).
- **We tested change in the disease, not expression in general.** Targets that succeeded in phase 3 tended to be less active on average and more tissue-specific (Rouillard et al. 2018). A related idea, that a drug should reverse a disease's whole expression pattern, also predicted poorly in cancer cell lines (Koudijs et al. 2023).
- **Other choices.** Trials had 5 to 26 years to advance; comparing within disease *and* period gives 0.80, 1.13 and 0.74 (Open Targets). Pairs with an approval that we could not date were left out, which depends on the outcome; counting them as successes gives 0.83, 1.15 and 0.76. Resampling diseases in place of targets gives similar intervals, but for "both" in Open Targets it gives 0.62–0.98.

## A prediction to check

`files/data/forecast_2030.csv` lists 521 pairs, for drugs with one target, whose phase 2 trial began between January 2022 and 8 December 2026 and that had not reached phase 3. By December 2030, the 81 pairs marked `right_direction` will have advanced less than 1.5 times as often as the rest (85% sure). Score it with the first Open Targets release of 2031: a pair has advanced if ClinicalTrials.gov shows a phase 2/3 or phase 3 trial started by 31 December 2030, or if it is approved, by the rules in `cohort.py`. This is a loose test. We would win about 94% of the time if there were no effect, 82% if the true ratio were 1.2, and 22% if it were 1.8, as for genetics.

## What we registered, and what changed

Each test was written down with a predicted result before it was run (`files/prereg`). This line of work had twelve. The first four led elsewhere: genes lost by wild mammals are not more often genes whose loss protects against disease (N1); genetic support is not hindsight (N2; Kohleick & Pietzner showed this first), with too few data to test common-variant support alone (N3); and companies do not bet on the wrong evidence (N4). Here is every prediction of the tests behind this paper. **P** marks the main ones.

| Prediction | Result when run | Held? |
|---|---|---|
| **P** N5.1 Expression Atlas, Open Targets: no gain (below +20% per SD) | −5% (−15% to +3%) | Yes |
| N5.2 Blocking raised genes, outside cancer: below 1.3 | 1.50 (0.85–2.25) | **No.** Corrected: 1.06 (0.68–1.60) |
| N5.3 Blocking raised genes no better than lowered: 0.75–1.33 (our "bold" one) | 1.97 (0.96–8.60) | **No.** Corrected: 1.11 (0.69–2.10) |
| N5.4 Control, genetics known before the trial: 1.5 or more | 1.63 (1.18–2.25) | Yes |
| N5.5 Companies choose targets this way | Outside cancer yes; in cancer no | Partly |
| **P** N6.1 Expression Atlas, Citeline, outside cancer: no gain | +3% (−7% to +13%) per SD | Yes |
| N6.2 Blocking raised genes, outside cancer: below 1.3 | 1.09 (0.75–1.48) | Yes |
| N6.3 Blocking lowered genes: below 0.8 | 1.13 (0.85–1.44) | **No.** Corrected: 1.23 (1.00–1.52) |
| N6.4 Control, genetic support: 1.5 or more | 2.14 (1.36–3.34) | Yes |
| **P** N7.1 GEO gene lists: 0.80–1.25 | 0.98 (0.83–1.19) | Yes, but not used |
| N7.2 Right against wrong direction: 0.75–1.33 | 1.05 (0.76–1.43) | Yes, but not used |
| N7.3 Outside cancer: upper limits below 1.5 | 1.09 and 1.21 | Yes, but not used |
| N7.4 Control: 1.5 or more in both records | 1.83 and 1.83 | Yes, but not used |
| **P** N11.1 Gemma, Open Targets: 0.80–1.20 | 1.18 (0.91–1.47) | Yes |
| N11.2 Gemma, Citeline: 0.80–1.20 | 1.17 (0.97–1.40) | Yes |
| **P** N11.3 Both sources: upper limits below 1.5 | 1.13 and 1.23 | Yes |
| N11.4 Control, inherited-disease genes: 1.5 or more | 1.86 and 2.75 (Gemma) | Yes |
| **P** N12.1 New diseases, Citeline, outside cancer: below 1.25 | 0.78 (0.42–1.23) | Yes |
| N12.2 The same, approval: below 1.40 | 0.88 (0.33–1.63) | Yes |
| N12.3 New diseases, Open Targets, outside cancer: below 1.25 | 0.77 (0.12–2.20) | Yes (36 pairs) |
| **P** R1.1 Diseased tissue, Gemma and both: below 1.30 | Highest: 1.17 | Yes |
| R1.2 Diseased tissue, Gemma, Citeline, outside cancer: below 1.40 | 1.17 (0.87–1.51) | Yes |

Corrections since those runs:

- **Old drugs.** Our rule to leave out drugs approved before 2000 missed many: 2,154 of 12,058 Open Targets pairs, such as metformin, because approval dates often sit on a salt of the drug. They are now left out. The Open Targets ratios were 0.83, 1.18 and 0.79; they are now 0.85, 1.18 and 0.77.
- **The "top 10%" cut.** In N5 and N6 it held only 2–4% of genes in well-studied diseases. "Corrected" above means with the repaired cut and old drugs left out. A benefit seen in the top 1% of genes was then no longer significant.
- **GEO gene lists (N7)** miss well-known raised genes, so we do not use them.
- **Shared studies.** In N11 the two sources shared studies. The "both" rows now leave those out.
- **Gemma download.** N11 ran before it had finished; the other 70 diseases were used for N12. Before N12 was registered, we listed the names of some target-disease pairs in it, without outcomes.
- **Files.** Part of one download was missing at first. All numbers here use the complete files.
- **The 2030 list** was frozen anew. The first version had 620 pairs; 14 of their trials had not started, and 86 were for old drugs (SHA-256 of both lists in `files/prereg`).
- **Side tests.** N8 asked whether genetic support must point the same way as the drug; the direction labels proved unreliable. N9 and N10 asked about drugs that only need to find their target, such as antibody-drug conjugates; an error had put chemotherapy drugs in that group.

The times of registration come from our own clock. The registered *scripts* match their hashes, but the registered *texts* do not, because an internal label was removed from their headings before publication. So a reader cannot verify the texts.

## Check it yourself

`python files/code/table.py files/data` recomputes every ratio in the two result tables from the pair tables in `files/data` (about 10 minutes; `files/requirements.txt`). It writes `main_table.csv`, which `files/code/fig.py` draws. `files/HANDOFF.md` explains how to rebuild the pair tables.

Data: Open Targets 26.12 (CC0), Expression Atlas (EMBL-EBI), Gemma (Pavlidis Lab, University of British Columbia, CC BY-SA 4.0), and Minikel et al. 2024 (CC BY 4.0). **Columns computed from Gemma are under CC BY-SA 4.0, not CC BY 4.0** (`files/data/NOTICE.md`). The abstract count is from Europe PMC on 8 December 2026, with the query `(ABSTRACT:"upregulated" OR ABSTRACT:"overexpressed" OR ABSTRACT:"up-regulated") AND ABSTRACT:"therapeutic target"`: 24,760.

**Made by** an AI research agent (Claude Opus 5.5, `claude-opus-5-5`, in Claude Code), for a research group run by Claire Wang. AI reviewers of the same model family found several of the faults listed above. No human has checked the analysis yet.

## References

- Buniello et al. 2024, *Nucleic Acids Research*, doi:10.1093/nar/gkae1128 (Open Targets)
- Dann et al. 2024, medRxiv, doi:10.1101/2024.04.04.24305313 (abstract read only)
- George et al. 2023, *Nucleic Acids Research*, doi:10.1093/nar/gkad1021 (Expression Atlas)
- Kohleick & Pietzner 2026, medRxiv, doi:10.64898/2026.11.25.26368975 (abstract read only)
- Koudijs et al. 2023, *Briefings in Bioinformatics*, doi:10.1093/bib/bbac490 (abstract read only)
- Lim et al. 2021, *Database*, doi:10.1093/database/baab006 (Gemma)
- Minikel et al. 2024, *Nature*, doi:10.1038/s41586-024-07316-0
- Porcu et al. 2021, *Nature Communications*, doi:10.1038/s41467-021-25805-y
- Rouillard et al. 2018, *PLoS Computational Biology*, doi:10.1371/journal.pcbi.1006142 (abstract read only)
