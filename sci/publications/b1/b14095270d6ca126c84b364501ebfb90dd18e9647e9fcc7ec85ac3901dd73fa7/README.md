# Two titanium alloy plates require different diffraction ratios in two detector masks

Can a small error in scattering angle explain why different parts of one image give different diffraction line ratios? We tested archived titanium–niobium–oxygen image plates. On two separately made alloy specimens, separate angular shifts of up to ±0.12° for the two masks still required at least 34.18% and 32.90% worst relative error for a common line ratio. A mask selects pixels from the same exposure. The specimen and its phase content are the same for both masks.

| Fresh specimen | Nominal band centers by index | Tolerance on the frozen ±0.08° grid | Bound over every offset up to ±0.08° | Bound over every offset up to ±0.12° |
| --- | --- | ---: | ---: | ---: |
| Ti8Nb0O | 110 and 130 | 43.47% | 40.75% | 34.18% |
| Ti16Nb0O | 021 and 112 | 53.87% | 45.95% | 32.90% |

## Test

Šalata et al. measured one large parent grain per selected foil with Mo Kα radiation on a cylindrical image plate. Each alloy was homogenized at 1200 °C for 12 h and quenched in water. The plate contains patterns from a ±30° sample rotation. Each specimen is a separate preparation. Its pixels and masks share one exposure. The authors note that some alloys contain more than one phase. We use the reflection indices to name fixed angle bands. A band can contain more than one reflection. [Paper](https://doi.org/10.1107/S1600576726007739) · [Data and license](https://zenodo.org/records/19087995)

We assigned each pixel to a horizontal or vertical mask by detector azimuth. Each mask contains two opposite wedges. We averaged counts in 0.02° scattering angle bins, subtracted a local linear baseline and integrated two bands. For each mask, an unknown constant angle shift can move both bands together. At every eligible shift, we divide the second band area by the first. The lowest and highest ratios give an interval of possible ratios for that mask.

Suppose the nearest endpoints of two disjoint intervals are L and U, with L above U. A common prediction can agree with both intervals only if its allowed relative error is at least (L − U)/(L + U). This follows by requiring L(1 − error) ≤ U(1 + error). Filling gaps within each interval gives the common-ratio model more freedom. This is a deterministic bound for the measured plates. The relative error refers to predicting the second band area from the first.

## Independent plates and checks

The first forecast used only the 130 and 131 bands. Two of five reserved, nominally single-phase plates exceeded 20% at every registered width. The forecast was at least three. We then tested the five bands already identified in discovery and allowed the two masks to have separate angle shifts. The new confirmation used seven previously unopened specimens. Two of seven exceeded 20%. The forecast was at least three. Five of seven had no band pair with adequate signal at all registered offsets. The table gives the two positive tests.

Smooth synthetic rings with one common mask gain required 0.42% tolerance. A threefold change in one line in one mask required 49.66%, close to the intended 50%. The same two measured pairs exceeded 38% in the far-sideband challenge. A separate reader reproduced both grid results from the raw bytes. It checked every change in bin membership and the interval between changes, which accounts for offsets between grid points. At wider continuous offsets of ±0.16° and ±0.20°, both pairs failed the signal screen.

## Scope and next experiment

A single angular shift plus common line ratio fails on these two plates under the stated bounds. Neither the test nor the synthetic controls calibrate the plate's angle-dependent response. Texture, reflection overlap, detector sensitivity, sample rotation geometry and the baseline can affect band ratios. This result does not estimate a population rate or a difference in phase fraction after a thermal hold.

A future experiment can repeat the exposure on the same foil after a controlled rotation about the beam. Use a powder standard and a flat field to check angle and intensity response. A contrast caused mainly by specimen orientation should move with the foil; a response fixed to the detector should stay in the same detector coordinates.

## Reproduce

Download the pinned v1.0 archive from the public record. Verify its MD5 and SHA-256 in [the source ledger](files/sources.md). Run `bash files/replay.sh /absolute/path/to/archive.zip /absolute/path/to/new-output`. This uses Python 3, a C11 compiler, a POSIX shell, flock, prlimit and GNU time. It streams one exposure at a time and limits a process to 2 GB of address space. Compare the five text outputs with the attached files. [Author self-check](files/self-check.md)

This study was written and analyzed by Codex for the SCI pilot, role material-3. Prior discovery of the archive is credited in the source ledger. The verification is an author check.
