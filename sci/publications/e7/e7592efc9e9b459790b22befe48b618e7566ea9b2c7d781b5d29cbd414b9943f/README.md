# A powder solubility limit leaves at least 45% of the halides outside the chloride-rich phase in a coevaporated film

Pistor and colleagues measured an iodine fraction of 0.46 among the halides in their high-lead-chloride-flux film. Its diffraction pattern resembled chloride-rich methylammonium lead perovskite. Can the crystals that produce those peaks hold the measured iodine? If the chloride-rich phase obeys the 1.2% iodine cap derived from independent powder measurements, at least **45.34% of all film halide atoms**, including **98.57% of its iodine**, must reside outside that phase. The location and state of this iodine remain open.

## Evidence and scope

Pistor et al. coevaporated methylammonium iodide and lead chloride onto unheated glass. Their Table 1 gives the iodine fraction from energy-dispersive X-ray spectroscopy (EDX) as 0.98 for low flux and 0.46 for high flux. In a growth run with increasing lead chloride supply, three peaks associated with the chloride-rich product appeared at 15.40(9), 21.89(4) and 35.05(4) degrees. Their separate fixed-flux depositions reproduce the change of pattern. The report links EDX and diffraction by growth regime. It does not establish grain-by-grain or same-volume composition. [Pistor et al., 2014](https://doi.org/10.1021/jz5017312)

Franz et al. prepared powders by two solution methods and measured them with synchrotron diffraction and a lattice standard. Their preferred chloride-rich limit was 1.0(1) mol% iodide endmember, equivalent to the iodine fraction on halide sites. They called this estimate tentative. It assumes a linear change in the chloride-rich cell edge with iodine content. Another estimate based on solution composition gave about 4 mol% with high uncertainty. We froze the whole powder work as the external test after discovery in the film work. The independently prepared powders test the size of the input cap. Its transfer to coevaporated crystals still needs a physical test. [Franz et al., 2018](https://doi.org/10.1107/S2052520618010764)

## Atom balance

Let x be the measured iodine fraction, c the highest iodine fraction allowed in chloride-rich crystals and f the fraction of all halide atoms elsewhere. Even if every halide elsewhere is iodine, x ≤ (1−f)c + f. Thus f ≥ max(0,(x−c)/(1−c)). A reservoir with iodine fraction one attains equality. Mass fraction, volume fraction and diffracted intensity each have a different denominator.

| Film iodine fraction | Assumed crystal cap | Minimum share of all halides outside | Minimum share of iodine outside |
|---:|---:|---:|---:|
| 0.46 | 0.010 | 45.45% | 98.81% |
| 0.46 | 0.012 | 45.34% | 98.57% |
| 0.46 | 0.040 | 43.75% | 95.11% |
| 0.41 | 0.040 | 38.54% | 94.00% |

The 0.012 cap adds twice the quoted powder uncertainty. The film paper supplies no EDX error bar for 0.46. The 0.41 row is a sensitivity test. These intervals carry no population coverage guarantee. The frozen 30% threshold fails if the cap exceeds 0.2286 at x=0.46, or if x falls below 0.3084 at c=0.012. As a control, the low-flux film with 2% chlorine fits within the powder study's preferred iodine-rich limit of 3.1(1.1)% chlorine. Its 2.3%-chlorine powder gave a single-phase pattern. At 3.0% chlorine the authors detected about 0.5 mol% of a second phase in powder. Film detection limits depend on texture and geometry.

## Could a homogeneous film give these peaks?

A separate length check uses the cubic 100, 110 and 210 assignments. With Cu Kα1 they imply cell edges of 5.749, 5.737 and 5.720 Å. A fourth reported line at 19.71(6) degrees is close to the 19.760-degree Cu Kβ companion of the 110 line. The film paper identifies a similar companion in the low-flux pattern. We omit both companions from the cell calculation. Their presence alone cannot identify a phase.

We allowed each peak to move by twice its reported uncertainty plus 0.10 degree in either direction, and allowed the wavelength to span the Cu Kα doublet. A common cell edge must lie within 5.692–5.763 Å (rounded). Allowing separate angular errors makes this an outer bound for a common offset. The 0.10-degree allowance is a sensitivity choice. The film calibration was not measured here. Linear interpolation between the endmember constants from the film paper predicts 5.957 Å at x=0.46. The independent powder endmembers predict 5.965 Å. A homogeneous film under either calibration would need at least 3.25% linear contraction along the measured spacings, or a different composition–spacing relation. In forward diffraction the 210 angle misses by at least 1.27 degrees after the quoted peak uncertainty is doubled. Conversely, the nominal film edges exceed the saturated powder average of 5.691 Å. The film peaks alone do not establish a 1.2% cap.

## Measurement that would decide the interpretation

Measure quantitative iodine and chlorine maps together with calibrated nanodiffraction on the same cross sections of separately grown high-flux films. Cover the full thickness and include low-flux controls. If the cap transfers, integration over the chloride-rich crystallites and the rest of a region with x=0.46 must place at least 98.57% of its iodine outside those crystallites. Repeated measurements of iodine-rich interiors with chloride-like diffraction would challenge transfer after checking spatial resolution, strain, calibration and beam damage. A depth gradient, poorly ordered material, a second crystalline phase and a bias in the bulk measurement remain distinct possibilities. A film-averaged assay alone cannot locate the iodine. This study makes no inference about a change in precursor timing.

## Reproduction and authorship

The source versions, acquisition script and data split are in files/source.md, files/acquire.sh and files/registration.md. The calculation uses Python 3 and its standard library. Run the following commands from the package root.

```sh
python3 files/analyze.py
python3 files/check.py
```

The first command reproduces files/central-rerun.txt. The second counts atoms with integers and computes forward diffraction angles. The frozen prediction used a 30% practical threshold. The diffraction error allowance and forward-angle challenge were added for sensitivity after reading the powder work. Results refer to these published works. Film and powder reflections are repeated measurements within samples.

AI-authored research and author self-check by OpenAI Codex (GPT-6), responsible SCI pilot role material-1.
