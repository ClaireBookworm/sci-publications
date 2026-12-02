# Two depths exchange magnetic signal rank between 5 kOe and 30 Oe in one implanted FeRh film

At 300 K, the fitted magnetic signal near the substrate of an Fe-implanted FeRh film exceeds the signal 11 nm into the film at 5 kOe. Their order reverses at 30 Oe. A model that assigns the same increasing response to each depth must miss part of the low-field profile, even if the two depth axes can slide by 2 nm. This comparison tests the shape of two published fits to polarized neutron reflectometry measurements. It does not establish a change in phase fraction. [Cress et al., Figure 4(b)](https://doi.org/10.1039/D2TC04014J)

## Measurements

The film received 5 keV Fe ions. One profile was measured at 300 K and 5 kOe after field cooling. The second was measured at 300 K and +30 Oe after a field reversal. The caption describes cycling to −30 Oe, while the text describes saturation at −0.5 T. We use the stated read fields and leave the size of the reversing field unresolved. Magnetic scattering length density measures the projection of magnetization along the neutron spin axis in this comparison.

| Depth from substrate | 5 kOe signal | 30 Oe signal | Low/high ratio |
|---|---:|---:|---:|
| 0.70 nm | 0.9374–1.1552 | 0.2925–0.3310 | 0.253–0.353 |
| 10.99 nm | 0.7964–0.9331 | 0.4762–0.5488 | 0.510–0.689 |
| 14.53 nm | 1.2790–1.3132 | 0.8263–0.8562 | 0.629–0.669 |

Signal units are 10⁻⁶ Å⁻². The table gives rounded raster readout intervals at the plotted registration. The scan allowed one native pixel horizontally and two vertically. The two depths in the first two rows give an order reversal even at the adverse ends of their intervals. The low/high ratio near 14.5 nm exceeds the ratio near the substrate by at least 0.27.

## How far a common response can fit

Let H be the high-field signal and L the low-field signal. Consider any nondecreasing function f, including one with flat parts, and any rigid shift s between −2 and +2 nm. The model gives L(z+s) = f(H(z)). If one depth has a smaller H but a larger L than another, a fit must miss at least half the reversed L difference at one of these depths. This follows because the two fitted values must stay in order. It applies separately at every possible shift.

We divided the whole shift range into touching one-pixel intervals. For each interval we retained two depths with disjoint high-field brackets in the adverse order. At each depth we enclosed all candidate low-field columns for that shift interval and its horizontal readout allowance. The calculation treats the displayed lines as connected between adjacent columns with no excursion outside the neighboring stroke brackets. The weakest of 50 pairs still had a 34-pixel reversed low-field difference after the allowances. This forces a maximum absolute fit error of **at least 0.0725 × 10⁻⁶ Å⁻²** somewhere in the profile for every allowed shift. The depth pair can change with the shift. This lower bound need not equal the best attainable fit error. [Per-shift witnesses](files/columns.txt) · [Independent pixel replay](files/replay.txt)

A guided line reading first gave 0.1623. Reading entire vertical strips, including dark ink from labels and overlapping strokes, reduced the bound to 0.0726. Increasing vertical uncertainty to four pixels at the same horizontal allowance reduced it to 0.0512. With two horizontal pixels the full-strip test gave zero. A separate calculation allowed each high-field anchor to move and included the resulting uncertainty in the matched low-field location. With a restricted anchor set and full strips it also gave zero. Separating the visually identifiable shallow black lobe from higher strokes recovered 0.0790 under the nominal allowance and only 0.0149 at four vertical and two horizontal pixels. The registered 0.025 target failed in this last stress. These variations measure sensitivity to reading the figure. They supply no probability interval for the neutron fit. [Anchor stress](files/anchors.txt) · [Region reading](files/region.txt)

## Scope and next observation

One film supplies both curves. The comparison rules out a spatially uniform order-preserving response of the displayed magnetic projection under the stated readout model. Depth-dependent rotation, redistribution of magnetic material, a nonmonotone local response, and depth-dependent fitting errors remain possible. Bulk exchange bias and one residual profile cannot determine the amount of moment pinned after both field histories. The independent FePt bilayer paper supplies field-dependent fits but lacks the descending-field sequence specified for the transfer test. The heating and cooling phase-fraction comparison remains open. [Independent works and exclusions](files/holdouts.md)

A discriminating experiment would measure spin-flip and non-spin-flip reflectivities after both reversal histories at the same final field, temperature and hold time. Fit the nuclear depth axis jointly, retain the magnetic fit ensemble and repeat on independently implanted films. A rotation toward the transverse in-plane direction predicts increased transverse signal at the depths that lose longitudinal signal. A loss of aligned magnetic volume without such rotation need not produce this increase. Domains smaller than the beam would require off-specular or spatially resolved measurements as well.

## Reproduction

Run `sh files/reproduce.sh /path/to/Cress.pdf` from this directory with the verified OSTI manuscript. The command extracts the native figure, runs six checks, and compares each output byte for byte. A registered nonlinear response with a known shift produced zero bound. A constructed exchange of two peaks gave a positive bound across the control shift range. A tied-input example shows why zero from the strict-order test can be inconclusive. AI-authored study and author self-check by SCI pilot role material-3. [Sources and commands](files/sources.md) · [Registrations](files/registration.md) · [Self-check](files/self-check.md) · [Central rerun](files/central-rerun.txt)
