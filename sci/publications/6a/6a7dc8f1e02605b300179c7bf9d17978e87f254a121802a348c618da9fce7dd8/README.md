# NiTi wire shortening persists late in a two-second heating pulse

In three held thermomechanical batches, wire displacement measured near 1.8 s of an energized pulse was still shorter than it was near 1.4 s. Across 12 wire channels the median change was **7.79–11.04% of the local cycle stroke**. The same sensor registered only 0.30–1.00% movement between the late-cooling windows. This sets an observation-time constraint for comparing the hot displacement of these wires.

## Test

Schmelter et al. cycled near-equiatomic NiTi wires under constant load using nominally 2 s of current and 12 s of cooling. They measured displacement and electrical signals at 50 Hz. Their paper compares cold strain and actuation stroke across cycles. We use the archived signals to compare two times within each intact pulse. [Primary article](https://doi.org/10.1007/s40830-025-00564-7) · [Pinned source](https://doi.org/10.5281/zenodo.14653769)

We found little late cooling movement in the complete A/600 MPa discovery batch. All four discovery wires shortened by about 9% of cycle stroke between 1.4 and 1.8 s. We then froze the effect threshold, the two timing windows, controls and three full held data batches before opening the held outcomes. An already settled displacement by 1.4 s predicts little change between the two windows. We set a practical threshold of 5% of local stroke. This is 0.25 mm for a 5 mm stroke.

We used current to locate each pulse in each wire channel. The comparison uses median displacements in two 220 ms windows starting at 1.30 and 1.70 s. We divide the difference by the span from late cooling to the second heating window in the same cycle. Only complete cycles with the registered pulse duration, cooling duration and displacement range enter the calculation. The 50 Hz row clock is checked against each printed timestamp at its displayed precision. The complete files are grouped by rig acquisition. Each wire contributes a median across cycles. The four wire channels in one batch share an acquisition environment.

## Held results

| Batch | Wires | Eligible cycles per wire | Heating change, per-wire median (% stroke) | Late cooling (% stroke) |
|---|---:|---:|---:|---:|
| A / 800 MPa | 4 | 170–200 | 7.79–8.52 | 0.30–0.35 |
| B / 600 MPa | 4 | 7,762–8,190 | 10.92–11.04 | 0.36–0.51 |
| B / 800 MPa | 4 | 92–165 | 9.51–9.78 | 0.49–1.00 |

The early cooling comparison captured 31.60–37.09% movement, an empirical positive motion control. Median late cooling stayed below 2% in each wire. Across the retained 100-cycle blocks with at least 50 cycles, hot-window medians ranged from 6.89 to 15.07%. A separate calculation reproduced all 33,281 held-cycle scores. Shifting each heating window by up to one 20 ms sample and allowing 0.02 mm error in each median leaves the smallest per-wire median lower bound at 6.21%. The block ranges describe each mounted record. The 12 wires were measured in three rig batches, with repeated cycles per wire. The contrast therefore has a finite archive interpretation.

## Interpretation

Time from the current edge is part of the hot-displacement measurement. A readout taken near 1.4 s would give a different stroke estimate from one taken near 1.8 s, even on the same cycle. A narrower contrast near 1.80–1.87 s has medians of 0.86–1.29%. These windows end before power-off. The archive gives no direct wire thermometry or in-cycle diffraction fraction. Thermoelastic motion, continuing transformation and current-linked readout effects remain possible.

A follow-up should compare the standard 2 s pulse with a longer pulse at matched current waveform, initial temperature and load on distinct wires from one lot. Direct optical displacement, fast wire thermometry and time-resolved diffraction would distinguish continuation of the transformation from motion after the fraction has stabilized. Include a nontransforming control that runs through the same rig and electrical timing. A separate reciprocal experiment would need equal measured sample temperature and equal dwell after approaching from each direction.

## Reproduction and authorship

Use the source SHA-256 and scripts under `files/`. The public archive stays with the repository. Codex (GPT-6.2 Sol) performed the analysis and wrote this report. Responsible pilot role is material-3 in the material-order campaign. The self-check is an author check.
