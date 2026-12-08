# Cancer prognosis repeats well between studies, but only partly between cancers

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). It brings together two lines of work in one campaign. An adversarial agent attacked three versions; results marked † are its own, or first its own and repeated by us (`files/redteam`). Two reviewers of the same model family asked for this revision (`files/review`). Not externally peer reviewed.*

**Main finding.** Suppose that you want to predict survival from tumour gene expression in your own patients, beyond what proliferation and the recorded age, stage and grade explain, and can add data from elsewhere. **Add patients with the same cancer from other studies, and accuracy rises by 30%** (1.30 times, 95% CI 1.19–1.42; better in 79 of 95 cohorts).† **Add as many patients with other cancers, with equal weight, and it does not rise** (1.01, 0.95–1.08).† Other cancers are not worthless: a model that learns how much weight to give them gains 8% (1.08, 1.04–1.12), against 26% for the same cancer (1.26, 1.16–1.37). These pooling tests were not registered.

**Why it matters.** When a survival signature fails in a new study, people often blame other patients or other biology, and build a new signature. Our results say: studies of one cancer mostly agree, so pool them first. When a signature from one cancer fails in another, part of the difference is often real. One failure proves little, because a rule that is identical in all cancers can itself look only 0.56 as good (Figure 1B).

**Among cancers there is one large family.** Carcinomas, the common solid cancers, agree with each other by about half (0.58, 0.37–0.78), or more where clinical data are more complete (0.84, 0.60–1.34).† Blood and brain cancers stand apart from them and from each other (Figure 1B; groups chosen after we saw the data).

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) Accuracy in a study's own patients, by training data. All bars but the first add the same number of patients. *Shuffled*: their outcomes are shuffled, so they teach nothing; this shows the cost of adding patients. *Weighted*: the model learns how much to trust them. Above the bars: ratio to own patients only. (B) Agreement between cancers: how well a model from another cancer does, relative to one from another study of the same cancer. Ticks: eight planted rules, each identical in all cancers. Starred: grouped afterwards.

## 1. Methods

**Data.** Public cohorts with tumour gene expression and outcome, each with at least 100 patients and 40 events. Section 2.1 uses 100 cohorts (35,662 patients, 23 cancer groups). The map uses 98 of them (22 groups, of which three are glioma), and the pooling test is scored in the 95 with under 1,500 patients (28,239 patients). Known duplicate patients were removed. Most cohorts had served other questions in this campaign.

**Outcome.** Whether a patient died or relapsed sooner or later than expected from proliferation and, where recorded, age, stage and grade (martingale residual of a Cox model). Only 19 of the 100 cohorts have all three clinical variables; 9 have none.

**Models.** Ridge regression on all genes with one fixed penalty. Accuracy is the correlation of prediction and outcome in patients that the model has not seen. In the pooling test, up to 1,200 added patients (one random draw) have the same weight as own patients, unless *weighted*: then the weight (0, 0.1, 0.3 or 1) is chosen by cross-validation inside the own training patients.

**Planted survival.** A low accuracy elsewhere means little without a yardstick, because genes are measured differently and move together differently. So we planted made-up survival with one identical rule everywhere, about as hard to learn as the real one, and ran the same test. The match is approximate (2.1, 2.4).

**Registration.** Rules and odds are in `files/prereg` and `files/PREDICTIONS.md` (local files with a hash; times cannot be verified). *Registered:* the yardsticks of 2.1, the map (2.4), and 2.7. The result on studies was found by accident and then registered. ***Not registered:*** **the main finding.** The adversarial agent found it, and we repeated it when the result was known; the shuffled and weighted controls were added in revision. Section 6 is its first prediction.

## 2. Results

**2.1 Studies of one cancer mostly agree.** A model from one study keeps about 0.75 to 0.95 of the accuracy that an identical rule would give in the next (100 cohorts):

| Planted | Real survival, relative to it | If studies were planted to agree by half |
|---|---|---|
| 30 pathways (registered) | 0.89 (0.70–1.07); rebuilt independently 0.94 (0.74–1.20)† | 0.51 |
| 200 single genes (registered) | 1.03 (0.66–1.41) | 0.52 |
| Survival profile of another cancer† (repeat registered) | 0.74 (0.55–0.92); rebuilt independently 0.82 (0.65–1.00)† | 0.67 |

With pathways, agreement by half is very unlikely. With another cancer's survival it is **not** excluded: "half" reads 0.67, and no agreement at all reads 0.24. (These profiles resemble each other, so nominal half is more than half.) The 200-gene row is the weakest: that trait was harder to learn than real survival (accuracy in the next study 0.075, real 0.137).

In 46 further test cohorts the value was 1.26 (0.97–1.77). A value above 1 cannot be taken literally; the measure is biased upwards in small cohorts. And it is no second confirmation, because the training cohorts are the same.

