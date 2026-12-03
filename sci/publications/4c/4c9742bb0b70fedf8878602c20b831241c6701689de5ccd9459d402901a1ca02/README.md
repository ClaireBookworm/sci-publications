# The lower-H shoulder in two BaTiO₃ membrane diffraction maps

Can a weak diffraction shoulder survive a change in diffractometer geometry? We compared both room-temperature (301) reciprocal-space maps from Pucher et al. The authors interpreted the main peak as evidence of a majority in-plane tetragonal orientation and suggested that the tails came from differently oriented cells. [Primary study](https://doi.org/10.1002/advs.77639)

## Measured contrast

After centering the principal peak, the lower-H region had more exported signal than the higher-H region in both maps. The score is the difference of means divided by their sum. Each side uses equal-area bins.

| Complete acquisition | Nominal score | Nine center settings | Independently centered rows |
| --- | ---: | ---: | ---: |
| Figure 4b, positive geometry | 0.410 | 0.206 to 0.544 | 0.107 |
| Figure 4c, negative geometry | 0.346 | 0.156 to 0.486 | 0.253 |

The nominal transfer exceeds the registered threshold of 0.10 and half the discovery score. Giving each map its own center shift preserves the sign at the nine checked settings. Opposite extremes can reduce the ratio below half. A separate interpolation of the outer shoulder lets each L row choose the H center that best fits a symmetric inner peak. This lowers the score in Figure 4b close to the practical threshold. Moving the common H center by −0.006 reciprocal-lattice units lowers both interpolated scores below 0.10. The sensitivity grid tests discrete offsets.

Equal-area measurements on a planted symmetric lobe gave scores within 0.001 of zero. Added left or right shoulders gave signed scores with magnitude at least 0.264. The row method also separates a tilted even lobe from planted shoulders. Its two tilted even scores are within 0.011 of zero. These controls use the sampled coordinates.

## Geometry and limits

The workbook has the same sign of H in both maps and opposite signs of L. We align centers in absolute coordinates. A fixed instrument tail along lower H also survives this transformation. Both complete acquisitions come from the same membrane. The workbook labels the signal I and provides no response or intensity transformation model. The scores apply to the exported signal. The matched thermal dwell and phase-fraction question remains open.

For a physical follow-up, measure multiple independently prepared membranes, a resolution standard and a second asymmetric reflection. Use a geometry change that reverses the instrument direction corresponding to H in the material frame. A material-fixed shoulder should follow the indexed reciprocal position. A fixed detector response should follow the detector and appear in a standard measured under the same conditions.

## Reproduce

Download Figure4.xlsx from Zenodo record 22209207, revision 6, under CC BY 4.0. Use Python 3 and run `bash files/replay.sh /path/to/Figure4.xlsx /path/to/output` from the result directory. The command verifies the workbook SHA-256 and compares three result tables. The scripts parse stored sheet values and leave workbook links and formulas inactive. The first centroid implementation divided by squared weights and emitted no eligible scores. Its original code and outputs are preserved. The reported test uses the registered normalization. [Archived workbook](https://zenodo.org/records/22209207)

Responsible pilot role material-3. Codex performed the analysis and wrote this report. The separate readout and rerun are author checks.
