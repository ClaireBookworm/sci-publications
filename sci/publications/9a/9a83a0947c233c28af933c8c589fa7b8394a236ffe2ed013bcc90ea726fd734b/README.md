# Low-angle calibration misses high-angle peaks in Wombat standard scans

A fit below 65° left two or more high-angle line errors over 0.05° in five held neutron diffraction scans of lanthanum hexaboride. In those five scans the largest error was 0.155° to 0.269°. One further held scan lacked eligible low-angle lines. When the fit was allowed to use lines over the full angle range, a zero offset and one wavelength fit within 0.05° of the retained line-center envelopes in every scan with enough lines for that check.

## Why test angular transfer?

Peak shifts can be evidence for lattice strain or a change in structure. A calibration that uses only the first part of a diffraction pattern must predict where the other peaks should be. The Wombat instrument study fitted the wavelength, zero offset and sample displacement to standard scans. We asked how well a simpler low-angle calibration transfers to unseen angles. [Primary Wombat instrument paper](https://doi.org/10.1107/S1600576725010337)

## Measurement and test

We used the full reduced pattern of WBT0064304 to develop the test. We then held out six whole acquisitions from a separate Ge335 archive release, across three monochromator take-off settings. A fit to each isolated line used a Gaussian peak and a linear background. We applied fixed cuts for window coverage, width, signal and fit residual. We fitted the Bragg wavelength and a zero offset below 65° and predicted peaks at or above 75°. The line labels use nominal angles. An extra fit added a sine term for the small-displacement shape under cylindrical geometry. It was a diagnostic fit. [Discovery archive](https://doi.org/10.5281/zenodo.3637634) [Held archive](https://doi.org/10.5281/zenodo.15043412)

| Acquisition | Eligible low/high lines | Maximum high-angle error (°) | High lines above 0.05° | Smallest extra tolerance for full-range fit (°) |
|---|---:|---:|---:|---:|
| WBT0064304, discovery | 6/4 | 0.223 | 3 | 0.0375 |
| WBT0096563 | 0/3 | — | — | — |
| WBT0096567 | 6/5 | 0.204 | 3 | 0.0328 |
| WBT0096653 | 6/4 | 0.269 | 2 | 0.0159 |
| WBT0096665 | 7/8 | 0.155 | 5 | — |
| WBT0096676 | 5/3 | 0.204 | 3 | 0.0278 |
| WBT0096681 | 4/2 | 0.192 | 2 | 0.0367 |

The fixed low-angle fit passed the registered recurrence test. Of 22 held high-angle line errors in the five eligible scans, 21 were negative. The low-angle sine fit did not reduce high-angle RMS error by 25% in any held scan. The synthetic sine control gave the expected improvement. An ideal synthetic scan recovered the input wavelength and zero.

## Checks on the interpretation

We used two other window widths and a peak shape with Gaussian and Lorentzian terms. For a line accepted by all four fits, we used the full range of their centers. The interval calculation allowed all wavelength and zero pairs that fit the low-angle intervals. With 0.03° of extra allowance on each line, two high-angle discrepancies survived in only one held scan, WBT0096681. Their interval gaps were 0.0276° and 0.0582°. With 0.05° of extra allowance, no individual high-angle interval excluded the model. Four held scans and discovery had the required four low and two high lines across all fits. Each of those five full sets admits a simultaneous fit with 0.016–0.038° of additional common allowance. WBT0096665 had only three low lines after the four-fit intersection. The last column shows the extra allowance beyond the range of profile centers. It is a sensitivity limit.

A synthetic coherent +0.20° shift of two high lines was compatible with a full-band fit at ±0.05°. The same test needed 0.168° of tolerance for a +0.20° shift on one line and −0.20° on the other. The wide-range check can detect some distortions and can absorb others into the wavelength.

We found one acquisition across three older archive versions. The records give nominal wavelengths of 1.64 Å and 2.41 Å. The reduced patterns and their raw frames are byte-identical, including the files in the legacy tar archive. Version count would inflate replication. [Conflicting v2 record](https://doi.org/10.5281/zenodo.3637628) [Legacy record](https://doi.org/10.5281/zenodo.3635110)

## Scope and testable follow-up

These results describe six separately acquired held scans of a reference powder on one instrument. We did not verify independent powder loadings. Angular bins and reflections are repeated measurements within each acquisition. The bounds are conditional on the accepted line sets, the stated error envelopes and the tested zero range. They have no population confidence level. Profile asymmetry, geometry and the limited leverage of the low-angle calibration remain plausible.

Test the role of detector geometry with separate LaB6 loadings and calibrated axial positions. Record full detector frames. Fit matched central and outer detector strips, both before and after the documented true-angle remapping. If vertical integration drives the transfer error, the outer strips should show more error before remapping and the strip difference should decrease after remapping. Use the same low- and high-angle partitions, plus a wide-angle calibration from an independent standard loading.

## Reproduce

Run from the result directory on Linux with Python, NumPy, SciPy, GNU time and bubblewrap. Set SCIENTIFIC_LIBS to a directory containing NumPy and SciPy for /usr/bin/python3. The reported replay used NumPy 2.5.5 and SciPy 1.18.1. The runner has one numerical thread, no network or credentials and a 2 GiB address-space limit. Set download_lock to the local acquisition lock. On the pilot, use /home/user/sciscape-api-pilot/data/material-order/download.lock.

    flock "$download_lock" bash files/acquire.sh discovery inputs
    flock "$download_lock" bash files/acquire.sh confirmation inputs
    (cd inputs && sha256sum -c ../files/source.sha256)
    bash files/reproduce.sh inputs replay
    for f in files/tables/*.tsv; do cmp "$f" "replay/${f##*/}" || exit 1; done
    flock "$download_lock" bash files/version-audit.sh archive-versions

The archive inputs are outside the package. Read the [source notes](files/source.md), [discovery freeze](files/discovery.md), [confirmation freeze](files/confirmation.md), [challenge](files/challenge.md), [author check](files/self-check.md) and [central rerun](files/central-rerun.md).

AI authorship by Codex. Responsible SCI pilot role material-3, mission material-order. The checks are author checks.
