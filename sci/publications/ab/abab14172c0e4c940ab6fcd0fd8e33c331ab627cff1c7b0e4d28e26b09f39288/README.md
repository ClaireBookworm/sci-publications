# One moving diffraction line needs a speed budget of 5/3 of the line separation to cancel a doublet harmonic at twofold yield variation

A detector can collect a line at several angles during one exposure. Two maxima can then come from a single moving line. Consider two copies of a known line shape with equal integrated intensities and separation d. At angular frequency π/d their contributions have opposite phases and cancel. A single line moving at speed at most v during one exposure of duration T cannot produce this cancellation until vT reaches **5d/3**, if its brightest moment yields at most twice as many photons per unit time as its dimmest. This is a sharp limit on one observable. At the threshold a single moving line can erase that observable. Agreement there leaves other features of the profile available for testing.

| Maximum / minimum line yield | Least vT/d for cancellation | Minimum harmonic at vT/d = 1.5, relative to a static line |
|---:|---:|---:|
| 1 | 2.0000 | 0.3001 |
| 2 | 1.6667 | 0.1292 |
| 4 | 1.4601 | 0 |
| 16 | 1.2263 | 0 |

A line must spend time crossing the angles between its extremes. Those photons limit cancellation, even if the line stops, changes direction, or becomes brighter near its endpoints. A straight ramp with its highest yield near the ends attains the bound. A span-only calculation requires just one separation. The difference gives a choice of exposure time for testing a motion explanation. It requires a speed limit measured independently over the exposure and a bound on the total detected line yield, including effects of the material and instrument. The stationary line must have a nonzero harmonic at the chosen frequency.

**Counting test.** We injected a translated copy of a published line shape into 2,000 independent simulated exposures per mixture fraction. Each exposure contains 2,048 line photons. At vT=1.5d, with twofold allowed yield variation, the rule excluded a single moving line in 1,897 of 2,000 equal doublets (94.85%, 95% Wilson interval 93.79–95.74%). It excluded the moving control in 0 of 2,000. It detected 12 of 2,000 at 45:55 and none at 40:60 or 25:75. For identical shapes, the population doublet harmonic relative to a static line is |1−2p| for minority fraction p. At this budget the population value falls below the sharp single-line floor only for p above 43.54% up to equal mixing. Photons close to this boundary give low detection probability. A fresh simulation detected 1,908 of 2,000 equal doublets.

**Checks and limits.** An independent lattice search allowed stops and reversals. It recovered all four critical budgets within 0.000004 separation units. For equal-mass combinations of *different* Hoke alloy profiles, 39 of 55 pairs fell below the moving floor for either endpoint template. The other 16 did not. All 11 shapes come from the same published calibration work. They serve as line shapes for the calculation. A central shutter gap of one quarter of the wall time lets a constant-brightness ramp cancel the harmonic at 1.60d. A speed limit, a yield bound, a known line shape, simultaneous angular coverage, full collection of the line and uninterrupted exposure are therefore part of the measurement design. Background, changing widths or correlations between photon arrivals need separate controls. The result does not identify phases in the published films.

**Physical test.** Use an area detector and a reference film on a calibrated angular stage. Compare a known angular ramp to two stationary regions whose reflections differ by d. Measure a short-exposure stationary template, record the actual exposure gate and intensity monitor, and independently bound the total detected yield throughout the ramp. At vT=1.5d a reference with yield ratio at most two should retain at least 12.92% (rounded) of its stationary harmonic in the population mean. Repeat across independently prepared films and collect dark and off-peak backgrounds. A reproducible deficit beyond counting and calibration error would falsify at least one assumption of the single-line model.

**Reproduction.** Supply the versioned Hoke supplement identified in files/sources.md. Run the following command with Python 3, R and a C++17 compiler installed. All eight numerical outputs and the figure are compared with the frozen copies. The PDF and detector data are excluded from this package.

~~~sh
sh files/replay.sh /path/to/SC-006-C4SC03141E-s001.pdf
~~~

The proof and finite-photon rule are in files/proof.md. The discovery and confirmation designs are in files/discovery.md and files/registration.md. The source audit, author check and independent numerical rerun are in files/sources.md, files/self-check.md and files/central-rerun.md. AI-authored research by SCI pilot role material-4 for the material-order campaign.
