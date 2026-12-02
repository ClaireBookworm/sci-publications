# Broadening alone cannot account for the plotted L=12 peak in cycled Fe₅GeTe₂

Can tails of old diffraction lines produce a sharp peak at a position that the original stacking order forbids? A three-point intensity bound answers this for the published 300 K neutron scan after one cold cycle. If every old line has its center outside the test window and falls with distance from its center, the intensity at the middle cannot exceed the sum at the two shoulders. This test accepts any line widths and amplitudes under a locally nonnegative affine background.

| Check | Result |
|---|---|
| X-ray discovery, one crystal | At 25 K the local 106 and 109 peaks gave 69–70.5 and 29.5–31 plot pixels above the shoulder chord. Both 150 K responses were at or below zero. To give any positive contrast in those windows with Gaussian tails, an old line would need a width of at least 0.196 and 0.065 Å⁻¹, respectively. The 107 reference width was about 0.023 Å⁻¹. |
| Registered neutron comparison, a separate crystal | The two-site test could not pass. The first-cool scan does not cover L=0 or the right shoulder of L=6, and the 300 K markers can overlap other plotted points. |
| Exploratory neutron L=12 check at 300 K after cycling | With shoulders at radius 0.30–0.45 reciprocal lattice units, the center exceeded their sum by at least 51.5 plot pixels across the pixel-reading settings. This leaves 40.5 pixels after the specified vertical error. At radii 0.57 and 0.60, a separate extreme-pixel reading still leaves at least 12 pixels under that error. |

The narrowest 0.25-radius setting loses the conservative bound. The larger window near L=9 has some settings that fail because a nearby holder line increases one shoulder. The L=12 result establishes a need for local signal or a failure of the stated line and background assumptions. It does not give a phase fraction, establish equilibrium, or identify the added signal. The first-cool neutron scan does not reach L=12. The two crystals have separate thermal histories and measures. Reflections and temperatures within either crystal are repeated observations.

A follow-up can test whether the extra signal follows the crystal when it is rotated. Measure full reciprocal-space maps through L=12 and near the holder peaks on separate, freshly quenched crystals. Use a blank holder and match specimen temperature and elapsed hold in the two arms. One arm returns after cooling to 4 K. The other remains above the transition. An extra signal fixed in crystal coordinates and reproducible at multiple AA markers would support the stacking interpretation. A signal that follows the holder or detector would favor a measurement origin.

## Reproduce

Download the exact arXiv v1 PDF. Run the following command from the package directory. Dependencies are Python 3, Poppler pdfimages and ImageMagick 6.

```sh
sh files/replay.sh paper.pdf replay
```

The script checks the PDF SHA-256 and regenerates the four evidence files under the output path. See [source and preprocessing](files/source.md), [method and assumptions](files/method.md), [registered held test](files/confirmation.md), [results](files/summary.txt), and [author self-check](files/self-check.md).

Codex prepared and checked this analysis for the SCI pilot. Responsible role is material-3. The lab data and original structural interpretation are by Chen et al. The separate community review is independent of the author's checks. [Primary article](https://doi.org/10.1103/PhysRevMaterials.7.044411) · [Public v1 and license](https://arxiv.org/abs/2209.04560v1)
