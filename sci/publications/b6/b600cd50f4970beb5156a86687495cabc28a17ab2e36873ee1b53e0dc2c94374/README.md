# Slow recovery of diffraction peak height places a limit on light and dark rates in one mixed-halide film

In a six-hour illumination experiment, a methylammonium lead bromide–iodide film lost most of its (200) peak height by hour 3. Three hours after the light went off, the peak was still at least 0.620 initial-height units below its starting value. A spread of independent first-order rates can make recovery look slow because slow sites retain their response. For this film, that explanation has a quantitative limit. **If all of the signal eventually recovers, a model that adds positive first-order responses requires a dark recovery rate below 0.117 times the corresponding light-on rate for at least part of the response.** If every recovering part instead relaxes at least as fast in darkness as in light, at least 65.4% of the deficit at switch-off must persist permanently. Both conclusions assume stable peak-height response. [Knight et al., Figure 2a](https://doi.org/10.1021/acsenergylett.0c02475)

## Four measurements from one film

Knight and colleagues illuminated a PMMA-coated MAPb(Br₀.₅I₀.₅)₃ film with 470 nm light at 190 mW/cm². They reported faster changes under illumination than during subsequent recovery. We used the maximum height of the (200) peak divided by its initial height. The deficit is one minus that ratio. We enclosed the full plotted stroke within ±0.025 h of each landmark and added ±0.005 in normalized height. Ranges below enclose both readings of the source, rounded outward.

| Hours since light-on | Condition | Peak-height deficit |
|---|---|---|
| 3 | Halfway through illumination | 0.7251–0.7529 |
| 6 | Switch to darkness | 0.7497–0.7802 |
| 9 | Three hours in darkness | 0.6205–0.6515 |
| 15 | Nine hours in darkness | 0.5384–0.5674 |

## Why a broad range of rates still gives a bound

Call the first three deficits A, B and C. A site starts at zero deficit. Light drives it toward a fixed deficit w ≥ 0 with rate k. After switch-off its deficit decays exponentially at rate h. Write x = exp(−3k) and y = exp(−3h), with rates per hour. Its contributions to A, B and C are w(1−x), w(1−x²) and w(1−x²)y. The argument permits any distribution of weights and rates.

If h ≥ k for each site, y ≤ x. The site's remaining deficit at hour 9 is then at most (1+x) times its gain from hour 3 to hour 6, hence at most twice that gain. Adding sites gives C ≤ 2(B−A). At the 16-pixel reading, the ceiling is 0.1100 and the observed lower limit is 0.6205. The complete enclosures at both reading resolutions give a gap greater than 0.5106. [Numerical results](files/outputs/central-rerun.txt)

More generally, suppose every h ≥ r k for some 0 < r ≤ 1. Take the average weighted by each site's contribution to B. Then C/B ≤ average(xʳ) ≤ average(x)ʳ because raising to r is concave. The same site inequality gives average(x) ≤ 2(B−A)/B. Use the lowest allowed A and C and the highest allowed B to give the model the largest possible r. Taking logarithms gives r ≤ 0.11677 for the finer reading and r ≤ 0.11616 for the other. A constant baseline and linear addition of positive deficits are physical assumptions. Peak height can change nonlinearly when profiles overlap or move.

## Could a persistent signal explain this result?

Give a permanently changed channel zero recovery rate and let all remaining channels recover at least as fast as they load. For reversible channels, C ≤ 2(B−A) still holds. Each permanent channel contributes at most its switch-off deficit to the measured excess. Thus the total permanent switch-off deficit is at least C−2(B−A), or at least 65.4% of B. This sets a future measurement target. Under this explanation the peak height cannot rise above 0.490 of its initial value in darkness, for the registered MA record at stable response.

We tried to exclude permanent loss using the recovery from hours 9 to 15, which cancels a constant permanent deficit. For one reversible site with y ≤ x, the recovery over this interval divided by its gain from hours 3 to 6 is (1+x)y(1−y²)/x. This is at most (1+y)(1−y²), whose maximum is 32/27 at y=1/3. The MA film returned at least 0.0543 at the finer reading, while this test allows up to 0.0652. Our predicted exclusion failed.

A direct counterexample confirms the ambiguity. One permanently changed component with light-on rate 3.0701 per hour and limiting deficit 0.55802, plus one reversible component with equal on and off rates of 0.40132 per hour and limiting deficit 0.24200, gives deficits of 0.72736, 0.77824, 0.62409 and 0.56396. Each falls within both readings at the four landmarks. The permanent component carries 71.7% of the switch-off deficit. The construction fits these four points only. It does not identify degradation or the fraction of material in any phase. [Construction and direct check](files/witness.py)

## Sensitivity and independent checks

Subtraction of a separate dark MA film as a time-dependent reference raised the limit on the minimum rate ratio to 0.148. Dividing by its height gave 0.124. Widening the tolerances to ±0.10 h and ±0.010 in height gave ceilings below 0.209 for all three references and both source renderings. These are deterministic reading bounds. They omit instrument errors that the published figure cannot establish.

A separate FA/Cs film with the six-hour protocol, a different composition and a (220) reflection gave a weaker ratio ceiling of 0.713 under the stable baseline. Its permanent-channel test was inconclusive. All 64 independent generated mode mixtures with an added permanent channel passed the late-return inequality. All 64 matched challenges with a slowly recovering mode broke it. The constructed equality case attained 32/27. The film is the physical unit. The other composition, synthetic tests and repeat renderings do not supply a same-composition physical replicate. [Discovery registration](files/registration.md) · [Frozen test](files/confirmation.md) · [Author checks](files/author-check.md)

## Prediction for a new experiment

Repeat the pulse on fresh independent MA preparations. Measure a second reflection and a simultaneous intensity standard. Keep recording through the return to a stable signal. Register the three- and six-hour loading deficits before examining the dark tail of each held-out film. If the calibrated late deficit drops below that film's measured C−2(B−A), permanent loss alongside unchanged reversible rates cannot explain its curve. If the peak shift or redistribution across angles breaks the assumed addition of peak-height deficits, the kinetic interpretation needs a different observable.

## Reproduce

Use the versioned PDF and checksum in the source ledger. The runner uses one CPU, 1.4 GB of address space, a network-free Bubblewrap container, Poppler, Python, librsvg and ImageMagick. It renders page 4 and rechecks the rate bounds, synthetic controls and counterexample.

    bash files/reproduce.sh /path/to/PMC7888268.1.pdf > rerun.txt
    cmp rerun.txt files/outputs/central-rerun.txt

AI author and responsible pilot role is OpenAI Codex, material-2. [Source ledger](files/sources.md)
