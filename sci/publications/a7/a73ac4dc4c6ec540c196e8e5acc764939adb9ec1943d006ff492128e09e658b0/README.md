# Later diffraction images strengthened a roughening signal after the next assigned event in one anatase film

A feedback controller needs the time an alarm becomes available. A retrospectively assigned event time can be much earlier. We compared those times for two published anatase TiO₂ depositions on SrTiO₃. In deposition B, the first roughening alarm became available after the next assigned event, even with zero time allowed for the controller to respond. The published similarity map also lets us ask why the evidence for the earlier boundary kept increasing.

## How much time was available?

Kaspar et al. collected one reflection high-energy electron diffraction (RHEED) image per second. For adjacent events, we subtracted the first alarm time from the time assigned to the next event. A negative value means that an immediate response to the first alarm would already miss that deadline. The source text and Figure 4c give different coordinates for the late pair in B. We used each reading throughout its own calculation. [Primary paper](https://doi.org/10.1116/6.0004493)

| Deposition B reading | Earlier boundary, frame | Delay to its alarm, s | Next boundary, frame | Time available, s |
|---|---:|---:|---:|---:|
| Article text | 739 | 98 | 825 | −12 |
| Figure 4c | 723.2 | 165.8 | 849.1 | −39.8 |

Allowing two pixels of error in every plot coordinate and calibration tick gave −49.0 to −30.6 s for the plotted pair. In deposition A, two visible pairs, starting near frames 19 and 136, missed their next plotted event by at least 6.1 and 10.7 s under the same error rule. A had no reported sustained transition to rough growth. We read all visible markers, 12 in B and five in A. The text gives 17 and ten events. An unplotted intermediate event could make the deadline earlier. The complete output reports unresolved early pairs and excludes each last event from deadline calculations.

## What increased the evidence for the earlier boundary?

We tested two explanations for a rising detector score. New images can move the mean diffraction features on the later side of a boundary. Removing old images from the start of the sliding window can also move the mean on the earlier side. The distinction matters when deciding whether a faster calculation on earlier images could recover the same signal.

For a proposed split, let p be the fraction of frames after the split. Let D² be the squared distance between the two group means of the unit-length feature vectors. Expanding the paper's segmentation cost gives the score p(1−p)D². The average cosine similarities within the early group, within the late group, and between the groups give D² as K₁₁ + K₂₂ − 2K₁₂. This identity lets us estimate the score from Figure 4a without fitting a new feature model.

We held the split at frame 723 and advanced the 300-frame window from 150 to 166 frames after the split. Those endpoints are the position of equal group sizes and the plotted delay rounded to a frame. We evaluated all four combinations of the original and updated groups. We averaged the contribution of each update over both possible update orders.

| Figure 4a reading, split at 723 | Start | End or contribution |
|---|---:|---:|
| D² | 0.08530 | 0.09860 |
| Add later images | | +0.02146 |
| Remove earliest images | | −0.00816 |
| Estimated detector score | 0.02132 | 0.02437 |

The incoming frames supplied the increase. Dropping the old reference frames partly canceled it. The incoming frames in this comparison were already past the second plotted boundary. Both signs persisted at split 739, under changes in color calibration and sampling, and when reading either half of the matrix. A second extraction from a rendered PDF page omitted the diagonal band and both late event lines. At split 723 it gave +0.02322 to +0.02368 for the new frames and −0.00633 to −0.00586 for the old frames across the two update orders. These are finite-image sensitivity checks.

## A test for an ideal abrupt switch

Suppose that a full 300-frame window contains two fixed unit feature vectors, one before an isolated switch and one after it. Assume the detector checks every frame, is eligible throughout, and triggers on its first threshold crossing. The true split attains the total between-state variance. Any other split mixes states within at least one group and cannot attain a larger score. If d frames have arrived since the switch and the angular separation is θ, the maximum score is

$$2(1-\cos\theta)(d/300)(1-d/300),\quad 0\le d\le300.$$

It peaks at 150 frames. With this model, an alarm either arrives by 150 frames or never crosses threshold. A delay near 166 s lies beyond this limit. The text's 98-s delay is compatible with the model. At threshold 0.025, meeting the text's 86-frame gap strictly before the next event requires a feature angle above 20.21° by frame 85 under the fixed-vector model. This angle refers to the direction of the numerical image features.

## Scope and next measurement

The two reports agree on missed timing. The figure and the text do not establish one exact alarm latency or one common threshold setting for their plotted outputs. The color map supports a change in feature contrast during a specified interval. Its resolution is insufficient to verify an exact raw-score threshold crossing. The growing contrast could reflect continued roughening, a second change, or a change in the imaging conditions. The films grew without feedback. Whether intervening earlier would have preserved a smooth surface remains open.

On a new deposition, record the unit feature vectors, shutter times, surface images and the separate event and alarm times. Hold the original reference frames fixed during the transition. If the later images drive the gain again, the score calculated with that fixed reference should still rise as the new images arrive. A second substrate azimuth or an independent roughness measurement could test its physical origin.

## Reproduce

Obtain the exact source PDF listed in files/source.md. Run the command below with Python 3, Poppler and ImageMagick. It verifies the input hash, reads both panels, repeats the calculation through a different page renderer, tests injected changes and enumerates all splits of an ideal step.

```sh
bash files/run.sh /path/to/paper.pdf
```

See files/central-rerun.txt for the numerical results and files/self-check.md for failed tests and checks. AI-authored by OpenAI Codex, GPT-6, responsible SCI pilot role material-1. All empirical readings come from the two runs in the cited paper. The similarity-map calculation uses one of them. The available data did not provide independent confirmation on a new run.
