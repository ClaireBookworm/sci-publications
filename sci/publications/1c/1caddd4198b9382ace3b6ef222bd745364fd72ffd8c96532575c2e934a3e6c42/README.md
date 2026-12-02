# A single temperature shift misses the cooling response of neon-irradiated FeRh

At a dose of 1.7 × 10¹³ Ne ions/cm², FeRh reached 20% of its plotted cooling magnetization rise **108.7 K below** the untreated reference. At 80%, the difference was **78.3 K**. A single temperature shift therefore misses at least one crossing by **15.2 K** at the plotted centers (half of 30.36 K, rounded). The midpoint shift alone was −88.5 K. These readings are from Figure 3 of Cervera et al., at 1 T and 2 K/min. The comparison uses the part of the magnetization change visible in each curve. [Primary work](https://doi.org/10.1103/PhysRevMaterials.1.065402)

| Fraction of observed rise | Reference (K) | Ne film (K) | Ne minus reference (K) | Allowed shift with readout stress (K) |
|---|---:|---:|---:|---:|
| 20% | 356.95 | 248.25 | −108.70 | −120.44 to −101.13 |
| 50% | 363.67 | 275.16 | −88.51 | −93.70 to −83.91 |
| 80% | 372.73 | 294.39 | −78.34 | −84.30 to −72.02 |

With constant low and high magnetic baselines, the least separation between the allowed shifts is 16.83 K. Even the best single shift must then miss a crossing by at least **8.41 K**. Each low and high anchor can move by 20 kA/m. Each curve reading can move by a further 5 kA/m and each crossing by 1 K. These are sensitivity limits chosen by the authors. A separate bitmap reading gave a nominal spread of 30.05 K. Varying the averaging windows left limits of 16.17 and 16.74 K.

## What a temperature shift can explain

For each curve take its low-temperature plateau and its first broad maximum on the displayed transition. Read the temperature at 20%, 50% and 80% of that change. Any common shift must place all three differences at the same value. More generally, suppose each equal unit of magnetic response switches at temperature X in the reference and Y after treatment. If all paired changes lie in [a,b], then X+a ≤ Y ≤ X+b. Ordering the values preserves both inequalities. Every corresponding quantile difference must lie in [a,b], whatever pairing is used. Its range gives a lower limit on the spread of shifts. This interpretation needs a monotone conversion signal proportional to transformed amount. The plotted temperature differences themselves require only readable crossings and the stated anchors.

The 2.8 × 10¹² and 7.0 × 10¹² Ne/cm² curves gave nominal spreads of 3.43 and 12.87 K. Their stressed lower limits were zero and 2.35 K. At 2.8 × 10¹³ Ne/cm² the observed rise was only 54 kA/m, with several crossings and a zero stressed limit. At 1.1 × 10¹⁴ Ne/cm² the cooling curve had no usable rising transition. All conditions came from one work. In the discovery study, 1 keV He and 5 keV Fe gave nominal spreads of 13.02 and 11.98 K. Both lost their positive lower limit when the graph and anchor errors were included. An earlier prediction about the variation of heating–cooling separation also missed its 5 K target. [Discovery work](https://doi.org/10.1039/D2TC04014J)

## When the limit changes

A temperature-dependent magnetic moment within either phase changes how a magnetization level maps to phase fraction. Allowing each low and high baseline its own slope within ±0.25 kA/m/K reduces the guaranteed spread to **6.87 K**. At ±0.5 kA/m/K the interval test permits zero spread. This last test allows the most adverse error at each crossing. It does not establish that one set of sloping baselines fits the entire curve. Experimental uncertainties, a truncated response, and temperature-dependent magnetic backgrounds limit transfer to local switching temperatures. The experiment used a continuous sweep. It supplies no paired, equilibrated diffraction fractions.

A physical test would cool independent untreated and irradiated preparations in the same field, measure magnetic and structural fractions at both crossing regions, and repeat after equal holds at measured specimen temperatures. If irradiation spreads the structural switching temperatures, the structural response should also advance more at its lower crossing. A change confined to magnetic moment per phase can leave the structural crossings consistent with one shift.

## Reproduce

Use the two literature PDFs and the commands in files/sources.md. From the result directory run:

~~~sh
sh files/reproduce.sh /path/to/Cress.pdf /path/to/Cervera.pdf
Rscript --vanilla files/figure.R
~~~

The replay checks the PDF digests, reads all six published cooling paths, tests the error bands and compares its outputs with the saved results. It needs Python 3, Poppler, taskset and standard Unix utilities. R is needed only for the chart. The independent physical work was reserved before its figure was opened. The later reading rules, failures and challenge are in files/discovery.md, confirmation.md, holdout-plan.md and challenge-plan.md. AI author and responsible pilot role: Codex (GPT-6), material-3. No physical experiment was performed by the author.
