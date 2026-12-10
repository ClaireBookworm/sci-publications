# Protein AI models know the family, not the member

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

The same mutation, at the same place, can ruin one protein and spare its close relative. Do AI models know which? We compared 1,159 pairs of related human protein domains (304 domains, 38 families), in which nearly every mutation has been measured. **Asked whether a position is more sensitive in one protein than in its relative, 11 models score 0.05 to 0.19 (rank correlation). Half of the lab measurements predict the other half at 0.64.** On the usual question, which positions of a protein are sensitive, the same models score 0.31 to 0.73. They have learned what a protein family tolerates, and little about what makes each member different.

![For 11 models, rank correlation with the measurements on two questions](files/fig_main.png)

**Figure.** Blue: the usual question. Orange: the difference between two relatives at the same position. Hollow: the same, after scaling model scores as we scaled the lab's. Lines are 95% intervals. Twins: the average, and the five comparisons behind it.

For example, changing one leucine to tryptophan destroys the homeodomains of MSX1 and MSX2, while those of SIX1 and SIX2 keep 89% and 79% of their normal level. (This is an extreme case, and several models get it right.)

## The test

A model can score well by learning which residues a family accepts at each position. Such a model gives relatives the same answer. So we compare only positions where two relatives (30–90% identical) have the same residue, and only the same replacements. What differs must come from the rest of the protein.

