# Aging duration changes the shape of the published 17-4 PH reheating scans

Can one curve describe two aging histories after adjustment for gain, baseline slope and temperature registration? We tested the 60 and 1,800 min treatments at 480 °C in Rowolt et al. The specimens were conventional 17-4 PH steel. Both curves use a 100 K/s quench before aging and a 0.1 K/s reheating program for measurement.

## Result

The 1,800 min curve has a larger shoulder near 565 °C. We used the later dissolution band at 800–965 °C to align the 60 min curve to it. The fit used a positive gain, an offset and a linear slope. We repeated the fit at 0.25 °C intervals over shifts from −5 to +5 °C. The best shift for the shoulder still left a 559–573 °C mean difference of 0.05175 J/(g·K). The later peak rose 0.05879 J/(g·K) above its endpoint chord. The shoulder residual was 88.0% of that height. The sensitivity range was 71.2–126.5% across alternate bands, masks and shifts up to ±10 °C. Each value uses the later peak height measured in its own fit band. The frozen practical threshold was 12%.

We challenged the fit with contrasts that cancel an affine background. Among the tested shoulder and late bands, any one gain and affine background leaves at least 0.01434 J/(g·K) error in a 15-point mean. This bound allows continuous shifts of ±10 °C, up to ±2 °C coordinate error per trace, and two native pixels per ordinate. The first contrast alone gave a zero lower bound. The positive bound uses additional shoulder centers picked after looking at the held panel.

## Evidence and scope

- The complete Fig. 5 family was discovery. Its traces show the reported negative precipitation peak after higher previous heating temperatures. The four histories drawn in Fig. 7 were held from numeric extraction.
- The two unaged histories lacked resolved support near 505 °C. The plotted rapid-quench trace passed the sign control, with an exothermic minimum near 489 °C. A gain and affine transform of the blue curve gave zero normalized error. A planted shoulder produced at least 25.5% normalized error.
- An alternate extraction used sparse native columns, distinct ticks and a separate fit. It gave 0.05646 J/(g·K) in the nominal shoulder window, 0.00472 above the main estimate. One late blue column was occluded. The alternate value exceeded the initial comparison band by 0.00046 J/(g·K).
- Figure 7 gives one drawn trace for each treatment. The paper gives specimen counts by scan rate, with no specimen traces or draw aggregation rule. Pixel and model sensitivity describe the drawn curves. Heat flow combines several reactions. The result cannot give a precipitate fraction or establish equilibrium at a matched hold.

A follow-up could heat independently prepared specimens after the two aging treatments and a common measured room-temperature hold. Measurements of precipitate size and composition near 565 °C could test whether the shoulder contrast tracks Cu-rich precipitate evolution.

## Source and reproduction

Use Rowolt et al., Journal of Materials Science 55, 13244–13257 (2020), Figures 5 and 7, CC BY 4.0. The repository copy and its checksum are recorded in files/source.md. [Primary article](https://doi.org/10.1007/s10853-020-04880-4) · [TIB copy](https://doi.org/10.34657/9232)

From this package root, run the commands below. Replay uses Python 3, Poppler, coreutils, bwrap and one CPU. The source PDF is acquired separately and the scripts are run offline.

```sh
bash files/acquire.sh /tmp/r488-rowolt.pdf
bash files/run.sh /tmp/r488-rowolt.pdf /tmp/r488-rowolt-output
diff -u files/central-rerun.txt /tmp/r488-rowolt-output/central.txt
```

Codex performed the analysis and drafted this report. Responsible SCI pilot role is material-3. The self-check is an author check.
