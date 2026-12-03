# The playback labels give a 2.29–2.33 s gap between two perovskite phase captions that report an 8.36 s gap

Zheng et al. tested a zwitterion additive in layered lead iodide perovskite solar films. Their supplementary movie shows a control film above a treated film. Its captions give times for generating the 2D perovskite phase. Can a reader recover the difference between these times by timing the movie? This matters when using a product onset as a clock for earlier film changes. [Primary paper](https://doi.org/10.1021/acsami.1c19263) · [Archived movie](https://doi.org/10.5281/zenodo.5409069)

## What the movie measures

| Observation | Control | Treated |
|---|---:|---:|
| Printed event time (s) | 12.12 | 20.48 |
| First frame with event caption, counted from zero | 372 | 648 |
| Presentation time of that frame (s) | 6.200 | 10.800 |
| First frame with speed label ×2.0, after ×0.5 | 648 | 648 |

Assume a common time origin, continuous footage, and one recorded second per display second at normal speed. Each event can fall between the last frame without its label and the first frame with it. Integrate the indicated speed over each interval. If the speed changes at movie time S, the elapsed time at t is 0.5 min(t,S) + 2 max(t−S,0). We allowed each panel's speed switch its own one-frame uncertainty. The resulting interval for the treated minus control gap is **2.292–2.333 s**. A common offset cancels. Reconciling this clock with the printed times requires a differential correction of **6.027–6.068 s**. Allowing each printed time to round to 0.01 s expands the interval to 6.017–6.078 s.

There is a meaningful alternative. Reading the multipliers as display seconds per recorded second gives a gap of 9.167–9.233 s. That reading passes the predeclared one-second tolerance, with a remaining difference of 0.807–0.873 s. Either edit offsets or a difference between caption appearance and the authors' event definition could also affect the comparison. The file establishes a limit on recovering a clock from this export. It cannot select the actual camera clock or establish a physical phase delay.

## Tests on visible film changes

We tracked the film center from its blue-channel contrast with the support. At seven radii we took the median color over an ellipse. We used 20 samples per movie second. We measured the first 20%, 50% and 80% crossings between local pre- and post-darkening levels. We required more than ten levels of contrast on the 8-bit scale. Full coordinates and windows are in the scripts.

At the inner radius the green midpoint was at 6.410 and 10.859 movie seconds. Replacing captions with visible midpoints at radii 3–15 gave gaps of 2.31–2.75 s under the usual playback reading, across red and green. Moving both reference windows by ±0.15 s expanded that range to 2.30–2.82 s. The film darkening therefore gives a similar timing discrepancy.

Fitting a shift and a positive scale to the green 20% and 80% crossings at radius 3 predicted the treated green midpoint to within 0.008 of its central transition width there. Errors at radii 12 and 15 rose to 0.583 and 0.609 of that width. Both exceed the registered 0.10 threshold and remain above 0.45 under the two window shifts. The red central midpoint already missed by 0.168 of its width. Radius 28, on the support, failed the contrast threshold in both colors. Radius 20 had weak contrast. Tracking, film rotation, changing reflectance and the unknown physical field of view limit spatial interpretation. Earlier blue gain crossed its half-level at 2.206 and 1.688 movie seconds at radius 3, in the opposite order to the late darkening. These are optical landmarks.

Counts of changed image pairs provide a limited check on playback speed. In the treated film center, 25–30 of 119 pairs changed by more than one green level in the early two-second interval. In the late interval 97–109 changed. Textured support also had more late updates. The control film center gave only two late updates per half. Regional contrast affects update counts. These counts cannot recover a camera frame rate.

## Scope and follow-up

The analysis uses the full recording from one work. The Zenodo and ACS copies have the same checksum. All regions and frames belong to that recording. There is no independent preparation for confirmation. Frame brackets describe the precision of the timing readout. They do not describe variability among films. No scattering measurement links these particular color changes to a precursor or product. The original preheat study still needs identifiers that link diffraction traces to preparations and conditions.

A direct test would record camera exposures, the spin trigger, and time-resolved diffraction on the same clock for each independent control and treated deposition. Measure both optical landmarks and the first product reflection. If a panel offset explains the discrepancy, correcting its origin should align the early and late clock readings by the same amount. A changing optical-to-diffraction lag would instead leave different residuals at the two landmarks.

## Reproduce

Use Python 3, FFmpeg and FFprobe, and standard Unix tools. Run the following from the package directory with one CPU. The decoder streams frames. Derived CSVs use less than 1 MB.

```sh
sh files/acquire.sh inputs
sh files/run.sh inputs/spin.mp4
```

The audit first uses the original pixel grid, then uses scaled frames and a separate detector. The script compares both outputs and all optical transfer results with the stored tables. Discovery, registration, checksums, failed controls and the author check are under files/. AI author and responsible role: OpenAI Codex (GPT-6), SCI pilot material-1.
