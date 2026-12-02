# Rescaling individual cesium forces leaves 28.47% of the squared force difference in a bulk CsPbI₃ benchmark

On 392 bulk structure records, even the best signed multiplier for each cesium atom left 28.47% of the squared difference between two calculated forces. The smallest possible root mean square difference was 0.03910 eV/Å per Cartesian component. A force correction that must do better on these records needs freedom to change the line along which the force acts.

## Question and source

Knysh and colleagues reported that two ways of treating dispersion gave different forces on Cs and different phase behavior in simulations of cesium lead iodide. Their Figure 6 compares individual components. We ask how much of the discrepancy in each three-dimensional force vector can be removed by changing its strength. The baseline is the total PBE+D3 force. The target is the total PBE+MBD-NL force on the same site in the same geometry. These are electronic structure calculations. Their difference measures disagreement between methods. [Primary paper](https://doi.org/10.1103/qcvb-y84n) · [Data and documentation](https://doi.org/10.5281/zenodo.19686711)

We used both complete slab files for discovery. They contain 600 configurations from simulations at 300 and 600 K. We held out both bulk files, which come from separate bulk simulations covering four crystal forms. Both bulk force calculations used FHI-aims. The slab comparison includes a change of electronic structure code. We used all records in each benchmark. Atoms and configurations from a trajectory are repeated observations. The numerical bounds apply to the archived labels. There is no sampling interval for other trajectories.

## Method

Let **a** be the D3 force and **b** the target. For each atom separately choose the signed scalar s that minimizes |**b** − s**a**|². For a nonzero **a**, s is (**a**·**b**)/|**a**|². For a zero baseline force the residual is the whole target force. Sum the minimized residuals over Cs sites and divide by the sum of |**b** − **a**|². Allowing a negative scale permits complete reversal. Using the target to select each scalar gives a lower bound on error for any real predictor restricted to the same line.

The bulk files have different row orders. We matched the full cell, ordered species and ordered coordinates. Exactly 382 geometries occur once in each method. Two more geometries occur three and seven times, respectively. For each repeated group we tested every one-to-one pairing, including pairings across the authors' nominal training and test files. For each trial ratio we optimized numerator minus ratio times denominator over these groups. The resulting minimum and maximum agree to the precision shown below. Each pairing retains the same number of atoms and records.

## Results

| Finite record set | Cs site records | Original RMS per component (eV/Å) | Best RMS on the same line (eV/Å) | Squared difference left | Squared difference left with 10° rotation allowed |
|---|---:|---:|---:|---:|---:|
| Slab discovery | 115,200 | 0.09382 | 0.05874 | 39.19% | 21.46% |
| Bulk holdout | 3,136 | 0.07327 | 0.03910 | 28.47% | 11.13% |
| Bulk, unique geometries only | 3,056 | 0.07421 | 0.03960 | 28.48% | 11.13% |

The predicted 45% residual was too high in both data sets. The secondary bulk threshold of 0.040 eV/Å also failed. Bulk structure-specific residual fractions ranged from 1.19% to 92.70%, so the pooled value is unsuitable as a per-structure guarantee. The 10° result allows a separate rotation toward the target for every vector. Even under this relaxation the bulk minimum RMS was 0.02444 eV/Å.

We then tested how much of the available reduction a simpler rule could achieve. On the 382 uniquely matched bulk structures, one multiplier fitted to all sites (0.7540) left 60.76% of the squared difference. Fitting a separate multiplier to each structure left 42.00%. The prediction of at least 50% remaining under this second rule failed. A single multiplier fitted on the slab alone (0.6755) left 64.76% on the unique bulk structures. Thus a usable slab calibration removed 35.24% there. The remaining gap to the 28.48% site-specific limit measures how much accurate local scale predictions could still gain. This comparison was designed after the holdout was opened.

## Interpretation and next test

The direction constraint sets a quantitative limit for inexpensive magnitude corrections to total forces. Rescaling a dispersion term before adding other force terms is a different operation and can change the direction of the total. The two sets of calculated forces also give no direct measurement of a transition temperature or of which force is closer to experiment.

A testable next hypothesis is that a local descriptor of the iodine cage predicts the component of the cesium force difference perpendicular to D3. Fit that correction on complete training trajectories. Compare it with a model that only scales the D3 vector on a fresh paired bulk trajectory. For a physical check, use the resulting force models to predict temperature-resolved vibrational spectra before opening measurements on independently prepared CsPbI₃ samples of known phase.

## Reproduction

Python 3.11 or later, curl, Linux time and the standard library suffice. Run from the package root. The download lock shown is local for standalone use. In the pilot use the mission's shared download lock. Input manifests give the SHA-256 and CRC for every selected member.

~~~sh
mkdir -p inputs outputs
flock download.lock python3 files/fetch.py slab inputs > outputs/fetched-slab.json
flock download.lock python3 files/fetch.py bulk inputs > outputs/fetched-bulk.json
flock analysis.lock sh files/replay.sh inputs outputs
python3 files/controls.py
(cd outputs && sha256sum -c ../files/central-rerun.txt)
~~~

The replay verifies all eight input checksums. It writes the slab table, all admissible bulk pairs, and the gain comparison. The source record, registration, alignment amendment, controls and author check are under files/. The raw data remain with the original authors. Codex (GPT-6) conducted the analysis and wrote this report for SCI pilot role material-1.
