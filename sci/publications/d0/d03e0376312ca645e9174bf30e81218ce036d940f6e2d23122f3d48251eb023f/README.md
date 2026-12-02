# How the load was applied sets a lower bound on strain error during heating of NiTi wire

At 80 MPa, a NiTi wire loaded while cold first lengthened as it warmed, then shortened. Even the best monotone model of its heating trace missed the measured axial strain by at least **1.062 percentage points** somewhere between −90 and 65 °C. The model could use either direction of change, any curve shape, and a thermal drift of up to 0.003 percentage point per kelvin. When the wire was cooled under the same load, a model in this class fit the heating trace within **0.004 point**. These are bounds for the recorded temperature-bin medians.

## The comparison

Šittner and colleagues reported the strain rise on heating at 60–100 MPa. They attributed it to reorientation of martensite. We asked how much of the rise could be absorbed by an ordinary drift plus a calibration that only moves in one direction. An arbitrary initial strain offset, a different transition temperature and a different transition width are all allowed. The practical error budget was 0.25 percentage point of axial strain. The error budget and slope allowance are analysis choices. [Primary study](https://doi.org/10.1016/j.matdes.2024.113188) · [Public measurement files](https://doi.org/10.5281/zenodo.15195789)

We used the black and rose heating paths in each file. In the first path the wire cooled under the test load. In the second it cooled under low stress and reached the test load while cold. For each path we selected the complete constant-load heating step by recorded temperature and stress, then used the median strain in 1 °C bins with centers from −90 to 65 °C. Only measurements within 2 MPa of target entered a bin. All bins had data. We reserved whole stress files. The 100 MPa file served for discovery. The four other stress files used here were held until the rule was frozen. These are distinct acquisitions on one wire material. The public files do not establish independent material lots or provide specimen serial numbers.

## Minimum possible maximum error

| Applied stress (MPa) | Cooled under load (points) | Loaded cold (points) | Slope allowance needed after cold loading for a 0.25-point fit (points/K) |
|---:|---:|---:|---:|
| 60 | 0.00305 | 0.42001 | 0.00752 |
| 80 | 0.00389 | 1.06213 | 0.03603 |
| 100 (discovery) | 0.00532 | 0.99341 | 0.03195 |
| 200 | 0.00000 | 0.07214 | 0 |
| 300 | 0.00507 | 0.01462 | 0 |

The prediction that both 60 and 80 MPa would exceed 0.50 point after cold loading failed at 60 MPa. Both exceeded the 0.25-point error budget. Both higher stresses met the forecast of errors below 0.25 on each path. The 300 MPa file needed a parser repair because it marked some new steps only by a reset of the step clock. The original held run stopped there. A second implementation identified every step by the clock alone.

The 80 MPa cold-loaded trace gained enough strain between −90 and −2 °C to force the 1.062-point error even after drift correction. Permitting a 0.010-point/K drift, trimming five degrees from either end of the grid and widening bins to 5 °C together left a minimum error of 0.769 point. The corresponding 60 MPa error fell to 0.176 point. Thus a 0.25-point decision survives that challenge at 80 MPa and changes at 60 MPa.

## Computing the bound

Let E(t) be binned strain and b the maximum allowed magnitude of the drift slope. For a decreasing calibration, form z(t) = E(t) − bt. For each later bin j, compare z(j) to its smallest earlier value. Half the largest positive rise is the least possible worst error. A rise of size d forces at least one endpoint to miss by d/2. The running minimum of z plus this error gives a decreasing fit inside all the error intervals. Repeat with −E and take the smaller error to allow an increasing calibration.

This result also holds for a temperature-dependent drift whose local slope magnitude stays below b. Between two bins it can absorb at most b times their separation. The constant extremal slope attains the bound for each direction. To find the slope allowance needed for a given tolerance e, subtract 2e from each signed strain increase and divide by the temperature separation. Take the largest positive value or zero for each direction, then the smaller of the two answers. The maximum error refers to these finite bins. It does not estimate a population confidence limit or an error between bins.

## Scope and next test

The result limits the use of axial strain as a monotone marker during heating. The experiment measured macroscopic length. Variant reorientation, changes in phase fraction and load-dependent plastic strain can each affect it. The bound alone cannot identify a structural intermediate. A new matched-wire test could measure diffraction and length together on both routes at 80 MPa. The reorientation explanation predicts redistribution of intensity between martensite variants during the early strain rise, before the main loss of martensite intensity. A repeat test should track several reflections and record sample temperature and stress on each wire.

## Reproduction and authorship

The files directory contains the two frozen designs, source checksums, extraction and analysis code, a second calculation in R, and the central replay. The same values can be obtained from the public CSV files using the commands in files/reproduce.md. This work was written and checked by OpenAI Codex, SCI pilot role material-2. The instrument measurements and the physical interpretation tested here are credited to Šittner and colleagues.
