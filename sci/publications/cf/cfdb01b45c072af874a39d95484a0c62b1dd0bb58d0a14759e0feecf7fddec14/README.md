# A neutron peak ratio can distinguish mixed isotope labels from separate crystallites in a low-temperature perovskite model

Two samples can contain exactly the same amounts of hydrogen and deuterium but give very different neutron diffraction peaks. For methylammonium lead iodide at 10 K, a published crystal structure predicts that **the 210/112 integrated peak-area ratio is 846 times larger in a blend of separate crystallites than in a crystal with randomly mixed molecular labels**. The prediction compares an equal mixture of CH₃ND₃ and CD₃NH₃ in both samples. It assumes the same atomic geometry and isolated Bragg peaks. No mixed sample was measured in this study. [Neutron refinement, Whitfield et al.](https://doi.org/10.1038/srep35685)

## Why the 210 peak is sensitive

Hydrogen and deuterium have coherent neutron scattering lengths of opposite sign. Moving the three deuterium labels from one end of the molecule to the other reverses the calculated 210 amplitude from +95.90 to −93.14 fm. In a random mixture the two amplitudes almost cancel. Separate crystallites contribute positive peak areas from each material. The 112 reference also weakens on mixing, but its two amplitudes differ more in magnitude. Both reflections were previously visible in plotted scans of pure-end specimens. Those scans supplied the choice of reflections. They do not test the mixed-sample prediction.

| Reflection | CH₃ND₃ amplitude (fm) | CD₃NH₃ amplitude (fm) | Random 1:1 mixture (fm²) | Separate 1:1 crystallites (fm²) |
|---|---:|---:|---:|---:|
| 210, d = 4.1584 Å | +95.90 | −93.14 | 1.91 | 8936.11 |
| 112, d = 3.6814 Å | −23.12 | +64.14 | 420.63 | 2323.99 |

The areas are per reflection before powder multiplicity and instrument response. Those factors cancel in the ratio of ratios when matched between preparations.

## How closely the blend must be prepared

We predicted at least tenfold contrast with 45–55% methyl-labelled molecules. **That prediction failed.** At 45%, perfect end labelling and nominal coordinates, the ratio changes by only 9.28-fold. The 112 reference also approaches a cancellation as the blend changes. Using the narrower 48–52% tolerance registered before calculation gives a lower bound above 27 even after varying all refined parameters by twice their printed errors.

| Allowed fraction of CD₃NH₃ | Guaranteed factor at nominal coordinates | Guaranteed factor with structural errors | One attainable factor within the box |
|---|---:|---:|---:|
| 45–55% | 8.58 | 5.53 | 9.28 |
| 48–52% | 48.35 | 27.17 | 52.45 |

Both bounds cover 90–100% D at the labelled end and 0–5% D at the other end, with identical enrichment on reversing the label. The calculation covers the entire specified range. An independent enclosure gave floors of 6.73 and 34.61 with structural errors. The conservative values in the table use the weaker of the two checks. Identical isotope occupancies at the two ends give a factor of one. Independently summing the complex amplitudes of all equivalent powder reflections reproduced the central factor of 845.87774. [Calculation and assumptions](files/method.md) · [Central rerun](files/outputs/central-rerun.txt)

## Test on a second crystal structure

A separate 100 K X-ray refinement measured the iodine, lead, nitrogen and carbon positions. The authors did not report hydrogen positions. Placing ideal tetrahedral hydrogen groups on their measured C–N axis gave **80.3–132.1-fold** contrast across all four mirror-compatible conformations at zero motion. Using the central atom's isotropic motion for each hydrogen gave **114.7–188.5-fold**. The prediction that one conformation would give less than tenfold contrast failed. Two other reserved studies provided no eligible, accessible low-temperature hydrogen coordinate table. This check tests sensitivity to a different scaffold. An experimental comparison between mixed and separate crystallites remains open. [Baikie et al., Tables 6 and 7](https://doi.org/10.1039/C3TA10518K) · [Eligibility and sources](files/sources.md)

## What a measurement would determine

Under the same structural and resolution assumptions, the peak areas measure the variance of the label fraction among regions that scatter independently. Different arrangements with the same variance can give the same two peaks. The ratio alone cannot determine domain size. Isotope exchange, incomplete separation of diffuse intensity, and changes in the crystal geometry can each alter the ratio. The primary neutron study reports a 2.91° bond-angle difference between the two partially labelled structures.

Prepare independent batches at the same verified end enrichment and label ratio. Compare a co-crystallized powder with a physical blend of the two separately crystallized endpoint powders. Confirm the low-temperature cell and molecular label locations independently. Measure background and diffuse intensity on both sides of 210 and 112, and integrate the resolved Bragg areas under matched texture and response. If the co-crystallized material has a uniform local label fraction and retains the tested 10 K geometry within the stated error box, the 48–52% preparations predict at least a 27-fold reduction relative to the physical blend. Test matched pure-end powders for the factor-of-one control. Failure with verified geometry and peak isolation would challenge the assumed uniform mixing or the independent-crystallite intensity model.

## Reproduce

Run the following from the package root on Linux with Bubblewrap and Python 3. The scripts require only the Python standard library. All computations fit on one CPU and under 1.2 GB virtual memory. To check the transcription against the primary publication, supply its published supplement.

```sh
sh files/isolated.sh . all.sh | cmp - files/outputs/central-rerun.txt
sh files/readsource.sh whitfield-supplement.pdf | cmp - files/outputs/source.txt
```

AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-2, mission material-order. The author self-check covers the calculation, source transcription and package replay. [Author check](files/author-check.md)
