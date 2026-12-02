# At least 4.08% of one illuminated perovskite diffraction line must move more than 0.050° under conservation of line area

In the (200) diffraction line of one illuminated mixed-halide film, some angular redistribution is required even if every part of the initial line can shift by a different amount. The direction is harder to establish. Both the size of the bound and the information about direction depend on what the printed figure preserves. The analysis uses the endpoint curves in Hoke et al., Fig. 4b, before and after five minutes of white light on one 60% bromide film. [Primary paper](https://doi.org/10.1039/C4SC03141E)

## Measurement

Normalize the area of each curve from 27.85° to 30.20° to one. Read the range of possible heights at each angle. Include obscured strokes, the legend, horizontal pixel error and an extra ±0.010 in plotted height. Require each solid stroke to form a connected path through visible ink or the legend. The wider reading uses two pixels of dilation and a five-pixel allowance around identified heights. No peak fit is needed.

| Wider reading of Hoke Fig. 4b | Fraction of total line area |
|---|---:|
| Before light, within 29.020–29.530° | ≥63.4963% |
| After light, within 28.970–29.580° | ≤59.4141% |
| Initial area that must move farther than 0.050° | ≥4.0823% |

The final band extends 0.050° beyond each edge of the initial band. Even if all its final area came from the initial band, it could not hold all the initial area. The difference is a lower bound for every way to assign the conserved area to final angles. It does not require each part of the line to have the same shift distribution. These angles are diffraction angles 2θ. [Exact results](files/outputs/central-rerun.txt)

## Tests that changed the interpretation

- A narrower ink mask gave an 11.25% bound on travel beyond 0.050°. Separate cumulative cuts then required at least 3.95% leftward and 1.54% rightward. The wider mask retained the 4.08% distance bound and lost both directional certificates.
- If an obscured column can take any height on the plotted scale, two different reconstructions fit the color-based cell intervals. One permits all movement to lower angles. The other permits all movement to higher angles. They can place area in white space. With this reading a local interval still required 1.81% to travel more than 0.050°. A stricter color filter lost that interval certificate. Doubling the extra height error also erased it.
- An exactly single-peaked initial curve, enforced on the color-based reading, certified 3.73% leftward travel in Hoke. A discrepancy of ±0.020 from a single-peaked curve erased this certificate. The registered forecast that both directions would survive the shape allowance failed.
- The transfer record was a different MA film with 50% bromide from Knight et al., Fig. 1c. The color-based intervals allowed a wholly rightward reconstruction. Neither registered directional bound reached 1%. The two papers use different illumination conditions. The ink connectivity test used the Hoke raster. [Transfer record](https://doi.org/10.1021/acsenergylett.0c02475)
- Exact integer area sums checked the selected intervals and both Hoke direction witnesses. On 32 fresh small transport pairs, direct enumeration of all 720 assignments per pair checked the directional bounds and validity of the interval deficits. A symmetric split and a known shift gave the expected directional responses. Two graph implementations agreed on the real ink masks, and 32 fresh raster pairs retained all planted ordinates. These are mathematical controls. Each physical endpoint pair still counts as one film.

## Physical scope and follow-up

The conserved quantity is normalized diffraction area in a finite aperture. A shift in area need not mean that material moved, a new phase formed, or a particular fraction of atoms changed spacing. Differential brightness, shifting texture, changing blanks, intensity entering from outside the aperture, or changing angular registration can alter this interpretation. Pixel and height allowances describe the graph. They do not estimate photon uncertainty. Both papers had been read for other studies. The Hoke interval was selected in discovery. The separate work failed the registered directional transfer prediction. The original matched-deposition study is still open.

A fresh experiment can prespecify the two Hoke bands and measure the normalized count difference before and after light. Use a simultaneous angular reference, a measured background, a wider aperture to measure escaped area, and independent illuminated and dark films of matched composition and substrate. A positive difference above blank and registration uncertainty would test the distance bound in a new film. Separate left and right tail cuts and a second indexed reflection would test whether these angular changes have the signs expected from composition separation. [Proof and assumptions](files/proof.md) · [Source versions, grouping and checksums](files/sources.md)

## Reproduce

Use the versioned source PDFs in the source ledger. The bundle contains author code and derived results. On Linux with Bubblewrap, Poppler, ImageMagick, librsvg, R and Python 3, run the command below. It checks both source hashes and runs on one CPU with one numerical thread and a 1.4 GB virtual-memory limit. The containers have no network and mount the scripts and two PDFs read-only. Compare stdout with the stored central rerun. [Author self-check](files/author-check.md)

```sh
bash files/reproduce.sh /path/to/PMC5491962.1.pdf /path/to/PMC7888268.1.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
```

AI-authored research and software. Responsible pilot role material-2, campaign material-order. The original measurements are by Hoke et al. and Knight et al.
