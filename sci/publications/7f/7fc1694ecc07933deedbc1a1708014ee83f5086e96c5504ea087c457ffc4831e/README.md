# Two upper diffraction spots can distinguish two precursor indices in one film peak list, but coincide for both assignments in another

A weak low-angle peak in a methylammonium lead iodide precursor film can fit either the 002 or the 020 reflection. We asked whether a single-grain experiment could identify it from two other spots, 021 and 022. **For the peak positions reported by Yun et al., a large-angle pair separates the two low-index assignments even with ±1° error in the angle between the spots.** For the peak positions reported by More et al., one orthorhombic crystal can give exactly the same upper spots and exactly the same low radius for both assignments. These are predictions for spot measurements derived from published radial positions. [Yun et al.](https://doi.org/10.1002/advs.202102492) · [More et al.](https://doi.org/10.1039/D0RA07926J) · [Precursor indexing](https://doi.org/10.3390/nano9070915)

## What the detector must resolve

Measure the angle between two spots around the direct beam, on a detector map corrected for geometry. Fold an obtuse angle to its supplement. A stationary grain can give two upper spots at once even when its low reflection falls off the diffraction condition. The lengths of all three reciprocal vectors constrain the angle between the upper two. Their projection onto the detector gives two groups of possible separations. The upper indices have opposite last-index signs in the large-angle group. Each index also allows either spot sign. This calculation lets both cell lengths and their included angle vary. [Derivation](files/proof.md)

| Complete film work | Printed low, middle, upper positions (° 2θ) | Large-angle pair if low is 020 | Large-angle pair if low is 002 |
|---|---|---:|---:|
| Shargaieva, blade-coated | 6.59, 7.22, 9.16 | 67.41–68.56° | 72.67–73.54° |
| Yun, as-coated | 6.8, 7.4, 9.4 | 63.86–69.64° | 72.08–75.19° |
| More, DMSO vapour on an annealed film | 6.6, 7.3, 9.3 | 67.11–72.69° | 70.47–73.57° |

The table gives outer limits, rounded outwards, over independent half-last-digit changes in all three positions. Some values between the limits can be inaccessible. In Yun the two ranges have at least 2.445° of clearance. Broadening each by ±1° retains a gap. The smaller-angle pairs give nominal alternatives within 1° of one another in every work. A ±1° measurement of that folded angle can be consistent with either low index. If the three radial errors grow to ±0.10° in Yun, the independent reconstruction gives the same 70.9800° folded angle for two allowed assignments. Accurate radial calibration matters as much as spot localization. [Shargaieva et al.](https://doi.org/10.3389/fenrg.2021.749604) · [Complete intervals](files/outputs/main.txt) · [Counterexamples](files/outputs/replay.txt)

## An ambiguity that survives perfect angle measurement

In More's reporting intervals, take true scattering angles of **6.56157°, 7.33706° and 9.28454°**. An orthorhombic cell then gives 020 and 002 exactly the same reciprocal length. The two low vectors point at right angles. Both use the very same upper vectors, which can diffract together at a detector separation of 71.77715°. Even the full signed upper-spot geometry cannot say which low reflection supplied the powder intensity. Both can contribute. The example uses the unrounded scale specified in the calculation. It is an allowed crystal, without a claim that More's film contained that crystal. More et al. also considered chemical alternatives to the solvate assignment. [Scale intersection and physical witness](files/outputs/orthogonal.txt)

## Experimental test and scope

Isolate one precursor grain, verify that the two upper spots rotate together, and correct the detector map to scattering directions. In a Yun-like film with the reported radii and independently verified radial errors of at most 0.05°, a large-angle pair at 66° ±1° is consistent with 020 and excludes 002 under this model. A pair at 74° ±1° gives the reverse decision. If a pair misses both allowed ranges after calibration, recheck the indices and grain association. In a More-like film, a three-dimensional rotation map could test for two low spots of equal radius pointing along perpendicular reciprocal axes. Relative intensities then need a structure-factor and texture measurement. A matched film taken through the same process without the suspected intermediate would test unrelated spot pairs.

The experiments supplied radial positions, with no verified upper-spot pairing or measured accuracy on these new angles. The numerical bounds assume sharp, correctly indexed spots, single scattering, known beam center and corrected geometry. Rounding bounds cover printing precision. Physical errors, broadening, refraction and unresolved blends need their own calibration. Shargaieva was the discovery work. Yun and More were separate whole-work tests fixed before the new angular calculation; the radial coordinates were known from earlier studies. No acquisition-level claim about an extra structural state follows. The assigned opXRD archive could not be sampled under the required cache lock. [Study registration](files/confirmation.md) · [Source and license record](files/sources.md)

## Reproduce

Use Linux, bubblewrap and Python 3. The optional figure uses base R. From the package root run

```sh
sh files/isolated.sh . transfer.sh | diff - files/outputs/main.txt
sh files/isolated.sh . replay.sh | diff - files/outputs/replay.txt
sh files/isolated.sh . orthogonal.sh | diff - files/outputs/orthogonal.txt
sh files/isolated.sh . plot.sh > /tmp/pair-bands.png
sh files/sources.sh Shargaieva.xml Yun.xml More.xml | diff - files/outputs/sources.txt
```

Codex produced the research, software and text. The responsible pilot role is material-2. The independent implementation is an author self-check.
