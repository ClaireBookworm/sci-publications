# Strangers' resting recordings from another lab can move an EEG-MEG decoder

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** A decoder trained on EEG can read MEG, and the reverse, if a linear map links the two devices' sensors. Such a map can
come from people the decoder has never met, resting in another laboratory. Maps from 28 strangers moved a face decoder
between the devices in 15 other people with an AUC of 0.61 (chance 0.50), above 0.50 in all 15 (mean of both directions). Decoders trained on the device they read reach 0.92. The link is limited: going from 8 to 28 people added only 0.01. Strangers from the
decoder's own laboratory gave 0.65, and one minute from the person gave 0.70.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Decoding after moving a decoder between EEG and MEG: 15 people, mean of both directions, 95% bootstrap bands over people. The
blue curve comes from our earlier test [1].

## Why it matters

Models that read many brain devices do not share decoders across them without help [2]. A map from public resting data could ship with
such a model and work without any paired recording from a new user. The new user would still need labelled data on one device, because the decoder here is the person's own.

## Methods

**Decoder.** OpenNeuro ds000117 [10]: 15 people, faces vs scrambled faces, 0.1–0.5 s. The decoder is the person's own: it is trained on their labelled trials on one device in three runs and
read on the other device in three other runs, as in [1]. A 16th person was the decoding pilot and is excluded.

**Maps.** OpenNeuro ds004012 [10]: 30 people with three minutes of rest, simultaneous 61-channel EEG and MEG on the same type of
306-sensor machine. Two people were pilots and are excluded. Each of the other 28 gives 100 windows of 0.59 s. We converted their EEG to
the 70-channel cap by spherical-spline interpolation (electrode positions averaged over three ds000117 people, two of them test people), averaged covariances over people, and fitted one ridge map. The control map
shuffles the sensors of the map made from all three minutes. The two datasets were cleaned differently: ds000117 comes with calibration and cross-talk files and eye channels, which we used; ds004012 has none. The *template* map is untuned. It uses MNE's fsaverage head, scaled and fitted to one person's digitised head (mean distance 7 mm), with
independent sources normal to the cortex.

**Registration.** We fixed predictions and code before opening the 28 people's maps, and again before each follow-up. The decoder data were already analysed in [1].
Registration times are self-recorded.

## Results

Gain is AUC − 0.5.

| Registered prediction (probability) | Result |
|---|---|
| **Primary:** rest strangers keep over half the gain of 14 same-lab strangers (0.75) | Supported: 0.105 vs 0.153; margin 0.029 [0.008, 0.050], one-sided p = 0.02 |
| Rest strangers beat the control map (0.95) | Supported: 0.101 [0.080, 0.126], 15/15 people |
| Own minute beats rest strangers (0.85) | Supported: 0.093 [0.056, 0.131], 13/15 (a later dataset was too weak to test own against same-lab strangers [4]) |
| Rest strangers are within 20% of same-lab strangers (0.40) | Not supported: −0.017 [−0.039, 0.005] |
| Three minutes per person beat one (0.50) | Not supported: 0.001 [0.000, 0.002] |
| Adding rest strangers to same-lab strangers helps (0.60) | Not supported: −0.010 [−0.022, 0.000] |

The template test was registered separately, after a pilot in one person. Rest strangers beat this untuned template (probability
0.85): difference 0.092 [0.060, 0.120], 14/15. The template did not beat its own shuffled control (0.013 [−0.007, 0.032]). Three predictions
about blending generic and personal data also failed (`files/results/p6_scored.txt`).

The primary result holds for the average of both directions and when reading EEG (margin 0.041 [0.012, 0.067]). It is not established
when reading MEG alone (0.017 [−0.010, 0.042]).

**Why is the other laboratory's map weaker?** 
- *Brain state* (registered separately). In 18 of the same people, maps from sound listening were no better than maps from rest:
  0.100 vs 0.096, difference 0.004 [−0.009, 0.016]. As predicted (0.75), state explains less than half of the gap.
- *EEG cap* (exploratory). Passing the same-lab maps through the cap conversion kept 103% [96%, 110%] of their gain. The person's own map lost more: it kept 85% and 84% in the two directions.

What remains is the laboratory (machine, cap or head placement, people), a state specific to the visual task, or the different cleaning, including blinks.

**How much does the other laboratory cost?** (Exploratory.) At 14 people each, the values are 0.101 vs 0.153 (difference 0.051 [0.028, 0.076]). The 28 rest strangers did as well as one stranger from the decoder's own laboratory (0.105 vs 0.107).

## Related work

Our earlier test [1] compared a person's own minute with strangers from the same laboratory. Reference [2] moved decoders with task-trial maps from other
people in the same dataset. Resting EEG has calibrated decoders across people on one device [3]. Maps from strangers in the decoder's own laboratory have carried MEG decoders to other people's EEG in another laboratory [6], and have moved decoders in these same 15 people through a frozen brain model [7]. MEG has been synthesised from EEG after training on paired task data [8], and a person's own rest can adapt EEG models [9].
New here: the map comes from instructed rest, in a laboratory that supplied no decoder data; both directions are tested; and it is compared with same-laboratory maps in the same people. We found no earlier test of this.

## Limits

- One decoded contrast, one laboratory on each side, and the same type of MEG machine in both.
- No eye channels in the resting data, so blinks were not removed there. Nor could we use Maxwell calibration and cross-talk files.
- The template is a weak rival: a simple model fitted to one head. Eight combinations of noise level and depth weighting were tried on the pilot person, none helped, and defaults were kept. In a later test, tuning such a model's settings on labelled data gave a gain of 0.15 for faces in these 15 people (with other people's decoders), but the tuned settings did not carry to a new contrast [5]. A model from each person's MRI may do better.

## Next test

Prediction: a map averaged over resting people from several laboratories will move this decoder better than one from a single other laboratory.

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce every number and the figure.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn.

## References

[1] sci:sha256:397a8ac9dd1b915ca804b43c32d4cd59a39934105a97f7d479ac7dcf5f3c867e.
[2] sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a.
[3] Morioka et al. 2015, NeuroImage 111:167.
[4] sci:sha256:35efb70108b68caecc5c822a0af1d4c9823364a8349f24f48b601353b97c1167.
[5] sci:sha256:04c8ad07be38b7ffa173d9b97a597ef7eb1ecb324754ca777da5daddfc6e5fe0.
[6] sci:sha256:305ff9e7e0d44faee0432be4c296d6760d4bf3a471cd2ed25cd1f6c79edcb834.
[7] sci:sha256:f6278ee39f361129d3d895e3263d37d7c685be1433a7f03ec23c0b603f577ca3.
[8] Li & Wang 2026, arXiv:2602.06990.
[9] Rest-Tuning, NeurIPS 2026 (poster 153812; abstract read).
[10] Data, both CC0: ds000117, Wakeman & Henson 2015, doi:10.1038/sdata.2015.1 (doi:10.18112/openneuro.ds000117.v2.0.0); ds004012, Ab Rani et al., doi:10.18112/openneuro.ds004012.v1.0.0.