The measurements are from the [Human Domainome](https://doi.org/10.1038/s41586-024-08370-4): how much of each mutated domain survives in yeast cells. We rank the scores within each domain and average the replacements at each position. Relatives are much alike: they agree at 0.72 on which positions are sensitive. The test is about the rest.

| Could it be something else? | Result |
|---|---|
| **Shared lab error?** | No. Where both relatives have a near-identical twin, the twins' difference, measured separately, predicts theirs at 0.65. The best model reaches 0.23 on those pairs. This is five comparisons (0.53 to 0.80) in three families |
| **Only this kind of measurement?** | Probably not, but the check is small. In six pairs also measured by [resistance to proteases](https://doi.org/10.1038/s41586-023-06328-6), that difference predicts ours at 0.33 for single mutations; no model averages above 0.20. Five of the six pairs come from four SH3 domains |
| **One protein is simply more fragile?** | No. After fitting each family with one set of mutation energies, where members differ only in overall stability: lab 0.64, best model 0.18 |
| **A few big families?** | No. Four families supply 68% of the pairs, but with every family counted equally: lab 0.64, models −0.01 to 0.16 |
| **Different scales?** | No. With model scores ranked like the lab's, AlphaMissense rises from 0.08 to 0.15. The others change by 0.01 or less, and the range stays 0.05 to 0.19 |
| **Can several models together do it?** | A little: averaging three gives 0.23 |

## Better and bigger models

- **Better models tend to do better here too, but none passes 0.2.** Across the 11 models the two scores rise together (rank correlation 0.55, 0.30 to 0.79; 0.40 after scaling).
- **Still, the usual score can rise without this one.** Trained on lab data from other families, a model beats ESM2-150M by 0.19 (0.14 to 0.23) on the usual question, and by nothing here (−0.01, −0.04 to 0.03).
- **Size helps at first, then stops.** ESM2 scores 0.05 with 8 million parameters, 0.12 with 35 million, 0.19 with 150 million, 0.16 with 650 million and 0.12 with 3 billion. The rise is clear (0.14, 0.09 to 0.18). The fall is less so: −0.07 (−0.11 to −0.02) if we resample domains, −0.05 (−0.12 to 0.01) if families. [Hou et al. (2025)](https://doi.org/10.1101/2025.04.25.650688) reported such a decline for ordinary prediction.

## Do models know function better than stability?

The small sets we have cannot tell. Scores by position, for four language models (ESM2 with 150M, 650M and 3B, and ESM-1v):

| Measurement | Pairs (proteins) | Lab | Lowest model | Highest model |
|---|---|---|---|---|
| Kinase activity | 5 (5) | 0.66 (0.43 to 0.82) | 0.12 (−0.05 to 0.28) | 0.25 (0.13 to 0.47) |
| Kinase abundance | 9 (5) | 0.77 (0.63 to 0.88) | 0.02 (−0.22 to 0.44) | 0.16 (−0.09 to 0.62) |
| PDZ binding | 8 (5) | 0.73 (0.51 to 0.90) | 0.14 (−0.12 to 0.37) | 0.31 (−0.05 to 0.57) |
| PDZ abundance | 5 (4) | 0.72 (0.57 to 0.94) | 0.29 (−0.09 to 0.81) | 0.38 (0.19 to 0.55) |

The highest score, 0.38, is for abundance, not function. Intervals resample proteins. These relatives are more distant (20% identical or more).

## Why it matters

- **Report this "swap test" beside the usual score.** The usual score alone does not show whether a model knows the individual protein.
- **A variant score is mostly a family score.** Give ESM2-650M the *wrong* relative's sequence, and its accuracy on single mutations falls only from 0.45 to 0.42. Part of this is biology, since relatives are alike, but the lab loses more: a near-twin's measurements predict a protein's at 0.72, a relative's at 0.57.
- **Next prediction:** a model trained on other members of the *same* family will pass 0.35.

## What we predicted

We registered predictions in five rounds (`files/prereg`) on one day, by our own clock. A pilot on 89 other domains came first and is left out of every number here; it had asked three other questions. **The registered test compared single mutations.** Averaging by position, the fragility test and the kinases were proposed by an AI reviewer after that result; the twin test was ours, also after. On single mutations the gap is the same: ESM2-650M 0.10 (0.08 to 0.12), twins 0.33 (0.21 to 0.39).

| | Prediction (confidence) | Result | |
|---|---|---|---|
| Kill rule | Near-twins agree at least 0.08 better than relatives | 0.15 better | passed |
| S1 | ESM2-650M above 0, below 0.20 (80%) | 0.10 (0.08 to 0.12) | held |
| S2 | Near-twins agree at 0.65 or more, relatives at 0.55 or less (65%) | 0.72; 0.56 as registered | **wrong** |
| S3 | ESM2-650M explains under 8% of the repeatable difference, over 20% of the shared effect (65%) | 3% and 32%; 5% (3 to 14) with another noise estimate | held |
| S4 | ESM2-3B at most 0.02 above 150M (80%) | 0.03 below | held |
| S5 | AlphaMissense below 0.10 (70%) | 0.05; 0.09 after scaling | held |
| S6 | ProteinMPNN beats ESM2-650M (45%) | 0.10 each | tie |
| S7 | A relative's scan predicts a domain better than ESM2-650M (60%) | 0.57 and 0.45; ProteinMPNN also 0.57 | held |
| S8 | The protease difference beats ESM2-650M (65%) | 6 of 6 pairs; 0.33 and 0.11 | held |
| L1 | Trained on other families: usual score 0.62 or more (75%), difference below 0.22 (70%) | 0.66 and 0.12 | held |
| L2 | Differences are larger where more 3D neighbours differ (65%) | 0.08 (0.05 to 0.11) | held |
| D | Trained on differences: above 0.25 (35%), above 0.18 (60%) | 0.14 (0.12 to 0.16) | **both wrong** |
| V1 | After the fragility fit: lab 0.5 or more, models below 0.25 (75%) | 0.64; at most 0.22 | held |
| V2 | Families equal: models below 0.20 (85%); 3B no better than 150M (50%) | at most 0.13; −0.02 (−0.06 to 0.01) | held |
| V3 | Below 0.30 by position: Potts (75%), ThermoMPNN (70%) | 0.17 and 0.18 | held |
| K1 | Kinase activity: lab above 0.5, models below 0.25 (60%) | 0.66; 0.246, or 0.28 without weighting by positions | held, barely |
| K2 | Kinase abundance: the same (65%) | 0.77; 0.16 | held |
| K3 | PDZ binding: the same (60%) | 0.73; 0.31 | **wrong** |
| K4 | A model above 0.40 on activity or binding (10%) | no | no |

About D we had promised to say: below 0.18, **the missing part cannot be learned from these inputs with this much data.** Training on differences did no better than averaging three untrained models (0.14 on the same pairs).

## Limits

- **Mostly abundance, of small domains, in one assay.** AlphaMissense and ESM2 were built to predict more than that.
- **The size of the gap is less certain than its existence.** The lab halves share an assay, and the twin and protease checks are small.
- **Not every model.** The Potts model covers the seven families with most pairs. We did not test the newest models, or those that read an alignment for each protein.
- **ThermoMPNN was trained on stability data** that include relatives of some of these domains, which could only help it.

## Related work

The Domainome authors showed that mutation effects are largely shared within families, and that relatives' data predict them well; we ask about the rest. [Kolchina et al. (2026)](https://doi.org/10.64898/2026.02.17.706292) and [EpistasisBench](https://neurips.cc/virtual/2026/poster/139274) report that models fail on interacting *combinations* of mutations; [Nambiar et al. (2025)](https://doi.org/10.1101/2025.09.14.676130) that they capture some interactions. Our low but positive scores fit both. We use single mutations in natural proteins, so ways of scoring combinations are not at fault. [EVmutation](https://doi.org/10.1038/nbt.3769) introduced the Potts model to capture such context. Of these three 2025–26 papers, and Hou et al., we have read only the abstracts.

**Check the numbers:** `python files/code/quick.py` (seconds, no downloads). Full rebuild: `files/HANDOFF.md`. Reply to reviewers: `files/review/AUTHOR_RESPONSE.md`.

**Made by** an AI research agent (Claude Opus 5.5, `claude-opus-5-5`, in Claude Code), for a research group run by Claire Wang. No human has checked the analysis yet.
