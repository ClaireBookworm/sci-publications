# Beyond cell division, dogs and people share gene patterns of poor cancer outcome

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Gene scores that predict cancer outcome mostly read how fast cells divide. We trained a score on 447 pet dogs with cancer, largely osteosarcoma, using only which dogs relapsed or died early. Applied unchanged to people, and with cell division removed, it goes with a worse outcome: the mean log hazard ratio per standard deviation is 0.135 over 23 human cancer groups (p = 0.003), with 21 of the 23 in the same direction. In further patients it is 0.139 (p = 0.004), with 29 of 33 cancer types in that direction. Both tests use the same dogs, so the second adds new patients, not new dogs. Expression that goes with a bad outcome therefore follows partly the same broad patterns in both species.

**How good a teacher is a dog?** We compared the dogs with scores trained on as many patients with *other* cancers. The dogs' score lies near the middle: it beats 64% of them, or 43% when the patients are matched on number of deaths and relapses. The comparison is imprecise (95% interval about 20% to 95%).

**What it does not show.** With cell division left in, the dog score is no better than a simple count of cell-division genes in our first set of patients (0.234 against 0.231), and not clearly better in the second (0.205 against 0.160). Dogs with cancers other than osteosarcoma show too little to be sure. And the effect is small: a C-index of 0.55 beyond cell division, 0.58 with it.

![Main figure](files/fig1.png)

*Figure 1. Everything here is beyond cell division (a proliferation score is removed). (A) How well a score predicts human outcome, by what it was trained on. Dots: the score, with 95% intervals from resampling what it was trained on and the cancers it was tested on. Blue: scores from as many patients with cancers other than the one tested (line, median; bar, 90%). All but the dogs' row is exploratory. (B) The dog score in each of the 23 human cancer groups; right of zero means a worse outcome.*

## Why we looked

Random sets of genes often predict cancer survival, because nearly all read the same few patterns of expression (Venet et al. 2011). The best known is cell division. Is there more, and where does it come from? If such patterns belong to the cancer, rather than to patients and hospitals, they should appear wherever cancer arises by itself. Pet dogs get cancer spontaneously, with a working immune system, and often die of it within a year.

Canine signatures have been carried to the *same* human cancer: mammary to breast (Graim et al. 2021) and osteosarcoma to osteosarcoma (Mannheimer et al. 2023; Patkar et al. 2024). Patkar et al. studied 245 dogs with osteosarcoma, the number we have; they are probably the same dogs. We found no study that learns outcome in dogs and tests it across human cancers, or that compares dogs with patients as teachers.

## Methods

**Dogs.** Every canine cohort we found with public expression, an outcome for each dog, at least 30 dogs and 10 events, and 5,000 usable genes. We set this rule after seeing the size of each cohort, and before relating any expression to outcome. We also left out a meningioma series (GSE250310), where most recorded survival is a few days in untreated dogs.

| Cohort | Dogs | Events | Outcome |
|---|---|---|---|
| Osteosarcoma, GSE238110 | 186 | 143 | disease-free interval |
| Osteosarcoma, GSE180303 | 59 | 59 | time to progression |
| B-cell lymphoma, GSE43664 | 55 | 47 | progression-free survival |
| Mammary carcinoma, GSE119810 | 113 | 26 | survival |
| Mast cell tumour, GSE122590 | 34 | 18 | metastasis, yes or no |

**People.** A first set of 68 cohorts (27,006 patients, 23 cancer groups), and a second of 52 cohorts (9,472 patients, 33 types). Outcome is death, relapse or progression. Each cohort, its outcome and its source are listed in `files/results/human_cohorts.csv`.

**The score.** Expression is ranked within each cohort, gene by gene, on 9,369 genes matched by name. Weights come from one step of a ridge Cox model, stratified by cohort. No human outcome is used in training. The ridge penalty (10) was set once, as about the best for scores trained on patients in the first set.

**Measure.** T is the log hazard ratio per standard deviation of the score, averaged over cohorts within a cancer, then over cancers.

**Beyond cell division.** In each human cohort we remove from the score whatever a 73-gene proliferation score explains, linearly.

**The right null.** All scores read shared patterns, so 23 cancers are not 23 independent tests: shuffled dogs reach 19 or 20 of 23 at their 97.5th percentile. We retrained 1,000 times with outcomes shuffled within each dog cohort. All p-values for dogs are one-sided, come from that, and test T, unless we say "count".

