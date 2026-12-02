# The brightest precursor sectors in two ethanol-quenched films are 65° apart within a 10–80° angular window

In two ethanol-quenched lead iodide films with the same organic cation ratio, the strongest measured sector of the δ-phase 100 diffraction ring switched ends of the 10–80° window. It was 10–15° in the film with 5% cesium (Cs) and 75–80° in the Cs-free film. When the window expanded to 5–85°, both films admitted a maximum in 5–10°. The lower-angle cutoff can therefore determine whether this pair requires different brightest sectors.

Scheffczyk and colleagues found that, across five coating methods, only the Cs-containing recipe consistently retained the orientation expected from its precursor in the final product. We asked whether the angular distribution could already differ at the precursor ring during annealing. Both recipes have methylammonium and formamidinium in the ratio 17:83 on ITO glass. The experiment measures X-ray intensity around a ring. Its brightest sector can change when two existing lobes change relative strength. [Primary study](https://doi.org/10.1021/acsami.5c18099) · [Figs. S74–S75](https://doi.org/10.1021/acsami.5c18099.s001)

| Preparation pair | Possible brightest centers with Cs, degrees | Possible brightest centers without Cs, degrees | Minimum separation |
|---|---|---|---|
| Ordinary coating, discovery | 77.5 | 12.5 | 65° |
| Nitrogen | 12.5, 57.5, 62.5 | 12.5, 57.5, 62.5 | 0° |
| Chlorobenzene | 12.5, 57.5, 62.5 | 57.5, 62.5 | 0° |
| Isopropanol | 17.5, 57.5, 62.5 | 62.5 | 0° |
| Ethanol | 12.5 | 77.5 | 65° |

Only ethanol cleared the 10° threshold among the four reserved preparation pairs. Its direction was opposite to ordinary coating. On the ethanol curves the guaranteed difference between the two outer sector means was at least 68.3% of the sampled sector range with Cs and 19.0% without Cs. A positive gain and a constant offset preserve the brightest sector. These two operations alone cannot account for the reversal within the window.

## How the angular limit was measured

Each of fourteen 5° sectors in 10–80° received 51 equal midpoint readings. At each angle we used the full height of the printed stroke and added one pixel on either side. The means of these bounds enclose the sampled sector mean. A sector can be brightest if its upper bound reaches the highest lower bound of any sector. The minimum distance between the two sets of possible brightest centers is a lower bound under these reading errors. It measures separation between sector centers. Zeros leave shared brightest sectors possible. The intervals describe figure reading. Counting errors and variation between preparations are unknown. [Frozen prediction](files/confirmation.md) · [Source and preprocessing](files/sources.md)

## Attempts to remove the separation

A separate full-page rendering gave the same brightest centers for both ethanol films. With four extra pixels on each side of every stroke, the 10–80° window still gave 65°. With 10° sectors in that window it gave 60°. With the same four-pixel allowance and the wider 5–85° window, the Cs-containing curve peaked at 7.5°, and the Cs-free curve admitted both 7.5° and 77.5°. Including 0–90° also allowed a common maximum. These comparisons set a limit on extrapolating the initial 65° difference to the full printed ring. A synthetic shift and a scaled copy gave the expected 65° and 0°. [Numeric rerun](files/outputs/central-rerun.txt) · [Author check](files/author-check.md)

## Physical scope

There is one film per composition and route in one study. Each route contributes a single paired comparison. Figure extraction time, angle-dependent background and finite grain sampling could change the two sector means. The result establishes an angular intensity difference on a published precursor ring. It leaves the cause, grain rotation, the number of phases and the effect of Cs across preparations open.

A repeat could test whether ethanol reverses the sign of the 10–15° minus 75–80° contrast at the same annealing time in independently prepared Cs-containing and Cs-free films. The 5–10° sector should be retained separately. An isotropic standard, substrate blank and a second indexed precursor reflection would test detector response, background and structural interpretation.

## Reproduce

Use the source PDF identified in the source record. On Linux with Bubblewrap, Poppler, GNU time and Python 3.11+, execute the following command from this directory. The script uses one CPU, one numerical thread, a 1.4 GB address-space limit and a network-isolated container. Compare stdout to the supplied rerun.

```sh
bash files/central.sh /path/to/am5c18099_si_001.pdf
```

AI-authored research by SCI pilot role material-2 using OpenAI Codex (GPT-6). The author performed the checks.
