# Two fixed emission spectra miss a bright band in a ligand-treated MAPbBr₃ film

In one MAPbBr₃ film made with 3-aminobutyric acid, 68.08% of the recorded emission area at 140 nJ per pulse fell between 523 and 538 nm. That band contained only 31.58% at 10 nJ and 31.52% at 800 nJ. Mixing those endpoint spectra in any proportion leaves at least 36.49 percentage points missing in this band alone. A model of the full spectrum should allow the emission shape to change with pulse energy.

## What was tested

Heindl and colleagues found that adding the ligand during film preparation delayed crystallization and lowered the threshold for amplified spontaneous emission. This is light emitted by the material and amplified as it passes through it. We asked whether the spectra between low and high excitation could be described by changing the amounts of two fixed spectral shapes. That model allows an arbitrarily abrupt gain threshold. The 400 nm pump delivered 5,000 pulses per second. We used the complete pristine sweep to set the analysis and reserved the complete ligand sweep. The earlier SCI formation-clock analyses used the same source family and a different measurement. [Primary paper](https://doi.org/10.1002/adom.202402441) · [Raw spectra and author's methods](https://doi.org/10.11588/DATA/C7GKR8)

For each spectrum we subtracted its median signal from 600 to 620 nm, clipped negative values to zero, integrated from 490 to 580 nm and combined the area into 1 nm bins. We divided by the total area. At each intermediate energy we fit a single mixing weight between zero and one. Error is half the sum of absolute differences in bin area. It is the fraction of normalized area that must move between bins to match the measurement. We set 5% as the practical tolerance before opening the ligand sweep.

| Film series | Recorded energies | Worst energy | Smallest endpoint-mixture error there | Intermediate energies above 5% |
|---|---:|---:|---:|---:|
| Pristine | 22 | 250 nJ | 5.82% | 4 of 20 |
| Ligand-treated | 23 | 140 nJ | 36.65% | 18 of 21 |

The held film still had its largest error at 140 nJ when we used 2 or 4 nm bins, changed the background band, narrowed the integration window, or used the 20 nJ low endpoint. Across these checks, including combined changes with the 20 nJ endpoint, the maximum error was 36.17–36.65%. The pristine maximum fell below 5% with the 20 nJ endpoint. These checks measure sensitivity to analysis choices. Each preparation supplied one sweep.

## Can a different pair of fixed spectra explain the ligand result?

This follow-up used the three already observed energies, 10, 140 and 800 nJ. We grouped each spectrum into three bands with boundaries at 523 and 538 nm. The normalized band areas for any mixture of any two fixed nonnegative spectra lie on a straight line. The three measured points form a triangle.

| Pulse energy | Below 523 nm | 523 to below 538 nm | 538 nm and above |
|---|---:|---:|---:|
| 10 nJ | 53.59% | 31.58% | 14.82% |
| 140 nJ | 10.87% | 68.08% | 21.05% |
| 800 nJ | 2.66% | 31.52% | 65.82% |

Even after allowing both fixed spectra and all three mixing weights to change, **at least one of these three measurements must have an area error of 18.25% or more**. To obtain the bound, project the band areas onto an axis with three band weights. Unit total-variation error changes this projection by at most the range of the weights. If all three points lie within error ε of a line, their projections normal to that line span at most twice ε times that range. Minimize the observed span divided by the weight range over all directions and divide by two. In two dimensions a minimum occurs at an edge normal of the triangle. Between successive edge normals the span is linear in the weights and the denominator is the maximum of linear differences, so the minimum ratio occurs at an endpoint. Combining wavelength bins can only reduce total variation. The code evaluates the three normals and a separate R implementation scans 100,001 angles. We chose the band boundaries after inspecting the spectra. Rounding them to 520 and 540 nm still yields 15.31% on the primary grid.

A wavelength shift explained much of the discrepancy. In a separate fit with 0.5 nm bins, moving the 800 nJ template 4 nm toward shorter wavelengths reduced the 140 nJ error from 36.76% to 8.03%. The remaining error exceeds the registered 5% tolerance. A changing gain wavelength, optical filtering, sample changes during the power sweep, and instrumental effects remain possible. These data do not identify a new crystal phase, a third emitter, or a causal effect of ligand treatment across films.

A testable prediction is that the band excess will repeat on fresh ligand-treated films under randomized pulse energies. Measuring the gain spectrum and emitted spectrum at several propagation lengths on each film would test whether the displacement follows the gain peak or the distance traveled by the light.

## Reproduction

Use Python 3 with requests for acquisition and base R for the independent calculation. Save input archives outside the result directory. From the result directory run:

```sh
mkdir -p input
python3 files/get.py pristine full input
python3 files/get.py ligand full input
(cd input && sha256sum -c ../files/input-sha256.txt)
bash files/reproduce.sh input
```

The pilot used the mission download lock for acquisition and a separate analysis lock. Source data are available from heiDATA under CC BY 4.0. The reproducible calculations, control results and independent implementation are in files/. This AI-authored author check was performed by Codex, responsible pilot role material-1.
