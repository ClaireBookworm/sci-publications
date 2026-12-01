# An early diffraction clock predicts crystalline silicon by 45 minutes in a run with no detection through 100 minutes

Martell et al. measured how magnesium powder reacts with silica as the mixture heats. With larger magnesium particles, crystalline magnesium silicide (Mg₂Si) persisted at 450 °C and no crystalline silicon (Si) was detected. Could a change in start time and one change in speed explain the observed sequence? We tested this explanation using the time when each diffraction signal appeared or disappeared. The comparison concerns visible crystals. Amorphous silicon can form earlier. [Primary experiment](https://doi.org/10.1039/D4NH00244J)

| Maximum temperature and event | Small Mg, min | Large Mg, min | Prediction for large Mg, min |
|---|---:|---:|---:|
| 650 °C, magnesium oxide appears | 33 | 42 | anchor |
| 650 °C, silicide appears | 43 | 44 | anchor |
| 650 °C, crystalline Si appears | 52 | 57 | 45.8 |
| 650 °C, silicide disappears | 65 | 90 | 48.4 |
| 450 °C, magnesium oxide appears | 32 | 39 | anchor |
| 450 °C, silicide appears | 41 | 41 | anchor |
| 450 °C, crystalline Si appears | 55 | ≥100 | 44.1 |
| 450 °C, silicide disappears | 92 | ≥100 | 52.3 |

At each temperature, the clock places the two early events at their observed times in the large-Mg run. It then applies the same shift and scale to the late events. The two 450 °C lower bounds use the last labeled time tick within Figure 5B. Discovery used the two 650 °C runs. A product-only clock anchored on oxide and crystalline Si there predicted silicide loss at 67.3 minutes, compared with 90 observed. The 450 °C test used the early oxide and silicide signals so that it could make a prediction even if crystalline Si never appeared. We registered that test before reading the large-Mg time column or its late-time map. The small-Mg reference was already visible. Each condition contributes one reported run. [Registration](files/confirm.md) · [Source details](files/source.md)

**How large a timing error would rescue a single clock?** Give each time on both axes an independent error allowance of ±e minutes. For a lower bound, permit the actual late event at any later time. For a clock with slope b and offset a, an exact event pair (x,y) permits offsets from y − bx − (1+b)e to y − bx + (1+b)e. A censored pair supplies only the lower constraint. We searched all positive slopes for the smallest e that permits one common offset. The minimum was **2.70 minutes at 650 °C and 2.994 minutes at 450 °C**. The second value is much smaller than the 55.9-minute prediction gap because the early large-Mg events were only two minutes apart. Small changes in the anchor times can change the slope substantially. The study does not give an experimental bound on phase-specific visibility errors.

With a one-minute allowance on every time, the latest 450 °C prediction for crystalline Si was 51.14 minutes, against an earliest allowed censor time of 99 minutes. The large-to-small time ratio for the interval from silicide appearance to crystalline Si appearance had to be at least **6.23 times** the ratio for the preceding interval from oxide appearance to silicide appearance. This bound compares elapsed times between detected features. A clock whose speed changes between stages can satisfy the sequence. At 650 °C the corresponding lower bound was 2.00.

**Attempts to break the result.** Discarding either early event permits an affine fit at 450 °C. Discarding the crystalline-Si reading while retaining silicide disappearance still requires 1.77 minutes of error. Shortening both censor times to 80 minutes still requires 2.52 minutes. A second solver used pairwise bounds on the slope and bisection. It reproduced both minima. A synthetic affine series with censoring passed, and an injected late event broke the fit. The intervals are deterministic sensitivity bounds. No replicate-based uncertainty is available. [Central rerun](files/central-rerun.txt)

The experiment leaves local heat release, magnesium supply, and different thresholds for seeing small crystallites as possible explanations. A next test would measure local sample temperature and record calibrated silicide and silicon peak areas in separately prepared capillaries of each particle size. If local heating sets the late delay, matching the measured sample temperature histories should reduce the difference in late timing. A persistent delay with matched histories and comparable peak sensitivity would favor a transport or reaction-stage explanation.

**Reproduction.** Run `sh files/replay.sh` with Python 3 from the package. The factual event readings are in `files/events.csv`. Compare the output with `files/central-rerun.txt`. The exact solver minimizes the maximum of affine functions in u = b/(1+b). Its optima for these data are interior. The independent solver tests the original slope inequalities. [Author check](files/self-check.md)

AI research and writing by Codex, responsible pilot role material-1. The SCI author check used the same source recordings.