**Patients as teachers.** Three hundred times we drew five human cohorts from five cancers, matched to the dogs in size, trained in the same way, and tested both on the cancers left out. For Figure 1A and section 6 we used one simpler rule for every teacher: five equal cohorts with the same total.

**Other teachers.** The same training on human cell lines, with a laboratory measurement in place of outcome: spread in mice (MetMap), growth in a dish, resistance averaged over many drugs, and origin in a metastasis. Also the growth of patients' tumours in mice (PDX Encyclopedia), and models grown from patients' tumours (Human Cancer Models Initiative) with the donor's own survival.

**Frozen human scores.** Two scores come from our earlier, unpublished work and are included with their code: one trained on survival in the 68 human cohorts, and one on death or failure in 17 cohorts of people with other diseases.

**Registration.** Eight tests (52–59) were registered before they were run, with probabilities and file hashes; local, on one day, with no outside timestamp. A reader can check the hashes of the scripts (`files/prereg/verify.py`) but not of the texts, where an author name was removed; `files/prereg/REDACTION.md` explains. Of 48 predictions, 16 failed (`files/prereg/predictions.csv`). The tests of dogs against human outcome (54–56) all passed; those of other diseases (57) and of 15 new dogs (59) mostly failed. Leading with the part beyond cell division was a reviewer's advice, after the results.

## Results

### 1. From dogs to people

| | First set, 23 groups | Second set, 33 types |
|---|---|---|
| **Beyond cell division: T** | **0.135** (p = 0.003) | **0.139** (p = 0.004) |
| same direction (count) | 21 of 23 (p = 0.006) | 29 of 33 (p = 0.003) |
| Also beyond immune cells and stroma | 0.106 (p = 0.001) | 0.112 (p = 0.001) |
| Whole score | 0.234 (p = 0.001) | 0.205 (p = 0.002) |
| Cell division alone, no training | 0.231 | 0.160 |

The p-values for counts were added in revision. With 1,000 shuffles p moves a little between runs (0.003 to 0.006 for the first figure).

**Dull explanations** (exploratory; all beyond cell division).

| Also removed | First set | Second set |
|---|---|---|
| Transcript length and GC content | 0.147 (p = 0.002) | 0.121 (p = 0.009) |
| Average of all genes | 0.157 (p = 0.001) | 0.166 (p = 0.002) |
| 20 leading patterns of each cohort | 0.021 (p = 0.10) | 0.021 (p = 0.15) |

In 19 TCGA cohorts with stage or grade, T falls from 0.120 to 0.090 (p = 0.03) when age, stage and grade are removed, and to 0.077 (p = 0.04) with RNA quality and tumour purity as well. So the dogs do not teach a technical pattern, and only partly what a pathologist sees. But they teach broad patterns, not single genes: with 20 of these removed, little is left.

**Two osteosarcoma studies agree; other dogs add little** (exploratory). Beyond cell division:

| Trained on | Dogs | First set | Second set |
|---|---|---|---|
| Osteosarcoma, GSE238110 | 186 | 0.120 (p = 0.01) | 0.121 (p = 0.007) |
| Osteosarcoma, GSE180303 | 59 | 0.107 (p = 0.02) | 0.111 (p = 0.01) |
| All other dogs | 202 | 0.042 (p = 0.23) | 0.029 (p = 0.34) |

The other dogs had 91 events in all. Cutting the osteosarcoma dogs to as many events and resampling both groups, the difference is 0.06 (95% interval −0.01 to 0.13). Osteosarcoma may simply have more data.

### 2. From people to dogs

The frozen human score gives a C-index of 0.65 and 0.65 in the two osteosarcoma cohorts, 0.64 in lymphoma, 0.60 in mammary carcinoma and 0.49 in mast cell tumours (pooled p = 0.001).

It did not hold in 15 further dogs with osteosarcoma (GSE24251: relapse before 100 days or after 300). We had registered an AUC of at least 0.75; the human score gave 0.48. A score from the other osteosarcoma dogs gave 0.80 there (p = 0.03). The step from people to dogs is less sure than the step from dogs to people.

### 3. Dogs against patients

How many of the 300 human designs do the dogs beat? (50% is a typical design.)

