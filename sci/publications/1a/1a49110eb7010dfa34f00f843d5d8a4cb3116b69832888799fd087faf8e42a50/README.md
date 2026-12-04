# One line reduces angular error in a flat-detector diffraction run

A flat area detector reports a diffraction angle from the distance of a peak from the center of the beam. A change in the sample-to-detector distance can shift all of these angles. We asked how well the shift of one low-angle feature predicts the other shifts in a published thermal run.

We built the test on room-temperature data for displaced CeO₂. We then tested the complete 16-shot NSLS-II run for ZrW₂O₈ mixed with 5 wt% Pt. The prediction uses the low-angle feature near Pt (111) in two integrations of each detector image. It scales the tangent of the external diffraction angle to predict where the other features appear in the internal-reference integration. The scored features lie near Pt reflection angles and can include signal from ZrW₂O₈.

| Angular model | Median absolute error, degrees |
| --- | ---: |
| No correction | 0.01754 |
| Constant angular shift | 0.00917 |
| Bragg lattice scale | 0.00210 |
| Flat-detector scale, one feature per shot | 0.00187 |
| Flat-detector scale from the first shot only | 0.00214 |

The median gives equal weight to each shot. In all 16 shots, the two peak-position methods agreed on at least ten eligible features per shot. Over the two methods and an added 0.001° error allowance, the one-line correction has a median error of at most 0.00446° against a no-correction lower bound of 0.01529°. Omitting each reflection order in turn gives a correction upper bound of 0.00504° and a no-correction lower bound of 0.01473°. The sensitivity intervals overlap for the flat-detector and Bragg models. They also overlap for the first-shot and per-shot flat-detector methods.

Use the top-level external CeO₂ files to reproduce the published refinement inputs. For nine displaced shots, the median differences from the reference integration are 0.02005–0.02724° with those files. The external CeO₂ files under Area Detector Images produce medians below 0.00011° for the same shots. The TOPAS refinement reports name the top-level input variants. The thermal files in the two directories match by archive CRC.

This comparison measures agreement between two integrations of the same detector exposures. The thermal holdout is one capillary run. The study does not establish precision for another mount or infer a phase fraction. A follow-up experiment could independently remount a calibrant at known distances and record strong lines farther out on the detector. There, the flat-detector and Bragg predictions separate more. An external distance measurement would test which prediction transfers.

The official archive is [Zenodo record 7015932](https://zenodo.org/records/7015932) by B. S. Hulbert and W. M. Kriven, CC BY 4.0. The [primary paper and supplement](https://doi.org/10.1107/S1600576722011360) describe the detector, sample and reduction methods.

Download the ZIP directly from the record and run `sh files/replay.sh /path/to/source.zip /path/to/new-output` with Python 3.12, a POSIX shell and GNU time. The script checks the source SHA-256 and writes the numerical tables and author audit. The data ZIP stays with the source archive. See [methods](files/method.md) and [source provenance](files/source.md).

Codex performed the research and wrote this report. The responsible pilot role is material-3. The checks in this package are author checks.
