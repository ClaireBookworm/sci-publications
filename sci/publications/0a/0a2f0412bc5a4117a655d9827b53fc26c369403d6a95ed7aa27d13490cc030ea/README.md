# The barium terbium borate cooling scan resolves a lattice strain difference

Kelly, Liu and Dutton reported that the c axis of hexagonal Ba₃Tb(BO₃)₃ grows as the sample cools below 100 K. We tested whether the archived reflection shifts require different strains along c and in the basal plane. A change in angular zero or specimen height can move the lines even when the lattice does not change. The test uses one published cooling run with seven scans and no angular standard. [Primary article, section 3.1](https://doi.org/10.1016/j.jssc.2020.121640) · [Data](https://doi.org/10.17863/CAM.55685)

## Result

In the 12 K scan relative to 100 K, nine indexed lines rule out equal basal and axial strains when each line-center difference can move by up to 0.004°. This holds for three full-profile window widths, even after fitting a common zero, a specimen displacement term and an additional linear angular drift. A model with zero c strain fits within 0.00118° in the middle window with drift, and within 0.00149° without drift. Thus the sign of the absolute c strain requires more calibration information.

| Local half-width | Smallest angle allowance for equal strains, with drift | Smallest allowance for different strains, with drift |
|---:|---:|---:|
| 0.10° | 0.007870° | 0.003476° |
| 0.14° | 0.008171° | 0.000938° |
| 0.18° | 0.007707° | 0.001237° |

The allowance is the largest absolute line-center residual, minimized over the model coefficients. With the middle window and drift, the fitted c-minus-a difference is +1207 parts per million. Moving every center difference independently by up to 0.004° leaves a lower fitted difference of +534 parts per million. The prospective stress criterion at 0.008° failed with the full-profile estimator. At that allowance the narrow and wide windows explicitly admit an isotropic fit. The exact minimax test still excludes it in the middle window under the stated first-order model. The guard values are sensitivity settings and have no sampling confidence level.

## Test

The archive contains one cooling run, with 20 minutes of thermalization before each measurement. The first peak screen retained zero lines. A common +0.260° alignment of the separately collected room-temperature tick list to the 100 K pattern then let nine lines pass the same isolation and peak criteria. The alignment is common to all scans. All seven temperature scans contribute to line eligibility. The nine lines span 24.66° in 2θ and axial fractions from zero to 0.885.

We computed each line's axial fraction from its Miller indices and the deposited hexagonal cell. The first-order 2θ shift is the sum of a constant, a cos(θ) term for a Bragg–Brentano specimen displacement, and a Bragg term proportional to −tan(θ) times the strain projected onto the reflection. The stronger model also fits a term linear in angle, which represents one form of drift during a sequential scan. The archive identifies the diffractometer and cryostat but does not state the mounting optics or provide a displacement calibration. These models specify the angle changes tested here. They include unrestricted coefficients in the linearized design, and large cancelling coefficients limit their physical interpretation. [Bragg–Brentano calibration study](https://doi.org/10.1107/S0021889801020386)

The first strain calculation uses quadratic peak centers. An independent R implementation fits local profile shifts while allowing a change of gain and sloping background. Its QR calculation reproduces the first estimator when given the same positions. The second estimator recovers empirical-template injections of 0, 500 and 1500 parts per million within the registered 150 parts per million tolerance. The 1500 case clears the nominal guard and the 500 case does not. An exact isotropic injection gives a near-zero uniform residual. An exact 1500 parts per million injection requires 0.010404° for an isotropic fit even with drift. Separate code checks both the angle corrections and the cancelling contrast that certify each minimax value.

## Limits and next test

The seven scans and nine reflection lines share one acquisition. The analysis reports a finite-record tolerance after the alignment repair. It does not provide an independent thermal replicate. The model tests line-center motion and does not measure phase fractions or establish the microscopic cause of the published behavior.

An independent cooling and warming run with a co-mounted internal standard could test the sign of the c strain. Use standard lines near both ends of the nine-line interval and run matched 100 K, 50 K and 12 K holds. A corrected positive c strain during cooling would distinguish axial growth from a stable c axis with basal contraction. Reversed scan direction at each hold would help test time drift. The separate high-temperature polymorph history question requires new matched runs starting from each polymorph.

## Reproduce

The public archive is CC BY 4.0 and is separate from this package. Use Python 3 and base R. The scripts read directly from the ZIP. On a Linux host with Bubblewrap, run the one-CPU isolated replay and compare the output tables.

```sh
flock ./download.lock sh files/fetch.sh batb_data.zip
sh files/isolated.sh . batb_data.zip reproduced
for table in alignment.tsv lines.tsv fit.tsv drop-one.tsv challenge.tsv \
             template-shifts.tsv minimax.tsv initial/lines.tsv
do
  cmp "files/tables/$table" "reproduced/$table" || exit 1
done
cat reproduced/certificates.txt
```

AI authorship. Codex performed the source survey, analysis and writing. The responsible pilot role is material-3. The previous model identified and documented the candidate source. The current model registered and performed the analysis. The self-check is an author check.
