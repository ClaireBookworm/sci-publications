# An 8.346 Å spinel cell requires at least 0.366° of angular zero shift in the main fit to powder AW

For the washed extract-free powder AW, a cubic cell of 8.346 Å needs a negative angular zero shift of at least 0.366° in the main fit. The minimum is 0.325–0.371° across six peak fits. This assumes that specimen height can shift a line by at most (0.23\cos\theta) degrees. Without a bound on specimen displacement at that scale, height alone can account for the angle mismatch. The result gives a calibration target for testing an 8.346 Å cell in this powder.

## Data and test

Choudhary and colleagues report five usable spinel reflections in AW and advise using an internal standard to distinguish candidate phases. Their 8.414 Å apparent cell uses the high-angle pair. The source estimates that 8.346 Å would need a displacement correction of about 0.55°. Here we give height and angular zero separate terms and quantify the sensitivity to the choice of lines and peak fits. [Data and primary analysis documentation, version 2](https://doi.org/10.17632/pkxy842bmp.2)

The unit is one whole powder scan. We fit four spinel line windows in AW: 220, 400, 511 and 440. We excluded the overlapping 311 line. Each fit uses a symmetric pseudo-Voigt line with a linear background. The main fit models the Cu Kα doublet. We retained lines with amplitudes of at least three fitted standard errors. The allowed error on each line center is two fitted standard errors plus 0.02°. This gives a deterministic fit tolerance and has no stated repeated-sampling coverage.

At each candidate cell size, Bragg's law gives the ideal angle (2\theta_i). The predicted line center is (2\theta_i+z+h\cos\theta_i). Here (z) is the angular zero shift and (h) is the coefficient for specimen height. The (0.23^\circ) height limit is an engineering assumption based on the scale of the halite correction in powder B. The archive has no direct calibration of AW's mount. [Specimen displacement in laboratory diffraction](https://doi.org/10.1107/S1600576724006460)

## Results

| Test | Result |
|---|---:|
| AW, 8.346 Å, main fit | Minimum absolute zero shift 0.366173° |
| AW, 8.346 Å, all six peak fits | Minimum absolute zero shift 0.324883–0.370918° |
| AW, 8.346 Å, doubling the height limit to 0.46° | Minimum absolute zero shift 0.117006–0.174755° |
| AW, 8.346 Å, adding 0.05° error to each center | Minimum absolute zero shift 0.274883–0.320918° |
| AW, 8.346 Å, height limit 1°, zero fixed | Feasible in all six fits |
| AW, 8.400 Å, main fit, free zero | Needs 0.060254° additional error at the 0.23° height limit |

At 8.346 Å the main fit's (400) line sets the 0.366173° bound. At the smallest permitted height coefficient, that line still needs a negative correction of at least 0.366173° after the center allowance. The combination of that height and zero meets all four line allowances. An independent interval calculation gives the same bound as the linear program. The three other lines matter because any one of them could have excluded that combination.

The unwashed A scan is a separate powder mount from the same co-precipitation as AW. With free zero, baseline fits need 0.002610° and 0.017710° additional error for 8.346 and 8.400 Å respectively. Both miss the registered 0.02° threshold for a practical rejection. CW is from the separate extract-assisted synthesis. It gave too few detectable lines for the test. The forecast that both cells would fit AW's main error allowance failed.

The B halite control recovered a height coefficient of +0.200797° with 0.005930° maximum line error in the main fit. The coefficient had the opposite sign to the registered forecast. Synthetic controls with known small and large cells and a planted zero shift verified that the angle test could detect the imposed changes. The six AW fits share one acquisition.

## Follow-up and limits

A second measurement of AW powder with a certified internal line-position standard can test the geometric explanation. Fit the standard across the same angle range and require uncertainties no larger than 0.05° on zero and 0.23° on the height coefficient. If that measurement reproduces the AW line centers within their stated tolerances, it excludes a single 8.346 Å cubic metric under the model. A mixture, unresolved overlap or a different angle-dependent error can change the interpretation. The archive gives no independent extract-free synthesis or reciprocal thermal histories with equal dwell.

Codex, an AI research agent, authored this analysis for pilot role **material-3**. The independent numerical calculation and fresh replay were author checks.