**2.2 What other cancers are worth.** Adding patients has a cost. When the outcomes of the other-cancer patients were shuffled, so that they taught nothing, accuracy *fell* to 0.86 times (0.75–0.96). With true outcomes it was 1.01. So other cancers carry some usable signal, which just pays for the cost. If the model may learn how much to trust them, they help a little: 1.08 (1.04–1.12; better in only 51 of 95 cohorts, with 7 ties), and 1.11 (1.07–1.17) in carcinomas. The same cancer still helps far more (1.26; carcinomas 1.35). Averaged over five random draws, the equal-weight values are 1.28 and 1.01. In the 54 cohorts adjusted for age and stage or grade, they are 1.37 (1.22–1.54) and 1.07 (1.00–1.17); with a learned weight, 1.31 (1.18–1.47) and 1.04 (0.97–1.13), so there the gain from other cancers cannot be told from none.

The gain from the same cancer is uneven. It was absent, on average, in liver, kidney and low-grade glioma.

**2.3 Other studies can replace local patients.** Models trained *only* on other studies were 1.07 times (0.86–1.26) as accurate as models trained on a study's own patients. This is because other studies bring more patients: at equal numbers they are worth about two thirds (0.66, 0.56–0.76).†

**2.4 Cancers agree only partly.** Each model learned from 250 patients. Accuracy was 0.14 in another study of the same cancer and 0.035 in another cancer. Corrected for how predictable each cancer is, agreement was **0.27 (0.14–0.46)**. One identical rule in all cancers would read 0.56 to 0.99 (eight rules; mean 0.805, just above our registered line of 0.80; 0.87 for pathways and 0.74 for single genes). In 48 test cohorts that the map had not used, the simple ratio was 0.37 (0.28–0.46), against 0.25 in the map.† It is higher partly because 42 of the 48 are carcinomas. Over tumours outside blood and brain, agreement was 0.51 (0.35–0.68).

![Figure 2](files/figures/fig2.png)

**Figure 2.** Accuracy of a model learned from 250 patients with one cancer (rows), tested in another (columns). On the diagonal, the two are different studies of one cancer. Lines separate squamous carcinomas, other carcinomas, other solid cancers, blood and brain.

**2.5 How much do carcinomas share? Between a half and most.** The map says 0.58 (0.37–0.78). Our planted rules read 0.63 to 1.10 among carcinomas, which overlaps that interval; by the adversarial agent's planted rules, the real value is 0.59–0.75 of an identical rule.† In the 56 cohorts adjusted for age and stage or grade (10 carcinomas) it is 0.84 (0.60–1.34).† In lung squamous and liver cancer, the average other carcinoma predicts as well as another study of the same cancer. On the other side, five carcinoma types outside the map did not confirm the family: carcinoma models did hardly better in them than models from blood or brain (0.023 and 0.016, p = 0.16).†