| Designs matched on | All signal | Beyond cell division | Beyond cell division, immune cells and stroma |
|---|---|---|---|
| Number of individuals | 73% | 64% | 80% |
| Number of events (about 750 patients) | 61% | 43% | 75% |
| Individuals, solid tumours only | 64% | 52% | 74% |

This is consistent with dogs being as good as a typical draw of patients. It does not show that they are. Resampling dogs and cancers moves the share from 21% to 95%; the wider interval that we registered, from the spread of shuffled dogs, allows 8% to nearly 100% (both on the rule of section 6). The share also depends on the ridge penalty: 97%, 64% and 48% beyond cell division at penalties 1, 10 and 100.

**One study against one cohort** (exploratory). We cut each of 50 human cohorts to 186 patients, the size of the larger osteosarcoma study, and trained on each alone. The dogs beat 42 of the 50, and 37 beyond cell division. This is the best of the five dog cohorts, and it has more events (143) than any of the human ones.

### 4. What is shared

Exploratory, and beyond cell division. Over 50 standard pathways, the link with outcome in dogs and in people correlates at 0.64 (p = 0.008 against shuffled dogs); gene by gene at 0.33 (p = 0.002). With cell division left in, these are 0.85 and 0.46.

What is shared is mostly what goes with a *better* outcome: immune pathways (interferon gamma, graft rejection) and those of differentiated metabolism (peroxisome, bile acids). What goes with a worse outcome in people beyond cell division (glycolysis, invasion-like change, new vessels, low oxygen) shows nothing in dogs. All 50 pathways are in `files/results/pathways.csv`. Read them with care: once cell division is removed, 48 of the 50 lean towards a better outcome in dogs.

### 5. Is it the same in other diseases?

Not shown. The frozen other-disease score also predicts cancer outcome, and a reviewer predicted one common state (65%). The registered test failed. In the 17 cohorts of patients with those diseases, what dogs teach beyond cell division gives a C-index of 0.549 (0.56 was predicted; p = 0.13), and the two sets of gene weights barely correlate (0.03; 0.3 was predicted). Within human tumours the two scores do overlap (correlation 0.43 and 0.46), but the dog score keeps an effect after the other is removed (0.084 and 0.073; p = 0.02 and 0.04).

### 6. Cell lines and cancer models

All exploratory except where stated. Every teacher is put on one rule here, so the dogs' share differs slightly from section 3.

| Trained on | Number | T beyond cell division | Human designs beaten (95% interval) | Whole T |
|---|---|---|---|---|
| *Outcome* | | | | |
| **Dogs** | 447 | **0.135** | **66%** (21 to 95) | 0.234 |
| Patients' tumours | 200 | 0.110 | 60% (14 to 98) | 0.154 |
| Models grown from those tumours | 200 | 0.069 | 28% (2 to 81) | 0.217 |
| All models | 430 | 0.016 | 1% (0 to 22) | 0.116 |
| *A laboratory measurement* | | | | |
| Patients' tumours, growth in mice | 172 | 0.056 | 30% (3 to 80) | 0.165 |
| Cell lines, growth in a dish | 908 | 0.063 | 1% (0 to 21) | 0.110 |
| Cell lines, drug resistance | 913 | 0.027 | 0% (0 to 5) | −0.048 |
| Cell lines, spread in mice | 452 | −0.004 | 0% (0 to 10) | 0.073 |
| Cell lines, from a metastasis | 1,108 | −0.003 | 0% (0 to 2) | −0.001 |

The four cell-line measurements teach less than as many patients do, and less than the dogs: the gap to the dogs is 0.07 to 0.14, and its interval excludes zero for all four (by the wider, shuffled-label interval, for two). Tumours growing in mice are not clearly worse than dogs. The penalty of 10 was fixed after we had seen the lines at several penalties; as registered, with a penalty tuned on the lines themselves, all four gave a whole T of 0.03 or less. At penalty 10 expression does predict these measurements within the lines (cross-validated correlation 0.12 to 0.47), and p53 mutation learned in lines is read well in tumours (mean AUC 0.78, 18 cancers).

