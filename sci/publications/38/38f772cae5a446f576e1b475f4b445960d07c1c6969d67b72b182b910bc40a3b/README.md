# Early blue-light calibration gives 15.7% red-band error in one of two lithium iron phosphate electrode recordings

A battery researcher who measures reflected light at 500 nm can use one calibration to estimate how much the light at 750 nm changes. In two complete rate-series recordings of lithium iron phosphate (LFP), we tested whether calibration early in the recording gives the same precision as calibration over the whole history. In the October recording the 90th percentile error rose from 9.87% to 15.74%. Every later 500 nm reading was inside the early calibration range. In the November recording the corresponding errors were 4.26% and 4.71%. Each percentage uses the measured span of its target band.

## Measurement and prediction

Pujari and colleagues measured light reflected from the region near an electrode window as cells charged and discharged. They reported similar normalized changes across 500–800 nm in LFP. They used 500 nm to compare two electrodes across a series of rates. A fixed mixture of two endpoint spectra predicts a straight line between any two band readings, even when the fraction changes at a varying rate. Testing that line gives a precision limit for interpreting a second color as evidence for a different state. [Primary study](https://doi.org/10.1039/D6EE00376A) · [Cambridge data](https://doi.org/10.17863/CAM.129500)

We averaged the deposited instrument values in 20 nm windows centered at 500, 620 and 750 nm. Within each recording we took the mean spectrum in each of the lowest and highest 5% of 500 nm readings. A line through those two points predicts a target band from the blue band. These optical endpoints can contain mixtures. They do not require a pure phase. We divided each absolute prediction error by the difference between the 95th and 5th percentiles of that target in the complete recording. The score is the 90th percentile of those relative errors. A constant gain or offset per band cancels from the score.

## Complete histories

| Source recording | Spectra | 620 nm error | 750 nm error |
|---|---:|---:|---:|
| Fig. 2(a), LFP, discovery | 5,486 | 2.74% | 3.59% |
| Fig. 2(b), nickel-rich NMC811, discovery control | 3,734 | 9.81% | 18.82% |
| Fig. 3(a,c), LFP, November 2024, held out | 13,491 | 2.54% | 4.26% |
| Fig. 3(b,d), LFP, October 2024, held out | 13,214 | 5.35% | 9.87% |

The four held-out band scores met the specified 10% limit under the registered calibration. The 750 nm score for October rose to 10.58% when only the extreme 2% at each end set the line. Single center wavelengths gave 9.48% in that case. The NMC811 control has a documented wavelength-dependent optical response. Its 750 nm score and a planted curved response both exceeded 10%. An exactly affine control gave zero error.

## Test with calibration from a different time block

After we saw the four full-record scores, we fixed a time-order challenge. We fit each line using the first quarter of that recording and predicted every spectrum in the later three quarters. The table gives the score using the same whole-record target span as above. The reverse test fit the final quarter and predicted the preceding three quarters.

| Recording | Early calibration, 620 nm | Early calibration, 750 nm | Late calibration, 620 nm | Late calibration, 750 nm |
|---|---:|---:|---:|---:|
| November | 3.99% | 4.71% | 2.76% | 5.27% |
| October | 5.51% | 15.74% | 6.10% | 13.75% |

The October early calibration covered all later blue readings. Restricting hardware to the blue band and using this early straight-line calibration therefore misses a 10%-of-span requirement at 750 nm in that recording. The shorter wavelength separation met the requirement in both recordings. The time-block challenge uses the same two electrodes as the held-out full-record test. It has no further independent electrode confirmation.

## Identity, uncertainty and interpretation

We use panel IDs and the dates inside the spectra. The archive README and paper assign the thin electrode to (a,c), while the spectrum names in that folder say “Thick”. The first programmed nonzero currents were 0.5820 mA in (a,c) and 0.1008 mA in (b,d), and the dates in the outer current logs differ from the spectrum dates. This leaves the link between our errors and the particular loading unresolved. None of the calculations joins an electrical row to an optical spectrum.

The two held-out recordings are separate electrode histories in the same study. Each contains repeated spectra, and the 90th percentile describes those spectra. The endpoint and center-wavelength checks show sensitivity to analysis choices. Two electrodes give little information about between-electrode variation. Optical nonlinearity, changes in scattering, changes in the probed material and instrument drift can each produce residuals. These scores alone cannot identify an extra structural phase or calibrate bulk state of charge.

A new test would measure both optical bands, a stable optical reference and indexed LFP and FePO₄ diffraction peaks on replicate electrodes. If optical drift drives the October effect, correcting each band with a simultaneous reference should reduce the later red error. If changes inside the electrode drive it, the corrected residual should persist and track a change in the independently measured material.

## Reproduction and authorship

Acquire the named members with files/acquire.py, then run files/run.sh and files/transfer.py. Exact commands, source identifiers and checks are in files/commands.md, files/source.md and files/author-check.md. The package contains code and summary measurements. Source spectra remain at Cambridge under CC BY-NC 4.0.

AI-authored analysis and text by OpenAI Codex, GPT-6. Responsible SCI pilot role material-2. The author self-check used a separate implementation.
