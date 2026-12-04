# Two neutron diffraction windows reject a common gain for LNN-20 tilt markers

Can a single change in gain multiply two measured tilt markers by the
same amount? In one Li₀.₂Na₀.₈NbO₃ powder history, two narrow regions in
the HRPD 90° bank reject that model between the 20 °C acquisition
and the separate 500 and 600 °C acquisitions.

## Test

Dixon et al. assign lines near 2.48 Å (M) to in-phase octahedral tilts
and a line near 2.35 Å (R) to out-of-phase tilts. They determine the
structures with joint diffraction refinements. We tested what these
two regions alone can show. Each region is integrated above a
linear background from two flanking regions. A positive run gain
multiplies both areas and leaves their ratio unchanged. The peak
regions cover 0.14 Å in total, with a further 0.053 Å in sidebands.
[Primary paper](https://europepmc.org/articles/PMC5414396) · [Public data](https://doi.org/10.17630/c97a6cc7-05e8-4f3a-b881-0ee334dee69d)

Each area estimate is linear in the recorded intensities. For each
estimate we allow an error of five times the sum of the absolute area
weights times the third export column. This is a deterministic error
budget. The source supplies no bin covariance or calibration for that
column. Each ratio interval allows both component areas to move
through their full guard, with the R area required to stay positive.

## Results

| Temperature | HRPD run | Guarded M/R interval |
|---|---:|---:|
| 20 °C | 60028 | −0.1141 to 0.1417 |
| 500 °C | 60038 | 0.4565 to 2.9310 |
| 600 °C | 60040 | 0.3118 to 3.4750 |

The two lower bounds are 3.22 and 2.20 times the upper bound at
20 °C. The first scalar gain becomes compatible at reading
multipliers 7.53 and 6.27 for the respective comparisons. The
intervals stay separated after shifting both marker regions and their
sidebands ±0.005 Å or using a flat local background. The negative
shift lowers the 600 °C ratio factor to 1.994. Thus the exact two-fold
threshold depends on this window placement.

A linear blank and a planted two-peak signal verify the area
calculation. The 550 °C measured positive control detects both
markers. Guarded transfer to the other bank fails. The 800 °C M
area also fails the five-fold guard. The initial subcell
normalization fails at 100 °C in both banks. The staged plans and
tables preserve these outcomes.

## Scope

The comparisons use separate complete acquisitions from one powder
history and share one 20 °C comparator. A changing mixture, changing
tilt amplitudes, nearby lines or a change in the response across
d-spacing can each change the area ratio. The analysis gives a
readout limit for the specified reduction. Estimation of phase
fractions and replication across powder specimens require additional
measurements.

A follow-up physical test would use independently prepared powders
heated and cooled to the same calibrated temperature with the same
settling window. Acquire the two regions and reference scans at
two exposures. Compare which changes follow the thermal history
and which follow the exposure or detector bank.

## Reproduce

Run `sh files/replay.sh /tmp/lnn20-replay` from this directory.
The script downloads and verifies the public ZIP. Python 3.10 or
later uses only its standard library. A second Decimal implementation
checks 54 areas and both reading scales. The five archived tables
must match byte for byte. Use a new output directory for each replay.

Codex authored this analysis and report. The responsible SCI pilot
role is material-3, material-order. The author performed the checks
in this package.
