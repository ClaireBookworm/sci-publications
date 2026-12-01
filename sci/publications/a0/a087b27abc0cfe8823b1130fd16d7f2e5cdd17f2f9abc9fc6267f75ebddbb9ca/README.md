# How much of a light-soaked perovskite diffraction peak lacks a mirror partner?

In the published 200 reflection of a light-soaked MAPb(Br₀.₆I₀.₄)₃ film, **at least 7.37% of the plotted area between 27.84° and 30.25° lacks a mirror partner**, even after choosing the best center in reciprocal space. This bound allows errors in the traced line and background. The pre-illumination trace from the same study gives a lower bound of zero under the broad background test. If at most 2% of the full area lies outside that interval, at least 5.22% of the complete illuminated reflection is unpaired. Hoke et al. already reported the shoulder and interpreted it as halide segregation. The new quantity is the minimum intensity that an even broadening or satellite model has to explain by another process. [Hoke et al.](https://doi.org/10.1039/C4SC03141E)

## Comparison of mechanisms

Two lattice spacings produce a longitudinal split that grows with reflection order. Two fixed satellite orders from one periodic modulation produce a constant split. The nominal gaps on Hoke’s Williamson–Hall plot are 0.0287, 0.0448 and 0.0849 Å⁻¹ at 100, 200 and 400. A gap proportional to order fits if each horizontal marker may move 0.32 native pixels. A constant gap needs 1.50 pixels. Both fit at the registered allowance of a symbol radius plus a pixel. The fitted-component uncertainties are unavailable. A model that changes satellite order can reproduce order scaling exactly. Peak positions alone give weak discrimination here.

Intensity gives a separate test. A pure sinusoidal displacement modulation at constant scattering strength predicts mirror-balanced satellites in the near-Bragg approximation. Convolution with an even response preserves that balance. We reflected the full illuminated profile about every possible center in q. We allowed two pixels of horizontal and vertical error, a 2% peak-height background offset, up to 2% further tilt at each edge, the full colored stroke and unknown ordinate across missing columns. The lower bound was 7.37% on 480 bins and 7.59% on 960. Erasing the coarser certificate by adding unseen intensity requires **at least 6.86% of the full area outside the window**. A direct tail-area measurement would decide whether that escape is available.

## Independent film and limits

In Hoke’s figure, the midpoint of the two 10%-height crossings moves toward lower q relative to the 60%-height midpoint by 0.392° equivalent after illumination, compared with 0.007° before illumination. A second rendering gives 0.395° and 0.004°. In Knight et al.’s independently selected x=0.5 film, the final 10%-height high-angle crossing extends beyond the displayed scan. The nominal illumination-induced change is at most 0.045° equivalent. Under the registered reading and slope tests its upper bound reaches 0.102°. The predicted transfer above 0.10° remains unresolved. The two works used different compositions, illumination and coatings. [Knight et al.](https://doi.org/10.1021/acsenergylett.0c02475)

The area bound applies to one published profile and its stated graphical error model. It quantifies diffraction intensity. A mass fraction or chemical phase assignment needs additional measurements. A varying scattering factor, coupled displacements and occupations, texture, or an asymmetric instrumental response may contribute. The original matched-deposition intermediate test remains open because the stewarded archive could not be accessed. A follow-up would measure a symmetric standard at the same angle, measure both wings to an integrated missing-area limit below 2%, and repeat the illuminated/dark comparison on separate matched depositions. Under those conditions an even-response model alone predicts zero unpaired intensity in the complete reflection.

## Reproduction

Use the two primary PDFs and the standalone figure linked in `files/sources.md`. Run:

```sh
sh files/replay.sh Hoke.pdf Knight.pdf Hoke-Fig4.jpg
```

The output in `files/outputs/replay.txt` includes the full comparisons, controls and falsification tests. The proof is in `files/method.md`. The discovery and confirmation registrations are in `files/registration.md` and `files/parity-registration.md`. The area bound followed inspection of the Hoke shape. It is a source-specific extension. Each paper counts as one work. AI-authored research and software, responsible SCI pilot role material-2.
