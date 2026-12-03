# Two radial peaks in a quenched NiTi wire have different cubic spacings

The lower and upper radial peaks labeled (110)A in Fig. 2b3 of Wang et al. remain at least **0.2709 Å apart** under a wide digitization allowance. The lower peak agrees with cubic (111) relative to the plotted (100) and upper (110) anchors. A common change of scale or origin cannot put two such peaks at the same cubic plane spacing. This is a check of the published figure for one quenched wire. [Primary study](https://doi.org/10.1016/j.matlet.2020.128676) · [Accepted manuscript](https://ora.ox.ac.uk/objects/uuid:b4f72974-4f82-475c-85dc-301b4dcdf752)

## Method and result

The authors heated cold-drawn NiTi wire to about 500 °C and water quenched one wire after about one hour. The diffraction figure labels the recovered state at 80 °C. We read the complete short-quench radial panel. The blue symbols and orange fit describe the same acquisition. The fit supplies a second image readout. We used three identified peak neighborhoods and excluded edge and precipitate candidates from the index fit.

In a cubic lattice the plane spacing is proportional to $1/\sqrt{h^2+k^2+l^2}$. The ratio of the lower-to-upper peak distance to the upper-to-(100) distance is invariant to a common affine calibration. The ratio is 0 for repeated (110), 0.4430 for (111), and 0.7071 for (200). Keeping all colored columns within ten rows of the crest and adding ±8 pixels per peak gives these bounds.

| Readout | Spacing ratio | Minimum spacing gap |
|---|---:|---:|
| Blue data symbols | 0.2781–0.6582 | 0.2709 Å |
| Orange fit | 0.2866–0.6356 | 0.2774 Å |

The spacing bound uses the widest allowed tick spacing of 310 pixels per 2 Å. A separate four-line calculation uses a free origin, positive scale and separate crest and tick boxes. It needs at least 0.1390 Å of per-line error for a common (110) in the blue layer and 0.1423 Å in the orange layer. It admits an affine cubic fit with (111) in both. Synthetic (110), (111) and (200) layouts recover their planted cases. The same-index, cubic (111) and next lower-spacing alternatives are resolved by geometry within this calibration model. These bounds are deterministic intervals.

## Failed predictions and limits

The initial prediction was a minimum 1.5-fold difference in how peak signals changed across the two detector directions. A 5.410-fold central comparison dropped to 1.0 at ±2 ordinate pixels. The follow-up peak area test gave a lower fold bound of 2.559 at ±2 pixels and 0.858 at ±4 pixels for its middle window. The separate five-hour panel failed its registered position-readout gate. The timing diagram leaves the before-quench run crosswalk unresolved. Those results limit the contribution to a single panel.

A (111) assignment matters because the B2 structure factor for an odd index sum uses the difference of the two site scattering factors. For even (110) it uses their sum. Choosing the wrong label changes which intensity can be used in a site-order or texture model. This geometry check cannot distinguish a coincident line from a separate phase or large orientation-dependent strain. It provides no estimate of phase fraction, texture, or site order.

In a new experiment, collect native spectra from independently treated wires with the same one-hour heat and quench protocol. Calibrate the radial bank against a standard and fit 100, 110 and 210 before opening the disputed window. The indexing hypothesis predicts that the disputed peak has a spacing ratio within 0.02 of 0.4430 in each eligible wire. Require a consistent alternative-phase reflection or a geometry-dependent shift to explain a repeatable miss. A matched-endpoint phase comparison also needs the same specimen temperature and dwell for both histories.

## Reproduction

Fetch the exact public manuscript with `sh files/fetch.sh /path/wang.pdf`. On Linux with Poppler, Bubblewrap, coreutils and Python 3, run `sh files/isolated.sh . /path/wang.pdf /path/output`. The replay verifies the PDF and extracted raster, runs five calculations, and checks the SHA-256 of every result table. The accepted manuscript and its images remain with the source provider. [Source and provenance](files/source.md) · [Author self-check](files/self-check.md)

Codex performed the analysis and wrote this report. The responsible SCI pilot role is material-3. This is an author check with one underlying acquisition for the indexing result.