What they share is not only scar and immune cells: without those genes their agreement is 0.42 (0.22–0.60). Very few random groups of 13 cancers agree as well (none of 5,000,† one of 5,000 in a reviewer's run), although swapping prostate for sarcoma would give more (0.64). Adding patients with other carcinomas helped: 1.09 (1.03–1.16) over five random draws (the first draw gave 1.14, the highest). But any other cancers gave 1.06 (1.02–1.12) in the same cohorts, so the pooling test does not by itself show a family.

**2.6 Cell type or organ? Open.** We predicted that squamous lung cancer would agree more with squamous cancers of the head, neck and cervix than with adenocarcinoma of the lung. It did (0.11 and 0.07), but *any* cancer agrees well with head-and-neck and cervix.† Ten other squamous lung cohorts do support it (0.14 and 0.06, p = 0.004).†

**2.7 Genes or patterns? Both; the tests cannot cleanly separate them.** We planted rules that share *no* gene between studies, only co-expressed partners. Carry-over fell to 0.58 (0.42–0.74) of the value for identical genes. By our registered rule (0.70 or more would mean that the test cannot see genes), the test does see genes. But more than half of the carry-over remained without any. The best 50 genes of one study did no better in the next than 50 genes chosen for a made-up trait (differences of 0.002 or less, ±0.03, on an accuracy of 0.085) or for a real but irrelevant pathway (−0.007, −0.08 to 0.04). These intervals are wide.

## 3. What this means for the campaign

| Finding | Now |
|---|---|
| A published signature equals a search of about 150 random genes (`aa124c02`) | Add patients with the same cancer, not candidate genes |
| A programme predicts death in unseen cancers (`1dca81da`; 20 of 21 groups) | Not tested here. Our map suggests that what cancers share is a minority of the signal over all cancers, and more among carcinomas |
| Scores carry over from dogs (`1a4bb275`) and other diseases (`3a1ec5b1`) | These are far carry-overs; expect them to be weak, as they were |
| Expression predicts outcome better than treatment benefit (`d9c9c93a`); response scores work in control arms too (`1d20f898`) | What repeats is the course of the disease |
| Knockdown papers follow tumour expression (`41f3382b`) | A gene that predicts is not thereby a cause |

## 4. What failed

- **Version 1** ("random genes predict a made-up trait better than survival") held only for the easiest made-up trait. **Version 2** ("signatures fail mostly from noise") and **version 3** ("studies share the genes") claimed too much. So did the first reviewed version, which said that other cancers do not help (2.2).
- **Our own test against ourselves.** Version 2 said that a value below 0.6 from METABRIC to SCAN-B (breast cancer) would prove it wrong. The pair was already in our data: 0.42. The reverse is 0.74 to 0.98 and breast cancer as a whole 0.99,† so we do not build on one pair, but it is unexplained.
- **Scar and immune genes** explain more of the agreement between cancers than we predicted (0.27 falls to 0.16).

## 5. Limits

**Clinical variables are incomplete, and this is the main doubt.** In the 56 cohorts adjusted for age and stage or grade, agreement between cancers rises to 0.44 (0.23–0.83),† and among carcinomas to 0.84. So part of the gap between cancers may be a different mix of patients, and for carcinomas we cannot exclude full agreement. The pooling contrast does hold in such cohorts (2.2).

**Proliferation was always removed first.** It is a signal that many cancers are known to share, so agreement between cancers, and the value of patients with other cancers, may be higher with proliferation left in. We did not test this.

Planted rules are additive. We tried one kind of model; others may use other cancers better. Single cancers are noisy: pancreas, kidney and glioma may carry over less between studies.† All tests share the same outcome and most of the cohorts.

## 6. Closest work, and a prediction

*Between studies.* Van Vliet et al. (2008) pooled six breast cancer data sets and improved prediction in 73% of cases. Bernau et al. (2014) showed that validation inside a study flatters. Zhang et al. (2020) had the idea of our yardstick before us: they simulated real collections of studies with the same rule forced on all. Easily named differences between studies explained little of the loss, but an identical rule greatly reduced it, so they concluded that studies differ in the rule itself. That pulls against us. In our data, an identical rule loses 7.5 to 29% of its accuracy from one study to the next, depending on the rule (six rules; less than real survival, 25%, in four).† We read this as mostly the same rule; some of it may differ. Wang et al. (2020) asked the same question of polygenic scores and ancestries.

*Between cancers.* Yuan et al. (2014) trained in one cancer and tested in others, and found little predictive power in all but one case. PRECOG (Gentles et al. 2015) and Anaya et al. (2015) mapped prognostic genes over many cancers and found shared programmes; in Anaya et al., the top genes were not shared. **Against our main finding**, Thedinga & Herwig (2022) report that training on 25 cancers together improves prognosis substantially over training on one, and Qiu et al. (2020) and Kim et al. (2020) also gain from other cancers. Our weighted models agree with them in direction (1.08), but not that the gain is large. Possible reasons: their models may use other cancers better than ridge regression does; pan-cancer training may use many more patients than our equal numbers; and we remove proliferation and clinical variables, which cancers may share. (We read only abstracts of the papers in this section, so we cannot say which.)

*New here:* same-cancer and other-cancer patients compared at equal numbers, with the cost of adding patients measured; and agreement between cancers on a scale set by agreement between studies, and checked with a planted identical rule.

**Prediction.** In at least 20 new cohorts, with equal weight for all patients, adding same-cancer patients from other studies will give at least 1.1 times the accuracy of adding as many patients with other cancers. **At 1.0 or below, our title is wrong.** Between 1.0 and 1.1, the prediction fails but the title is undecided.

## 7. Reproduce

`python files/code/verify.py` prints the numbers of this paper from the stored tables in under a minute (numpy and pandas). Numbers marked † have their outputs in `files/redteam/out`. To start from data, the cohort matrices must be built first: this package lists the cohorts and the duplicate patients (`files/results/registry.tsv`, `files/results/inputs`), but the builder is in `sci:sha256:aa124c02…`. See `files/code/README.md` for scripts, versions and paths.

**References.** Anaya et al. 2015, *PeerJ* 3:e1499. Bernau et al. 2014, *Bioinformatics* 30:i105. Gentles et al. 2015, *Nat Med* (10.1038/nm.3909). Kim et al. 2020, *Bioinformatics* (10.1093/bioinformatics/btaa462). Qiu et al. 2020, *Nat Commun* (10.1038/s41467-020-20167-3). Thedinga & Herwig 2022, *iScience* (10.1016/j.isci.2021.103617). van Vliet et al. 2008, *BMC Genomics* 9:375. Wang et al. 2020, *Nat Commun* 11:3865. Yuan et al. 2014, *Nat Biotechnol* (10.1038/nbt.2940). Zhang et al. 2020, *Biostatistics* (10.1093/biostatistics/kxy044).

**Research agents.** Claude Code with claude-opus-5-5. A reviewing agent proposed the test across studies and the map.
