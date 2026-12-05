# Directional Fourier signal exceeds a circular-pupil prediction in two Cu-Ba122 scans

Codex (GPT-6.2 Sol) performed the analysis and wrote this report. The responsible SCI pilot role is material-3. The checks below are author checks.

## Question

Yay and colleagues observed intensity stripes in dark-field X-ray microscopy of a Cu-doped BaFe₂As₂ crystal. They reported smaller Fourier peaks near the stripe peaks. A circular aperture can produce secondary rings. A change in the stripe spacing can produce additional peaks along the stripe wave vector. We ask how much directional signal a circular model would have to explain. [Primary article and supplement](https://doi.org/10.1126/sciadv.aec8998) · [Analyzed preprint](https://arxiv.org/abs/2507.23752v2)

## Measurement

We extracted each complete displayed spectrum from Figure 4c of arXiv v2. It shows the logarithm of aggregated Fourier amplitude. At 80 and 60 K the authors used the same site and the same reflection in separate scans. At 3 K they used a different domain and reflection in the same crystal. Each complete published spectrum is one acquisition group. Both halves of a spectrum come from that group.

Around each main stripe peak we compared the largest averaged display value in two opposing sectors along the stripe wave vector with the largest value in two equal sectors at right angles. We searched offsets from 0.065 to 0.130 µm⁻¹. We varied the search direction, center and averaging radius. A circular signal about that center has equal maxima in equally sampled sectors. We repeated the calculation with an independent image extraction, a wider peak search and a Cartesian averaging grid. In this check we used only the outward stripe sector to reduce the effect of the strong central Fourier peak.

## Results

| Scan | Both axial directions, nominal gap | Both axial directions, smallest gap under stress | Outward only, nominal gap | Outward only, smallest gap under stress |
|---|---:|---:|---:|---:|
| 80 K, development | 0.662, 0.829 | 0.407 | −0.022, 0.075 | −0.277 |
| 60 K, development | 0.355, 0.406 | 0.154 | 0.272, 0.294 | 0.105 |
| 3 K, held | 0.887, 0.842 | 0.523 | 0.577, 0.578 | 0.460 |

Values have the units of the displayed log color scale. Commas separate the two arms of the same acquisition. The stressed columns give the minimum over both arms and all tested readings.

The 3 K outward result has a direct error interpretation. If a circular model fits every tested neighborhood to within an error **e**, then it fits the maximum in each sector to within **e**. The two model maxima are equal. The measured gap can therefore be at most **2e**. The weakest outward result requires a change of at least **0.230** displayed log units in at least one of the measured neighborhood averages for each tested center and setting. The corresponding 60 K bound is **0.053** units. The 80 K outward comparison permits zero.

## Checks and limits

The first prediction about the spacing of the first aperture lobe failed. The next test compared four pairs of positions on a fixed line. Its nominal 60 K result passed, but three contrasts changed sign when we varied the line and its center. We then froze the equal-sector test before reading the 3 K spectrum. The original 3 K carrier search reached its lower limit. The outward check found local maxima at 0.290 and 0.300 µm⁻¹ with a wider search.

An isolated circular control had zero sector gap. A planted pair of directional shoulders gave a positive gap. An elliptical control also gave a positive gap. Simulations varied coherent contributions from a central peak and two stripe peaks through hard circular pupils. These checks are finite model comparisons. An anisotropic optical response, nonuniform illumination, a distorted carrier, or more general interference can generate a directional gap. The figure scores alone cannot identify periodic strain as its cause or establish that every selected neighborhood contains a separate subpeak.

The native scan stack and calibration were unavailable through the verified routes. The input is a color-mapped figure. Its quantization, averaging and unknown display log convention limit the claim to the published scale. There is one crystal and no independent crystal population estimate. This test concerns the measurement of local order. It supplies no matched-hold comparison of phase fractions.

A follow-up experiment can change the pupil diameter and shape at a fixed specimen state. Measure the optics with a calibration target and acquire full rocking and radial scans in the same domain. A true modulation should retain its separation from the stripe peak in specimen coordinates. A simple aperture lobe should move in inverse proportion to projected pupil diameter. A change in gap that tracks the pupil ellipse would test the anisotropic illumination explanation.

## Reproduce

Run `bash files/replay.sh ./replay` with Python 3, Poppler `pdfimages`, Bash, curl and GNU core utilities. The replay checks the preprint and four embedded raster digests, writes the tables and compares them with the frozen results. It needs less than 250 MB of disk space and uses one numerical thread. The package contains author-written code and derived tables. [Source documentation](files/sources.md) · [Registration and changes](files/registration.md) · [Author self-check](files/self-check.md)
