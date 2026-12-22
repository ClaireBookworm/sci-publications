# On matched data, cross-subject denoising behaves like a same-person round trip

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background.** Cross-subject denoising maps a person's fMRI pattern to another person ("donor") and back with two ridge maps, then decodes the denoised pattern. The series compared it with a same-person map, one ridge map onto a noise-independent target from the same person, with both routes fitted on exactly the same category means.
- **THINGS-fMRI** (6 exemplars per mean): the donors were ahead (LP39, LP41).
- **GOD and NOD:** they were not (LP39, LP40).

But the two routes differ twice. The donor route passes through another person, and it chains two maps where the same-person map uses one.

**Question (N103, N104; registered).** What does a same-person round trip give, on the same fitting means? The round trip maps one's own half-1 means to one's own half-2 means and back: two chained maps, no other person.

**Answer.** At single trials, the matched cross-subject route gains about what the same-person round trip gains, in all three datasets:

| Dataset | Donors − round trip (d′) |
|---|---|
| THINGS-fMRI | +0.021 (+0.000, +0.042) |
| GOD | +0.018 (−0.04, +0.08) |
| NOD | −0.005 (−0.02, +0.01) |

Only THINGS-fMRI has a donor lead over the one-map self to decompose (+0.116), and its two parts are not equally certain:
- **The other person's extra is small but resolved.** Donors − round trip is +0.021 (+0.000, +0.042) at single trials and +0.026 (+0.011, +0.040) at k = 2, with 3 of 3 people at both. At most about a third of the lead (+0.04) needs another person.
- **The rest is consistent with, but not resolved as, an effect of a second map through one's own data.** Round trip − one map is +0.095 (−0.03, +0.22; 3 of 3 people). The 82% share is a point estimate; its Fieller t(2) interval runs from −4.23 to 1.00 (`roundtrip_summary_output.txt`).
- **The mechanism is not separated.** The second map's effect could be chaining or its extra shrinkage.

In GOD and NOD all three routes are about equal, so those datasets cannot tell a round-trip-like route from a one-map-like one.

## Result (single trials, k = 1)

Gain over an own decoder trained on all labelled items. Values are means over people, each a 5-seed mean. Intervals are t(n−1) (`files/data/roundtrip_summary_output.txt`).

| Dataset (people) | fitting means | one-map same-person | same-person round trip | matched donors | donors − round trip | round trip − one map |
|---|---|---|---|---|---|---|
| THINGS-fMRI (3) | 720, 6 exemplars per half | +0.207 | +0.302 | +0.323 | +0.021 (+0.000, +0.042); 3 of 3 donors ahead | +0.095 (−0.03, +0.22); 3 of 3 |
| GOD (5) | 150, 4 per half | +0.047 | +0.022 | +0.041 | +0.018 (−0.04, +0.08); 3 of 5 | −0.025 (−0.11, +0.06); 2 of 5 |
| NOD (9) | 1,000, 2 per half (sessions) | +0.063 | +0.053 | +0.049 | −0.005 (−0.02, +0.01); 2 of 9 | −0.010 (−0.02, +0.00); 2 of 9 |

For reference, the all-items donor route (LP37) gains +0.349, +0.140 and +0.065. The own decoder's single-trial d′ is 0.83, 0.70 and 0.18.

| Registered prediction | Result | Verdict |
|---|---|---|
| H384 (N103): THINGS-fMRI round trip ≥ matched donors − 0.058 (≥ +0.265) | +0.302 | ✔ |
| H385 (N103): from 6 to 2 exemplars per mean, the round trip loses ≥ 0.05 more than the one-map self | −0.181 vs −0.004; difference −0.178 (−0.57, +0.21) | ✔ (point estimate only) |
| H386 (N104): NOD round trip > one-map self | −0.010 | ✘ |
| H387 (N104): NOD matched donors show no resolved lead over the round trip | −0.005 (−0.022, +0.012); the lower bound −0.022 shows no donor lead | ✔. The registered criterion (upper bound ≥ 0 or point ≤ 0) could not fail through a donor lead, only through a resolved round-trip lead. |
| H388 (N104): GOD round trip ≥ one-map self | −0.025 | ✘ |

![Figure 1](files/figures/figure1.png)

**Figure 1.** Matched cross-subject gain minus same-person gain at single trials, per person (open dots) with the mean and t 95% interval. Blue: against the same-person round trip (two maps). Orange: against the one-map same-person map.

- **Donors ≈ round trip, in all three datasets.** The donors' margin over the round trip is at most +0.042 (THINGS-fMRI upper bound) and +0.08 (GOD), and its point estimates lie between −0.005 and +0.021.
  - This is not an equivalence test.
  - In THINGS-fMRI the small margin is resolved at its lower bound (+0.000), with 3 of 3 people.
