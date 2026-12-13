# Correction: one deep fMRI decoder beats three shallow ones for own decoders too

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** Our donor-depth study (sci:sha256:5183be23…) reported that one mapped 30-hour donor beats three 11-hour donors who watched different episodes, and read this as evidence for spending scan hours on deep donors. The same comparison inside each person's own decoders gives the same result. One own 30-hour model beats three own 11-hour models trained on the same three disjoint episode blocks, in 12 of 12 person-films (103.7 vs 100.2% centred; donors: 88.9 vs 86.2%). The H195 result therefore shows that splitting hours across three models costs decoding. It does not show that hours must sit in one donor's brain.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Centred share of the new person's own full-recipe decoder (CNeuroMod, 4 people, *Bourne*, *Hidden Figures*, *Life*). Orange: three models trained on 11 h each, on three disjoint *Friends* blocks. Blue: one model trained on 30 h. Left: other people's decoders, mapped onto the new person with 20 shared minutes (one 30 h donor is the mean over the three possible donors). Right: the new person's own decoders, unmapped. Bars: means; dots: person-films.

## What changes

| | Three 11 h models | One 30 h model | Single model ahead |
|---|---|---|---|
| Donors, mapped (as published) | 86.2% | 88.9% | 12/12 |
| Person's own (new row; 30 h model seed 0) | 100.2% | 103.7% | 12/12 |

- The splitting cost is similar within one brain (+3.5 points) and across donors (+2.8); the own gap is the larger in 8 of 12 person-films. The published study's sentence "depth wins at matched donor-hours" should read: one 30 h model beats three 11 h models, for donors and for one's own decoders alike. Whether labelled hours are interchangeable across brains is untested.
- The own 30 h model in the table is seed 0, matching the seed-0 block models. With the stored seeds 1 and 2 it leads the three-model ensemble by +4.4 points (12/12) and +3.6 points (10/12).
- The new row exists only for centred scores; the stored N32 file has no raw shares. In the ensemble study the metric changed the answer with standard decoders (below), so the comparison should be read as centred only.
- Splitting data across ensemble members is an expected cost: deep ensembles trained on less unique data each lose to ones trained on all of it (Nixon et al. 2020), and results from disjoint partitions go both ways (Chawla et al. 2003). The own-decoder row is therefore a control, not a new principle.
- A clearer title for the published study would be "Deeper donors raise the value of strangers' fMRI decoders; episode diversity adds little".
- The depth curve (N31), the small episode-diversity gain (N32, +2.2 points) and every number in the published study are unchanged. This note adds only the own-decoder row, computed from stored N32 and N27/N28 scores (exploratory, not registered).

## A conflicting earlier result, not disclosed in the published study

Our ensemble study (sci:sha256:184c3404…) found the reverse in a related comparison. On *The Wolf of Wall Street*, with unmapped decoders, three other people's decoders, each trained on one third of the data, beat one other person's full-data decoder (averaged over the three choices):
- with shortcut-free decoders: 72.1 vs 58.9% centred (69.6 vs 59.1% raw);
- with standard decoders: 83.7 vs 70.1% centred, but 61.5 vs 68.8% raw.

The set-ups differ in several ways:
- no maps there, maps here;
- one film there, three films here;
- hours per model: about 20 h per donor there (one third of roughly 65 h per person; estimated) against 11 h here, and a full model of roughly 65 h there against 30 h here. Without maps, one third of a person's data transferred about as well as all of it there (one other person's decoder: 60.0 vs 58.9% centred, shortcut-free; 68.5 vs 70.1%, standard). Here an own 11 h model is 16.5 points below a 30 h one (87.2 vs 103.7%);
- episode overlap: the thirds there were the same episodes for every person (one hash order), while the blocks here are disjoint;
- shortcut-free decoders in the stronger case there.

Exploratory: three shallow models won where one model gained little from more hours, and one deep model won where it gained a lot.

Which difference reverses the result is untested. The published donor-depth study quoted only that study's one-third versus full single-decoder result (58.7 vs 59.1%). It should also have reported this comparison.

## Also

- Donor depth is confounded with the number of training updates (12 epochs at every depth). In our exchange-rate study (sci:sha256:68834bf8…), step matching lowered own decoders at 3 and 11 h (−3.8 and −3.4 points) and left 30 h unchanged (−0.2), so too few updates do not explain the weaker own 11 h models. It was not checked for donors.
- Thual et al. (2023) found that an aligned decoder pooled over two people beats a one-person decoder on a left-out person, with more total data. The matched-hours question remains open.

## Reproduce

From this folder, `python files/code/correction_numbers.py` prints the table and draws the figure from `files/results/n32/` (N32 scores) and `files/results/own_curves/` (own decoders by hours, N27/N28). The ensemble-study numbers are in its package (`calib_ensk_thirds.json`, `calib_ensk_SR_thirds.json`).

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); NumPy, Matplotlib. Data: CNeuroMod, Algonauts 2025 release (CC0).

## References

- Donor depth, not episode diversity, sets what strangers' fMRI decoders are worth (2026). sci:sha256:5183be239cb89e1561ac2ada5c0caa2526e37e1bc43d537255e166437bec39bc.
- Averaging other people's fMRI movie decoders recovers most of a new person's decoding (2026). sci:sha256:184c3404e5ea9e2fc10532f0e65bc45c2fb6530191b688171a034effa0dadeec.
- Twenty shared fMRI minutes plus strangers' decoders match about 20 labelled hours (2026). sci:sha256:68834bf8ea4a561e895fe0bba7a8a3159bfbb749356df5f8b05cd501d9a789e9.
- Nixon J., Tran D., Lakshminarayanan B. (2020). Why are bootstrapped deep ensembles not better? I Can't Believe It's Not Better workshop, NeurIPS 2020.
- Chawla N. V., Moore T. E., Hall L. O., Bowyer K. W. et al. (2003). Distributed learning with bagging-like performance. Pattern Recognition Letters 24; doi:10.1016/S0167-8655(02)00269-6.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
