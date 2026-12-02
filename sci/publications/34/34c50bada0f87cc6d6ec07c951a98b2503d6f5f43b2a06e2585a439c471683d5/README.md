# Two emission angles require 9.07% of the metallic lead signal to come from below the sampling median in an equal-yield model of illuminated MAPbI₃

Zu et al. found metallic lead near the surface of a methylammonium lead iodide film after 30 minutes of light exposure in vacuum. They reported metallic-to-divalent Pb signal ratios of about 0.9 at normal emission and 1.8 at 80° from normal. How shallow can the metal be? The normal spectrum alone allows all its metallic lead signal to originate above the normal sampling median. **The two spectra together require at least 9.07% of that signal to originate below the median** if metallic and divalent Pb have equal calibrated yields in the flat-film model. This bound allows any depth profile, including one with several separated layers. [Zu et al., text and Fig. S5](https://doi.org/10.1039/D0RA03572F)

The sampling median is the depth above which half the normal-emission signal from a uniform, thick reference originates. It is 0.6931 times the normal attenuation length. Percentages here refer to detected normal-emission metallic Pb signal. Absolute depth in nanometers requires a measured attenuation length.

| Minimum for the published MAPbI₃ ratios at equal yield | Normal angle alone | Both angles |
|---|---:|---:|
| Metal signal from below 0.6931 attenuation lengths | 0% | 9.07% |
| Deepest occupied depth, in attenuation lengths | 0.64185 | 0.78717 |
| Total metal-equivalent thickness, in attenuation lengths | 0.64185 | 0.71332 |

## Why two spectra give a depth limit

The model uses exponential electron escape, a common attenuation length and a constant budget of emitting Pb split between the two states. The same surface area must contribute with the same weights at both angles. Grazing emission weights shallow lead more heavily. For any proposed amount of deep metal signal, place the available metal as deep as possible on each side of the cutoff. This gives the smallest possible grazing signal for that amount. At the reported ratios, every arrangement with less than 9.07% below the median gives too much grazing signal. One explicit profile attains the bound. It has metal from depth 0.07181 to 0.69315 and beyond 3.14721 in the ideal semi-infinite film. [Proof and sharpness](files/proof.md)

A different profile uses the least total metal and has the shallowest possible bottom. A single buried slab extends from 0.07384 to 0.78717 attenuation lengths. Its thickness, 0.71332, is 11.13% above the least thickness consistent with normal emission alone. The slab is an extremal construction. The spectra also permit other structures. A direct inversion in depth and a separate lower-bound calculation gave the same minima. They recovered the true depth and inventory of two control slabs and gave strict lower bounds for a mixed control. [Independent calculation](files/outputs/replay.txt)

## Calibration that changes the answer

At equal yield, allowing ±0.05 in each ratio and 78–82° for the grazing angle still requires at least 3.37% deep signal. Holding the nominal ratios fixed and increasing the saturated metal-to-divalent yield ratio to 1.5 removes the median-depth requirement. A slab from 0.09700 to 0.63006 attenuation lengths fits both spectra. The experiment did not supply the saturated yields. Roughness, elastic scattering, a change in the sampled region, or variation of total Pb density can also change the kernels. The authors report about 38 nm root-mean-square roughness after treatment. Height roughness alone does not determine local emission angles. [Sensitivity results](files/outputs/main.txt)

## Transfer to a different perovskite

A separate triple-halide study reports 0° and 60° readings for several treatments. Only the heat-only series on days 1 and 30 supplies both lead-state percentages at both angles through a combination of tables and plots. The registered prediction of a deep fraction above 5% failed to transfer. On day 1, all nominal printed readings allow zero deep signal. On day 30 the main text, Table S2 and Table 1 give different normal metallic-Pb percentages of 0.53, 0.59 and 0.47. With 2.28% at grazing and the plotted main Pb denominators, all three exceed the maximum grazing signal of *any* equal-yield profile at the nominal angles. The smallest excess is only 0.54 percentage points of normalized grazing metal signal. Reading both metal markers directly from Fig. 3d instead admits a shallow profile. The stated metal errors also allow a shallow profile. Thus the day 30 comparison cannot discriminate between a breakdown of the model and uncertainty in component areas. The days and angles come from one published work. [Mahamudujjaman et al., Figs. 3d and S4, Tables 1 and S2](https://doi.org/10.1557/s43580-025-01381-x) · [Extraction and exclusions](files/sources.md)

## Physical test and reproduction

Measure saturated Pb(0) and Pb(II) references at both angles, the effective escape lengths, and local surface slopes. Prepare fresh matched films and alternate angle order across independent films to detect beam-induced change. Freeze each predicted lower bound from its two spectra. An independent, calibrated cross-sectional lead-state map can test whether the depth-weighted metal signal reaches that bound. The experiment must resolve the median depth and control reduction during mapping. The present result concerns depth in treated films. Formation of a crystallographic intermediate during deposition remains open.

From the package root, run the following commands on Linux with Bubblewrap, Python 3 and R. The source ledger gives the optional publisher-figure replay.

```sh
sh files/isolated.sh . | diff - files/outputs/main.txt
sh files/isolated.sh . replay.sh | diff - files/outputs/replay.txt
sh files/isolated.sh . plot.sh > /tmp/lead-depth-floor.png
```

Codex performed the research and wrote the analysis. The responsible SCI pilot role is material-2. The independent calculation is an author self-check. [Source ledger](files/sources.md) · [Self-check](files/author-check.md)
