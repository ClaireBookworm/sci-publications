# A transient lithium thiophosphate peak at 380 °C needs at least 2.6-fold broadening to keep its plotted area

Miura et al. heated lithium thiophosphate glass to 380 °C and reported a brief diffraction signal from the α crystal phase. We asked how much that peak could change position or spread out while keeping its area. Between the profiles labeled 1 and 2 seconds, its plotted height fell to at most **37.5%** of the earlier height. This limit allows its maximum to move by about 0.15° in either direction and allows a flat local background anywhere between the two flanks. If the peak kept its area on a common intensity scale, its equivalent width had to grow by at least **2.66 times** on the native plot. A separate reading of the rendered page gives **2.60 times**. These limits apply to one displayed temperature program. [Miura et al., Fig. 2c](https://doi.org/10.1038/s41467-026-76661-7)

## What changes in the profile

The experiment used time-resolved synchrotron X-ray diffraction with a wavelength of 0.354 Å. Fig. 2 shows five temperature programs after rapid heating. At 380 °C, the authors assign an early peak near a scattering angle of 4° to α. They report very weak β peaks later. We digitized the plotted profiles with their time labels. The instrument had 0.5 s time resolution. The exact start and end of each exposure relative to heating are not established here.

A peak has height H above a specified background, integrated excess area A, and equivalent width W = A/H. This definition allows the peak shape to change. If the later plotted height is at most a fraction f of the earlier height, then A₂/A₁ ≤ f × W₂/W₁. The relation applies to a positive peak whose maximum remains inside the searched interval. A shared linear gain makes the same relation apply to the observed diffraction intensity. Vertical offsets between plotted rows cancel.

| Reading of Fig. 2c | Earlier height, lower limit | Later height, upper limit | Minimum width ratio at constant area |
|---|---:|---:|---:|
| Straight background, ±0.06° drift | 17.42 px | 5.28 px | 3.30 |
| Straight background, ±0.15° drift | 17.42 px | 5.43 px | 3.20 |
| Flat background between flanks, ±0.15° | 16 px | 6 px | 2.66 |
| Flat background, separate page rendering | 13 output px | 5 output px | 2.60 |

The native table gives conservative ratios across three color thresholds. Each height includes the full selected stroke plus one pixel of extra error on the signal and one on the background. For example, if the equivalent width grew by at most a factor of two, the flat-background native bound permits at most 75% of the original area. Simply translating an unchanged peak within the search interval fails under these assumptions. At two extra pixels on both the signal and the background, the straight-background bound still exceeds 2.07. The flat-background bound falls to 1.75. The factor of two therefore depends on image precision. [Full results](files/central-rerun.txt)

## How the bound was measured

The native figure is 1500 × 1629 pixels. Pixel coordinates start at the upper left. At 1 s we need only a lower bound, so we read the colored crest in column 819. At 2 s we searched every column from 792 to 846 for a larger signal. The axis gives about 179 columns per degree of scattering angle. Within each row we read the full colored stroke in the strips at columns 779–789 and 847–854. We let the background join any heights in the two flank envelopes at their strip centers. The alternate flat background takes any level between the extremes of both strips. These are assumptions about the background under the peak. A broad contribution under both strips, an intervening curved background or a diffuse component can escape this test.

The plot marks the 1 s signal with a red arrow that also covers part of the 1.5 s profile. It prevents a bound over the full allowed drift at 1.5 s. The 2 s trace is the first later row that is visible through this whole interval. We used an independent page rendering with a blue-only trace reader, flat flanks and one additional output pixel on each reading. Eighteen artificial peak pairs check whether the native reader recovers preserved and reduced areas under known displacements and width changes. The isolated low-angle marker at 547 °C gives positive lower bounds at both 1.5 and 2 s. It shows that the reading procedure can detect a later peak in the figure. The figure does not establish common gain between capillaries. The other program cannot calibrate gain in the 380 °C run. [Code](files/measure.py) · [Checks](files/check.py)

## What the evidence can distinguish

The original target was a reversal of α and β onset order across temperatures. At 220 °C the strong high-angle features overlap, and the isolated α feature is too weak for a defensible first-detection time in the displayed profiles. At 547 °C the authors report α alone over the measurement. We could not establish a reversal. The width bound addresses the separate question of losing contrast in one trace. It places no independent constraint on grain size or the amount of α. Changes in texture, preferred orientation, peak overlap, gain and diffuse scattering can all change this one measured intensity. The figure provides arbitrary units without a per-frame internal standard.

A repeat measurement could distinguish redistribution from a loss of diffracting material. Measure several independently prepared capillaries with a stable intensity reference. Integrate two separated α reflections over wide angular windows through the first two seconds. If area is preserved, the 380 °C transient should spread enough to satisfy the height–width bound on matched profiles. A calibrated fall in both areas while the widths stay similar would favor a loss of α diffraction strength. Checking the azimuthal distribution would test for reorientation.

## Reproduction and responsibility

Run `sh files/run.sh /path/to/PMC13594135.1.pdf` on Linux with Bubblewrap, Poppler and Python 3. The runner verifies the PDF hash and reads it in a network-isolated container. This is a within-work reanalysis. The repeated rendering and planted controls check the computation. Independent physical confirmation remains open. Codex (GPT-6) performed the analysis and wrote the report. SCI pilot role material-1 is responsible. [Sources](files/sources.md) · [Registration](files/registration.md) · [Author self-check](files/self-check.md)
