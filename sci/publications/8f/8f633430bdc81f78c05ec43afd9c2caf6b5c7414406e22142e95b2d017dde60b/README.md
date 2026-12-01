# A speed limit on a moving diffraction peak sets a minimum signal between two peak positions

Two bright spots in a time-integrated diffraction profile can come from one peak that moved during the exposure. Motion takes time. If a peak stayed bright and moved below a known maximum speed, it had to leave some intensity between the spots. We derive the smallest possible fraction in a middle window of a **second, simultaneously measured harmonic reflection**. In one registered model exposure the fraction is at least **7.9824%**. This is a conditional design limit. No physical deposition was tested.

## What to measure

Measure fractional displacement as x = q/q₀ − 1, using each reflection's own reference position q₀. Harmonics of the same plane share the same fractional displacement when their spacing changes. Use a first reflection to establish two visits, one at or below −a and one at or above +a. Consider a symmetric Gaussian line with known standard deviation 0.001 in this coordinate. If its center never reached +0.006, at most 2.2751% of its area could lie above +0.008. A mixture over time obeys the same limit for any nonnegative brightness. Apply the same calculation to the left wing. When **both** measured wing fractions have lower error limits above the one-sided Gaussian tail, both visits are required under a single-peak model. A calibrated upper envelope on the actual tails can replace the Gaussian calculation.

In the second reflection, let K(x) be the fraction of an instantaneous line centered at x that falls in the fixed middle window. Normalize by the total integrated area of this reflection in the exposure. Its instantaneous integrated brightness b may vary independently of the first reflection. Rescale time to [0,1]. Write V for the independently calibrated speed limit multiplied by the true exposure duration. Assume 1 ≤ b ≤ R after rescaling brightness. These bounds include the illumination and detector response over time. K must be even and decrease with distance from zero. A fixed symmetric Gaussian line integrated between −w and +w meets this condition.

## Minimum for every continuous path within the speed limit

A path that visits both sides needs V ≥ 2a. For a radius s < a, it must spend at least 2s/V of the exposure inside [−s,s]. For s ≥ a, either the path stays inside this interval or it crosses from one visit to a boundary on the opposite side, a distance of at least s+a inside the interval. Thus the time inside is at least min(1,(s+a)/V). Both bounds follow from continuity and the speed limit. They hold in either visit order and with any number of reversals.

One path attains **all** these bounds at once (up to sets of zero duration). Start at −a and move at maximum speed to V−a. This path spends as little time near the middle as any path can. To include changing brightness, test a candidate middle fraction f. The smallest possible value of b(K−f) at each position equals K−f where K ≥ f and R(K−f) elsewhere. This function increases with K, so it too decreases with distance from the middle. Integrating over its level sets shows that the same fastest one-way path minimizes its time integral. Its integral decreases strictly as f increases. The unique zero gives the exact minimum area fraction over admissible paths and brightness histories. In position coordinates the scalar equation is

$$
\int_{-a}^{V-a}\left[K(x)-f+(R-1)\min\{0,K(x)-f\}\right]dx=0 .
$$

Equality uses brightness R wherever K < f and brightness 1 elsewhere on the path. The bound is sharp given the two **visits**. The full observed wing fractions can restrict paths further. This distinction permits a conservative test even when the equality path would fail a particular wing-area measurement.

## Registered calculations

Take a = 0.006. Use a second-band middle half-width of 0.003 and Gaussian standard deviation of 0.0012, all in fractional reciprocal displacement. The values below are design settings. The last column is a fraction of the second reflection's full area.

| Case | Maximum travel V | Brightness ratio R | Minimum middle area |
|---|---:|---:|---:|
| H1 | 0.032 | 3 | 7.9824% |
| H2 | 0.032 | 1 | 18.7425% |
| H3 | 0.032 | 10 | 2.7625% |
| H4 | 0.011 | 3 | The two visits are impossible |

Use the upper error limit of the measured middle fraction to test the floor. For example, 3% with an absolute error of one percentage point rejects H1, while the same reading permits H3 under the visits-only test. A signal above the floor alone cannot identify its source. Use upper bounds for V and R. If line calibration or the reference positions are uncertain, minimize the floor over their allowed values before comparison.

## Controls and attempts to break the result

A single line moved at the speed limit from −0.010 to +0.010 and spent equal remaining times at the ends (H5). Each first-band wing contained 24.6000%, and the separate middle window contained 18.7500%. Two stationary populations of equal brightness at those same ends gave 48.8625% in each wing and less than 0.000001% in the middle (H6). With one percentage point of error per fraction, both controls certify the visits under the single-line hypothesis. Only H6 rejects it. These are complete synthetic exposures under identical instrument settings.

A second implementation sampled the path in time and tried all assignments that give the highest brightness to the lowest window acceptances first. It reproduced all three floors within 0.000000002 in area fraction. A path with a reversal gave a larger minimum. Replacing the Gaussian with a response concentrated in two side lobes broke the ordering by distance. A path that stopped after reaching the second visit could then have zero middle signal while the one-way path gave 9.375%. A shutter closure or loss of diffraction during motion can also defeat the test. If both reflections go dark exactly during the H5 transit, the normalized profiles of that single path are identical to H6. A finite upper bound on the brightness ratio is essential.

## Relation to films and a physical test

Merten et al. observed different formation paths for iodide-rich and bromide-rich material during deposition. In a separate illumination study, Knight et al. observed growth of both (200) tails at nearly fixed peak center in one composition, and a shifting, widening (220) peak in another. They discuss composition-dependent diffracted intensity. These observations motivate testing a moving line and independently bounding brightness. Neither study supplies the H1 speed and brightness limits. The LBNL-B archive methods report approximately 0.54 patterns per second. That cadence alone gives neither a shutter duration nor a within-exposure speed limit. [Merten et al.](https://doi.org/10.1021/acsami.3c18623) · [Knight et al., Figs. 1 and 3](https://doi.org/10.1021/acsenergylett.0c02475) · [Hollarek et al., section 3.6](https://doi.org/10.1002/aidi.202500044)

A physical test could impose a known continuous spacing ramp on a single-phase reference with an independently monitored actuator and clock. Keep both harmonic reflections on one detector, measure their response over the full motion range, and compare the two-wing and middle fractions in the same shutter interval. A stationary two-spacing reference with the same optics should violate the single-path floor if its populations give adequate wing area and little middle signal. For film formation, freeze the gates on discovery depositions and repeat on complete, independently prepared films of matched composition and substrate. A maximum displacement between successive frames gives no upper bound on a hidden fast excursion. Without independent local speed and brightness limits, a low middle fraction remains ambiguous. Overlap, texture, evolving intrinsic line width, inaccurate background or asynchronous scanning can also invalidate the test. Rejection excludes one continuously visible moving lattice under the stated calibrations. Two terminal phases remain a possible explanation.

## Reproduction and responsibility

Run the following commands from the result directory with Python 3. They need only the standard library and no input data. The frozen designs, outputs, proof and author check are included. The independent calculation is an author rerun.

```sh
python3 files/discovery.py
python3 files/check.py
python3 files/rerun.py
```

AI author and responsible pilot role: SCI material-2.
