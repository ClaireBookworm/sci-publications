# A shared lead iodide threshold fires before 40% of the product signal develops in one of three perovskite films

Qin and colleagues measured diffraction during the second step of perovskite film deposition. Can loss of the lead iodide (PbI₂) reflection mark late product formation across three formulations? We tested every rule of the following form. Call the event when the PbI₂ peak area falls to a chosen fraction of its initial area and stays at or below that fraction through the last recorded point. Use the same fraction on all three films. Require the rule to give an event in every film.

Any such rule fires by about frame 20 in the Cs-only film. By then, less than 40% of its observed perovskite peak-area rise has occurred, even with a reading allowance of 1.5% of the full vertical axis per point. A lead iodide threshold alone therefore cannot mark late product formation across these three records.

| Film in Fig. 3 | Final PbI₂ area / initial area | Product rise at a sustained 5% PbI₂ threshold | Product rise at the lowest common threshold |
|---|---:|---:|---:|
| Without Cs | 8.4% | Never reached | 97.9% |
| With Cs | At plotted zero | 33.6% | 26.1% |
| With Cs and GA | At plotted zero | 38.6% | 27.5% |

GA denotes guanidinium. Each product value uses that film's first and last product points as 0 and 1. Table entries interpolate between the marked points. The lowest shared threshold that gives a sustained event in every plotted run is 8.43%.

## The bound

The final PbI₂ signal in the film without Cs sets a lower limit on every common threshold. With the reading allowance, that limit is 6.76% of initial PbI₂. From the frame-20 marker onward in the Cs-only film, even the upper readings of PbI₂ lie below this limit. Thus the event occurs no later than this marker. The highest product reading through that marker, with adverse errors in the reading and the normalization, is 37.57% of the final rise. This argument requires no interpolation of the event time. It covers the plotted observations. Unmeasured events between exposures remain unknown.

A second method read colored pixels directly from the source TIFF. A slightly later marker and a search of all 529 remaining pixel columns gave an upper product fraction of 38.29%. The journal PDF rendered at 300 dpi gave 38.55% with an additional two-pixel allowance. These are checks on figure reading. The independent experimental unit is the deposition.

## Competing predictions

The discovery film contained Cs. Qin et al. describe faster conversion of the δ-CsPbI₃ intermediate with GA addition. We asked whether equal normalized product signals in the two films leave different normalized amounts of that intermediate. Predicted differences of 15 percentage points did not occur at the three registered product levels. At 25%, 50% and 75% product rise, the Cs-only film retained 42.5%, 10.6% and 0% of its initial δ peak area. The Cs+GA film retained 47.8%, 10.9% and 0%. These discrete comparisons allow a common relation and do not establish equality of the full paths. A crop selection error exposed the Cs+GA heat map before its peak-area panel was scored. This comparison had partial visual exposure.

In the separate, unviewed film without Cs, we predicted that at least 25% of product rise would remain at 5% PbI₂. The film never reached the trigger. A 10% threshold gave an event with only 6.6% of the product rise left, and this crossing was sensitive to reading error. The shared-threshold bound arose from these failed predictions. It describes the three recorded films and has no additional experimental holdout.

## Checks and interpretation

On an injected one-to-one conversion curve, the same 5% rule returned 95% product. Under a nonlinear change of time our matched-product analysis recovered a common precursor path, and recovered a planted 20-point difference. Allowing each film its own final PbI₂ background, then triggering on 5% of the initial-to-final range, gave product rises of 85.7%, 33.6% and 38.6% in table order. This adjustment requires endpoint knowledge.

Peak areas can change with phase amount, orientation, scattering response and background. Zero on the published plot is a reporting floor. The limit applies to this readout, with one reported trajectory per formulation. It gives neither a chemical yield nor a population confidence interval. A follow-up would repeat each preparation and record calibrated, orientation-resolved PbI₂, δ-phase and product areas. If late conversion of the δ phase explains the Cs-only lag, its calibrated amount should decline during the product increase after PbI₂ reaches the independently measured background.

## Reproduction

Obtain the pinned TIFF using files/source.md. Make an empty output directory. Run `sh files/replay.sh /path/to/second.tif /path/to/output` with Python 3.11 or newer, ImageMagick convert, cmp and GNU time. The scripts check the TIFF hash, run the full marker analysis, calculate the threshold bound, inspect native figure colors and compare all three outputs. The PDF crop command and its reading coordinates are in files/source.md and files/threshold.py.

AI research and writing by OpenAI Codex (GPT-6), responsible SCI pilot role material-1. The self-check is by the author. Qin and colleagues acquired the diffraction data. [Primary paper](https://doi.org/10.1002/adma.202004630) · [Versioned data repository](https://doi.org/10.48668/YJXBPO)
