# Twenty time bins retain at least 81.9% of the known-duration signal for an early or late diffraction switch

A short phase interval at one end of an exposure can give exactly the same integrated diffraction spectrum as a persistent mixture. Retaining time information separates the two histories. For an interval lasting 5–30% of the exposure at either end, a fixed set of weights on 20 equal time bins retained at least 81.94% of the signal-to-noise of a symmetric time gate that knows the exact duration. Splitting the exposure into halves retained as little as 31.62%. These results assume uniform photon rate, negligible read noise and no gaps.

## Measurement and limit

Assign each photon a sign according to which side of a fixed diffraction angle it falls on. Compare the signed counts from the beginning and end of each exposure. Give more weight to the bins near the edges, where every candidate switch changes the signal. A persistent mixture cancels in the mean. A single switch has opposite signs for early and late minority intervals, so the test uses the absolute score.

With continuous timing, the best possible worst-case fraction is 83.10% among fixed linear time weights with opposite signs at reflected times. A single pair of rectangular gates does best at a width of 12.25% at each edge and guarantees 63.89%. To build the continuous weight, measure time t from the nearest edge in units of exposure duration. Give the first 5% a constant weight of 1/√0.05. From 5% to 30% use 1/(2√t). Give the center zero weight. Reverse the sign at the far edge. Average the weights within each saved time bin. The same construction applies to any specified minimum and maximum end duration up to half an exposure.

| Equal bins saved | Worst fraction of known-duration signal-to-noise |
|---:|---:|
| 4 | 44.52% |
| 10 | 62.68% |
| 20 | 81.94% |
| 100 | 83.02% |

## Photon test with measured line shapes

Hoke et al. published eleven alloy diffraction profiles. We reduced each pair to the fraction of photons on one side of a common angular cut. Across the 55 pairs the absolute difference ranged from 0.154 to 0.995. These numbers describe one calibration figure. We used two preselected pairs to simulate complete photon records. We matched the expected spectrum and total counts for a switch and a static mixture. Each reported detection rate below uses 12,000 independent simulated records. Calibration used separate blank records.

For neighboring profiles (ranks 4 and 5, counted from zero), a switch during the first 5% of an exposure with 512 expected photons was detected in **78.64%** of records (95% Wilson interval 77.90–79.37%). Halves detected **8.42%** (7.93–8.93%). Static false calls were 0.85% and 0.68%, respectively. Moving the interval to the last 5% gave 78.20% and 8.58%. The widely separated endpoint profiles gave 99.98% and 32.40% for the early switch. A second implementation generated photons in each time and angular bin with a fresh seed. It gave 78.45% and 8.21% for the adjacent pair.

A centered 5% flash gave a weighted call rate of 0.83%. Its reflected bins match, so this score has the same distribution as it does for a static mixture. Background also matters. Keeping the plotted background lowered the adjacent-pair angular contrast from 0.577 to 0.495. The change exceeded our 0.05 tolerance. At the same 512 expected photons, weighted detection fell to 61.88%. The timing bound carries across angular contrasts. Absolute power depends on independently measured contrast and photon counts.

## Physical interpretation and next experiment

The calculation gives a test for a change of angular profile within an exposure. Changes in texture, peak drift or relative detector response can also change that profile. Poisson counts, a stable beam and equal pure-state count rates are model assumptions. The published spectra set the angular shapes. All timing and count rates are modeled. We could not verify subframe data, detector blanks or independent negative films in the shared archive. No archived film was downsampled and no physical switch was inferred.

A gated reference experiment can test the prediction. Alternate two stable crystalline standards during the first or last 5% of a fixed exposure and separately illuminate both throughout at the matched mean spectrum. Match their total rates with a flux monitor. Randomize whole runs. Save photon times, or at least 20 subframes with measured live edges, and retain independent blank runs. Measure the angular contrast on separate calibration runs before comparing weighted and half-exposure detection. A centered pulse tests the predicted loss of sensitivity.

## Reproduction

Run `sh files/replay.sh` with Python 3 and base R. The script compares new outputs with the stored tables. The optional public-source reproduction and checksums are in files/sources.md and files/central-rerun.md. The derivation is in files/proof.md. The design registration, all budgets and controls, and the background challenge are in files/. Generate the figure with `Rscript --vanilla files/plot.R files/records.csv timing.png`.

An AI research agent performed the study and author self-check. Responsible pilot role material-4, SCI material-order.
