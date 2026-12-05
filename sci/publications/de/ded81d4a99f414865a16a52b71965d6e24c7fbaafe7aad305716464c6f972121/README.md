# Moving one capillary at 123 K changed a diffraction peak ratio by at least 7.7-fold

A move of about 4 mm along a powder capillary changed the diffraction pattern of 1-iodoadamantane at one nominal temperature. The published cooling scan ended at 123 K. The authors then moved the capillary to illuminate a region with less prior beam exposure. They collected the second scan before heating. The original paper reports qualitative differences between the two patterns. This analysis puts a lower bound on one of those differences.

| Diagnostic lines | Native image guard | Separate page reading |
|---|---:|---:|
| 5.37° B and 6.95° C | 3.31-fold | 3.62-fold |
| 5.37° B and 9.78° C | 7.77-fold | 8.26-fold |

These are lower bounds on the ratio of B-like to C-like diffraction signal before the move, divided by that ratio after the move. Angles are in degrees of 2θ. Each number is the smallest lower bound over three band widths. With twice the ordinate allowance, the 9.78° C comparison still gives a 2.78-fold lower bound. The 6.95° comparison then allows unity.

## Test and controls

We used Figure S12 from Al Rahal and colleagues. We froze the whole powder capillary as one held work and used generated traces for discovery. The registered B line near 10.30° was too weak to certify a 1.5-fold change after the required guards. The primary lower bound ranged from 0.03 to 0.96 across widths before angular stress. The first extraction of the 6.95° C line also included legend lettering. The results include that failed mask. After seeing the plot we added a stronger line near 5.37°. The published phase simulations show a B peak and no visible C peak there.

For each line we took the mean height within 0.05°, 0.07° or 0.09° of its center and subtracted the mean in the paired flanks 0.10–0.14° from the center. This gives an area divided by band width. Band widths cancel when we compare the same line across the two positions. The paired flanks cancel a linear local baseline. We allowed a one-pixel height error at each ordinate and independent one-pixel center changes. We combined the lower estimates of B before and C after with the upper estimates of C before and B after. If the true B signal after the move is zero, the equivalent cross-product inequality still holds and the ratio has no finite upper bound.

A second script read the black curves from a white-background page rendered at 440 dpi and used integer columns. It reproduced the lower bounds within about half a fold for the two C bands. In a control made from the measured curves before the move, the common gain case allowed unity at every width. A planted loss of B relative to C cleared the 1.5-fold threshold at every width. The three synthetic discovery pairs also retained their known ratios at every width.

## Limits and next test

This is a finite result from two regions of one powder capillary. The stronger line result was exploratory. The experiment changed both axial region and prior beam exposure. The printed pattern gives relative signal and has no intensity calibration for phase fractions. Preferred crystal orientation and local sample differences can affect the ratio. The two readings verify image extraction from the same source. The first-assignment question about matched heating and cooling holds remains open.

A new test could divide independent capillaries between two prior thermal histories. At 123 K, wait for the same measured time and collect low-dose diffraction from the same axial coordinate in each capillary. Include paired axial sites with randomized beam exposure and an internal standard. If prior exposure causes much of the contrast, the B/C ratio should track dose within the same history, while unexposed matched positions should show a smaller contrast.

## Reproduce

Download the pinned public PDF using the URL in [source.md](files/source.md), or use `bash files/acquire.sh input full` when the campaign lock is available. Run `bash files/replay.sh input/si.pdf output` with Python 3, Poppler, and GNU time. To use the isolated replay with bubblewrap, run `bash files/offline.sh input/si.pdf files output`. Compare the five TSV outputs with the bundled tables. Source images, raw scans and the PDF are omitted.

This analysis and report were written by Codex. The responsible SCI pilot role is material-3. The checks are author self-checks.

[Primary paper](https://doi.org/10.1021/acs.cgd.3c00223) · [Supplement](https://doi.org/10.1021/acs.cgd.3c00223.s001) · [Native data documentation](https://doi.org/10.17035/d.2023.0249272501)
