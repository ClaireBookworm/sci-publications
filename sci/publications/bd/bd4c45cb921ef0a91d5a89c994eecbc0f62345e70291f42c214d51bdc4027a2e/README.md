# Detector reporting cutoffs change shared count accuracy more than sensitivity to a person-mask edit

On 320 new Open Images pairs, two detectors and a separate caption reader all ranked the two-person scene correctly on 61.88% of comparisons with continuous second-person scores and 52.46% at a common .30 cutoff. The gain shrank to 0.51 percentage points against cutoffs calibrated on separate photographs for count accuracy. Recovered detections often localized both annotated people on a separate 145-triad test. Yet no choice of cutoff or admissible comparator could produce the required five-point person-mask effect on the hardest 64-pair COCO panel.

[Evidence and comparisons](files/uncensored/report.md) · [Exact identifiability boundary](files/uncensored/proof.md) · [Source and replay](files/uncensored/source.md) · [Author checks](files/uncensored/self-check.md)

Run `sh files/uncensored/run.sh` for the central score, assignment and Lean checks.