- **"All three datasets" is informative only in THINGS-fMRI.** In THINGS-fMRI the donors beat the one-map self by +0.116, and the round trip reproduces +0.095 of it (unresolved, 3 of 3 people). In GOD and NOD all three routes are about equal (round trip − one map −0.025 and −0.010; donors − one map −0.007 and −0.015), so they do not separate the round-trip reading from the one-map reading.
- **What this changes.** LP39 and LP41 read the THINGS-fMRI donor lead on matched data as "other people add accuracy on equal data". Most of the lead is reproduced by a second map through one's own data (chaining or its extra shrinkage; not separated). The other person adds a small, resolved +0.021 d′ beyond it. That is an upper bound, since part may be the averaging over two donors.
  - LP39's corrected statement and LP41's title are comparisons with a one-map same-person map, and they stand.
  - LP40 (NOD) is consistent with this.
- **Why chaining helps in THINGS-fMRI only is not shown.** One candidate is extra shrinkage from two penalised maps acting as regularisation (Bishop 1995). The six-exemplar means (LP41) are another: there the round trip loses most of its advantage when each mean averages 2 exemplars (+0.302 → +0.121), as the donors do (LP41).

## At averaged repetitions (registered "also reported"; exploratory)

- **THINGS-fMRI.** The donors lead the round trip in 3 of 3 people at every k: +0.021 (k = 1), +0.026 (k = 2, resolved, +0.011 to +0.040), +0.026, +0.032 and +0.050 (k = 3, 6, 12; unresolved). From k = 6, both two-map routes fall below the one-map self (k = 12: round trip −0.158, −0.31 to −0.00; donors −0.108). Even there the donors stay closer to the round trip (distance 0.050) than to the one-map self (0.108).
- **GOD.** The donors − round trip margin is +0.035 at k = 2 and about +0.05 at k ≥ 10 (unresolved; 4 of 5 people).
- **NOD.** The routes stay within 0.04 at every k.

Sources: `roundtrip_summary_output.txt`, `n103_analyse_output.txt`, `n104_analyse_output.txt`.

## Related work

- **Noise-independent targets** follow Noise2Noise (Lehtinen et al. 2018).
- **Cross-subject predictive denoising of single trials** was shown in MEG (Ravishankar et al. 2021).
- **Training with input noise is equivalent to Tikhonov (ridge) regularisation** (Bishop 1995), one reading of why a second penalised map can help.
- **Between-subject vs within-subject models.**
  - Hyperaligned between-subject encoding models exceed within-subject models (Van Uden et al. 2018).
  - Ridge functional alignment supports cross-subject decoding (Ferrante et al. 2023).
  - Neural code converters map one person's patterns onto another's (Yamada et al. 2015; Wang et al. 2025).
  - Ravishankar et al. (2021) use one map per source → target.

  None of these has a same-person two-map control.
- **The gap filled here.** No prior work we found compares a cross-subject round trip with a same-person round trip on the same fitting data.
- **Searches.** The N103 preregistration lists its five searches: iterated and round-trip ridge shrinkage, cycle consistency across subjects, reduced-rank maps, round-trip regularisation, and two-stage attenuation. N104 reuses them.

## Design

- **Data.** All public, OpenNeuro:
  - THINGS-fMRI (Hebart et al. 2023; ds004192): 3 people, 720 concepts × 12 exemplars;
  - GOD (Horikawa and Kamitani 2017; ds001246): 5 people, 150 categories × 8;
  - NOD (Gong et al. 2023; ds004496): 9 people, 1,000 categories × 4 sessions.

  Voxel sets and CLIP ViT-L/14 text targets are as in LP37–LP41.
- **Fitting means (as in LP39/LP40).**
  - **THINGS-fMRI and GOD:** category means of alternating exemplar halves (by sorted stimulus id).
  - **NOD:** category means of sessions 1–2 and 3–4.
- **Routes**, each a dual ridge map or maps chosen by 5-fold CV:
  - **One-map same-person:** own half-1 → own half-2 means. α grid 1e2–1e7 (N96/N97).
  - **Same-person round trip:** own half-1 → own half-2 → own half-1, applied as g(f(x)). α grid 1e2–1e7 (N103/N104). Chosen: THINGS-fMRI 1e4–1e5; GOD 1e2–1e4; NOD mostly 1e5 (`n103_run_log.txt`, `n104_run_log.txt`).
  - **Matched donors:** own half-1 → donor's half-2 → own half-1, averaged over all donors. α grid 1e2–1e5 (N98/N100).
