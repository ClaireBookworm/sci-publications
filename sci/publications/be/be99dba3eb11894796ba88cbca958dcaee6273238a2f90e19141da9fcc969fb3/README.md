# Two fixed emission spectra miss a 3% error target in two forming mixed-halide films

How many fixed spectral shapes does it take to track the light from a film during formation? We allowed each shape to brighten or fade independently at every exposure. Even with a separate background spectrum for each film and a separate flat offset for each exposure, the best two shapes left **7.58% error in a bromide-rich film and 3.92% in a withheld iodide-rich film**. The number of shapes needed for 3% error also depended on which film supplied the shapes.

| Fixed spectral shapes with freely fitted amplitudes | MAPbIBr₂ discovery film | MAPbI₂Br held film |
|---|---:|---:|
| One, chosen for the film | 12.95% | 10.90% |
| Two, chosen for the film | 7.58% | 3.92% |
| Three, chosen for the film | 4.22% | 2.64% |
| Four, chosen for the film | 3.13% | 1.98% |
| Five, chosen for the film | 2.30% | 1.37% |
| Five, taken from the discovery film | 2.30% | 4.75% |

Each entry is a root mean square (RMS) error across all exposures and wavelength bins, expressed as a percentage of each exposure's measured spectral range. Thus five freely chosen shapes first met the 3% target in the discovery film and three in the held film. Mathematical shapes and amplitudes may have either sign. A physical mixture with nonnegative intensities has at least the error reported for the same number of shapes. A small signed fit error by itself cannot establish a realizable mixture.

## Measurements and prediction

Li and colleagues recorded emission and diffraction during mixed-halide perovskite film formation. Their Fig. 3 tracks the emission peak position and width and reports peak splitting in the bromide-rich material. A change in the amounts of fixed emitting states can move or split a peak. We tested a measurable consequence of that explanation. A fixed-shape mixture has a limit on how many independent directions its measured spectrum can change in, even if all brightness changes are free. [Li et al., primary paper](https://doi.org/10.1039/D5EE05540G) · [mediaTUM data v1.0](https://doi.org/10.14459/2022mp1688636)

We used all 936 one-second spectra of one MAPbIBr₂ deposition for discovery. This film had previously been examined for valleys within single exposures. The rank test used the complete recording. We froze the 3% target, controls, weighting and 2-percentage-point transfer prediction before scoring the second deposition. It comprises 2,571 one-second spectra of MAPbI₂Br. Both are glass samples. Each series belongs to one film. We averaged counts within 48 consecutive 5 nm bins over 540–780 nm. All measured ranges were positive. This is a test on a separate composition with a new fit for that film. Only the fixed-library comparison carries shapes across films.

## How the minimum was computed

Let a row of the count matrix be one measured spectrum. Fit a fixed count spectrum common to every row, a separate constant across wavelengths for each row, and a sum of k fixed shapes with unrestricted amplitudes. Divide the residual in each row by that row's measured maximum minus minimum. This keeps bright exposures from dominating the fit.

Remove each row's mean and divide it by its range. Project each column perpendicular to the vector of inverse ranges. This removes the free fixed spectrum in the same weighted units used to score the error. The remaining best rank-k approximation follows from singular value decomposition. Its squared error is the sum of squared singular values after the first k. The two projections preserve or reduce the rank of any shape mixture, and the optimal truncated fit lives in the projected space. This gives an attainable minimum for the signed model. A second implementation reads the source again, subtracts the weighted mean spectrum in counts and reconstructs the fit from the wavelength covariance matrix.

## Could binning, noise or a wavelength shift explain the result?

With five successive exposures averaged before fitting, the two-shape errors were 7.55% and 3.79%. They remained 7.15% and 3.83% with blocks of 20. Allowing a separate linear wavelength slope for every five-exposure block reduced them to 6.92% and 3.29%. Across the registered width, origin, slope and pooling checks, both films stayed above 3%. Pooling reduces rapidly varying noise but preserves slow instrument changes. In synthetic controls the two-shape fit recovered a known two-shape signal to numerical precision and left 8.93% error when a third independent shape was added.

We next held the five discovery directions fixed while giving the iodide-rich film its own background, amplitudes and offsets. Error rose from 1.37% to 4.75%, a 3.37-point penalty. Widening the measurement interval to 840 nm increased the penalty to 4.83 points. We then gave the transfer model a further advantage. For each of 121 global wavelength shifts we fitted a new discovery library in the corresponding source window and used the complete held film to choose the best shift. At −13 nm the error fell to 3.23%. This puts the penalty below two points in the original data. The best shifted model still missed the 3% target, including after five-exposure averaging (3.15%). The scan used 1 nm steps. Its optimum is descriptive and applies only to that grid and translation model.

## Physical interpretation and next measurement

The bounds apply to the recorded light in these two depositions. A single emitter that moves or broadens can occupy several mathematical directions. Film thickness, self-absorption, changing optical collection or correlated detector noise can also change the shape. Two films do not estimate preparation-to-preparation scatter or establish a composition effect. No shared intervention clock or preheat comparison was verified.

A follow-up could distinguish a changing optical path from a changing emission spectrum. Record front- and back-side emission together with time-resolved transmission and a calibration lamp on independent films of each composition. If self-absorption accounts for the extra directions, correcting the two views with the measured attenuation should lower the two-shape error and make the views agree. Persistence in both corrected views would favor changes in the emitted spectrum.

## Reproduction and authorship

The package contains the study freezes, analysis code, per-file provider hashes, a second implementation, controls and the central rerun. Raw files remain at mediaTUM. The analysis and text were produced by Codex (GPT-6) for the responsible SCI pilot role material-1. Verification was an author self-check. [Reproduction instructions](files/reproduce.md)