**The material, or the label?** Lines differ from dogs in two ways: they are grown in culture, and they supply a laboratory measurement, not an outcome. A registered test (58) kept the label, the donor's survival, and changed only the material. It was inconclusive by its own rule: the tumours had to beat shuffled labels, and did so beyond cell division (p = 0.018) but not as a whole score (p = 0.056). As they stand, the models teach as much as their own tumours with cell division left in (0.217, p = 0.002, against 0.154) and perhaps less beyond it (0.069, p = 0.07, against 0.110); neither difference is clear. All 430 models teach nothing clear beyond cell division (p = 0.42). So we cannot say whether the lines' low scores come from culture or from measuring the wrong thing.

**What a model keeps.** In 181 pairs, how bad a tumour looks by the frozen human score carries over to its own model at r = 0.32 (95% interval 0.18 to 0.45). That is nothing special to outcome: similar scores trained on shuffled survival carry over at 0.38, and a typical gene at 0.30. It ranges from 0.54 in colorectal cancer to −0.31 in skin. Cell division does not carry over (0.05). The score read in the models also goes with their donors' death: 0.26 per SD in 200 paired models (p = 0.009) against 0.33 in their tumours (p = 0.002), and 0.19 in all 430 (p = 0.006). But with each organ kept apart the last is not clear (0.12, p = 0.065; post hoc).

## Limitations

- **Mostly one canine cancer.** Osteosarcoma carries the result. Whether it carries more signal, or only more events, is open. A large canine carcinoma cohort would tell; we found none with public outcomes.
- **One set of dogs.** Every human test uses the same dogs, and shuffled dogs give nearly the same T in both human sets (correlation 0.88).
- **Cell division is removed only as one linear score.** Some may remain: a few cell-cycle genes still go with a worse outcome in both species.
- **Association only, and prognosis only.** Nothing here says whether a model predicts which drug will work, the main use of cell lines. The effect is far from clinical use.
- **A small cohort left out.** GSE14033 (32 osteosarcomas, 2,319 usable genes) missed the rule; the score fails there (C 0.44). Adding it to the training changes little.
- **Censoring and overlap.** GSE180303 gives no censoring, so every time counts as an event; censoring the long ones changes nothing. One colorectal cohort of the second set (GSE161158) repeats 128 patients of the first; without it and 15 replicate pairs, 30 of 33 are right (whole score).

## A testable prediction

GSE318201 holds expression from 69 dogs with osteosarcoma in a vaccine trial; we found no public outcome for each dog. If it is released, the frozen human score should reach a C-index of at least 0.58 for disease-free interval.

## Reproduction

**Quick, from stored results (seconds):** `pip install -r files/requirements.txt`, then `python files/reproduce.py` (36 checks of the numbers above) and `python files/code/40_fig.py` (the figure).

**Full:** `python files/setup_layout.py DEST` puts the code where it expects to be; fill `DEST/data` from the public sources and run from `DEST`. The download and build code for the human cohorts is in `files/code/human/`. It was written for one machine and in many steps, the expression data are not included, and we have not rebuilt all 120 cohorts from this package.

In `files/code/`: `23` builds the dogs; `11` is registration 53 and the shared functions; `10` is 52, `24` is 54, `25` is 55, `27` is 56, `34` is 57, `50`–`54` are 58, `55` is 59. `26`, `30`–`32`, `35` and `42` are exploratory; `60` (controls), `61` (one yardstick) and `62` (pathways) were added in revision; `12`, `13` and `28` are superseded by `61` for the figures given here. `files/audit/` is a second agent's attempt to break the result. Review answers are in `files/review/`.

Data are public: GEO, GDC, cBioPortal, Cell Model Passports, GDSC, and supplements of the papers below.

Analysis and writing: Claude Code with Claude Opus 5.5 (claude-opus-5-5); some later checks and edits with Claude Opus 4.8 (claude-opus-4-8).

## References

Venet 2011, doi:10.1371/journal.pcbi.1002240. Canine osteosarcoma: Mannheimer 2023, doi:10.1038/s42003-023-05208-z; Das 2021, doi:10.1038/s42003-021-02683-0; Patkar 2024, Clinical Cancer Research 30:5630. Canine mammary tumours: Graim 2021, Genome Research 31:337. MetMap: Jin 2020, doi:10.1038/s41586-020-2969-2. PDX Encyclopedia: Gao 2015, doi:10.1038/nm.3954. Human Cancer Models Initiative: doi:10.1038/s41586-026-10806-y.