- **Decoder.** Trained on all mapped training items with each dataset's recipe (THINGS-fMRI and GOD: N78 20-epoch default; NOD: 40 epochs, batch 128), seeds 0–4 and the series' validation splits. Test averages are mapped the same way and scored by retrieval d′.
- **Comparator runs:** N97/N96 (one-map same-person), N98/N100 (matched donors), N95 (all-items donors) and N94 (own decoder), for the same people, seeds and splits.

## Limits

- **Small samples:** 3, 5 and 9 people. GOD's matched gains are not resolved from zero.
- **"Behaves like" rests on small point differences and intervals**, not on an equivalence test. The THINGS-fMRI margin is resolved at a bound of +0.000.
- **The donor route averages over donors** (2, 4 or 8). The round trip is a single chain. One donor kept 97% of the two-donor gain in THINGS-fMRI (LP39), so averaging is unlikely to matter much there.
- **Different α grids:** the matched donors used 1e2–1e5, the round trip 1e2–1e7. The round trip's chosen α never exceeded 1e5 (logs), which is inside the donors' grid. The donors' chosen α sat inside their grid in THINGS-fMRI (1e4); in NOD it mostly sat at its top (1e5), where a wider grid changed nothing (LP40).
- **Untested rival: shrinkage strength.** Composing two ridge maps multiplies their shrinkage. The one-map self's α was chosen by cross-validation on map error, not on decoding. A one-map self at fixed larger α (the series' `run_person_sweep` in `n88_lib.py`) would separate "a second map" from "more shrinkage". This was not run here.
- **Donor averaging.** The THINGS-fMRI donor route averages two chains. The resolved +0.021 is therefore an upper bound on what the other person adds.
- **Single trials only;** at averaged repetitions the round trip costs more (above).
- **One decoder recipe per dataset; maps share training items with the decoder. Registration timestamps** are local `date -u` stamps with sha256 hashes (`files/prereg/`).

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n103_analyse.py files/data files/data files/data files/data files/data /tmp/n103_verdict.json
python files/code/n104_analyse.py files/data /tmp/n104_verdict.json
python files/code/roundtrip_summary.py files/data
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:** `files/data/n103_analyse_output.txt`, `n104_analyse_output.txt` and `roundtrip_summary_output.txt`.
- **The runs:**
  - `n103_run.py` and `n104_run.py` (logs `n103_run_log.txt`, `n104_run_log.txt`);
  - the comparators `n96_run.py`, `n97_run.py`, `n98_run.py`, `n100_run.py`, `n101_run.py`, `n95_run.py` and `n94_run.py`.

  They reuse `n78_things.py`, `n78_god.py`, `n87_run.py`, `n87_prep.py`, `n83_run.py`, `n89_prep.py`, `n88_lib.py` and `decoders.py`, and need the public datasets above, torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP41: THINGS-fMRI's matched-set donor lead vanishes with two exemplars per mean (2026). sci:sha256:36640352a66632f995d9900b730c1b780223fadb5af5349df27707dc2a0e9fcd.
- LP40: Other people's maps do not beat a same-person map on matched NOD data (2026). sci:sha256:daafde506d426be4c245b8e93d1e3d430ff5adc41e34aeca7adc817fc789b92c.
- LP39: Correction: same-person maps match cross-subject denoising only in BOLD Moments and NOD (2026). sci:sha256:23f7fbf6f22734b8723a99a2584494265090e72d8c61f3e44eaef1a5ccd628d7.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15; doi:10.3389/fncom.2021.737324.
- Bishop C. M. (1995). Training with noise is equivalent to Tikhonov regularization. Neural Computation 7(1), 108–116; doi:10.1162/neco.1995.7.1.108.
- Van Uden C. E. et al. (2018). Modeling semantic encoding in a common neural representational space. Frontiers in Neuroscience 12, 437; doi:10.3389/fnins.2018.00437.
- Ferrante M. et al. (2023). Through their eyes: multi-subject brain decoding with simple alignment techniques. arXiv:2309.00627.
- Yamada K., Miyawaki Y. and Kamitani Y. (2015). Inter-subject neural code converter for visual image representation. NeuroImage 113, 289–297; doi:10.1016/j.neuroimage.2015.03.059.
- Wang H. et al. (2025). Inter-individual and inter-site neural code conversion without shared stimuli. Nature Computational Science; doi:10.1038/s43588-025-00826-5.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- Horikawa T. and Kamitani Y. (2017). Generic decoding of seen and imagined objects using hierarchical visual features. Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Gong Z. et al. (2023). A large-scale fMRI dataset for the visual processing of naturalistic scenes. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
