# A half-oxidized metavivianite model costs about 0.24 eV per six iron atoms more than a mixture at the same oxidation

At 298.15 K, a published model of metavivianite with three hydrogen vacancies sits above an equal mixture of models with two and four vacancies. Each cell contains six iron atoms. The two descriptions use the same amount of iron, phosphate and hydrogen. The excess free energy is **0.23–0.26 eV per six-iron cell**, or about 0.12 eV per Fe₃ phosphate formula unit. This gives a target for any proposed stabilization of the uniform state.

## The comparison

Removing one neutral H atom oxidizes one of the six iron atoms in the model. Sassi and Rosso calculated structures across this series. They reported a stability window for metavivianite and showed separate regions for specific oxidation states in their temperature–pressure diagrams. We ask a narrower question. At half oxidation, how much energy would a uniform structure have to gain to compete with two regions of the same crystal type at different oxidations? [Original calculation, especially equations 2–3 and Figure 5](https://doi.org/10.1021/acs.jpcc.4c07790)

Let G₂, G₃ and G₄ be the plotted reaction free energies for the structures with two, three and four H atoms removed from Fe dimers. With negligible interface cost, the energy excess per cell is G₃ − (G₂ + G₄)/2. The two sides both average three vacancies. A reservoir term proportional to vacancy count and a common reference energy therefore cancel. The comparison uses only the solid metavivianite curve in each panel. It remains valid if another phase or vacancy pattern lies lower still.

| Hydrogen reference, 1 bar | Excess per six-Fe cell | Range from adverse figure readings |
| --- | ---: | ---: |
| H₂ | 0.257 eV | 0.109–0.406 eV |
| H₂O, oxygen-rich model | 0.234 eV | 0.190–0.280 eV |

The ranges allow each marker to move two pixels and each outer axis tick one pixel. They describe the precision of reading the figure. The calculations in both panels share the same structures. An independent marker reader located the three dots without specifying their heights and gave 0.257 and 0.232 eV. In the water panel, the third vacancy costs about 0.73 eV and the fourth about 0.27 eV. Changing only the H chemical potential shifts both costs equally. At this temperature it cannot make the plotted three-vacancy structure the lowest of these three options.

## What the independent experiment resolves

Chiba et al. measured both an Fe absorption edge and powder diffraction on a different set of samples. We held this entire work out of the energy analysis. With the authors' olivine and spheniscidite references, linear interpolation puts the room-temperature parent powder (viv-SY) at 41.1% ferric iron. Its pattern was assigned to vivianite with a weak impurity. The powder precipitated at 60 °C (viv-S60) gives 51.8% ferric iron and has identified metavivianite peaks. The 70 °C heated sample gives 94.6%; the ferric reference defines 100%. S60 shows that the diffraction measurement could identify the intermediate in a mixed powder. [Chiba et al., Figures 1 and 3 and Table 2](https://doi.org/10.2465/jmps.200417)

The prospective experimental test required a powder without assigned metavivianite peaks to fall more than two percentage points inside the proposed one-third to two-thirds window. Using the paper's natural vivianite as the ferrous edge reference moves the parent to 34.0%; the rounding range is 32–36%. S60 stays inside at 46.0%. Thus the parent fails the reference-sensitivity check. Phase-specific Fe valence and a calibrated trace-phase detection limit are missing. The experiment leaves segregation at half oxidation unresolved.

## Limits and a falsifying measurement

The energy threshold applies to the particular vacancy configurations in the published cells, with both regions able to relax. Large coherent strain, interface energy, an untested proton arrangement or configurational entropy can change the ranking. A finite powder can also retain a state through slow transformation. The zero-interface comparison does not require the two chosen endpoints to be the globally stable pair. It predicts neither domain sizes nor a unique oxidation route.

A separate author check compared the change in the vivianite–metavivianite gap from one to six vacancies when switching gas references. Equations 2 and 3 give zero for this difference if switching gas changes only a common linear term. The graph gives 0.387 eV per cell. Its adverse pixel interval extends from −0.002 to 0.779 eV, so this check cannot establish an inconsistency. Native free-energy tables would resolve the discrepancy.

A direct computational test is to search larger half-oxidized cells with distinct proton arrangements and calculate their free energies at 298.15 K on the same reference. A decrease of about 0.24 eV per six Fe relative to the plotted three-vacancy state would bring a candidate to this particular mixture line. A physical test would pair spatially resolved Fe-valence measurements with diffraction from the same equilibrated grains, and compare their local composition spread with a homogeneous standard at matched counting precision.

## Reproduce

Use Poppler, Python 3 and a POSIX shell. Hashes pin both public PDFs. Inputs need about 2.7 MB. The analysis extracts one native raster and writes its readings to standard output.

```sh
sh files/acquire.sh ./input
sh files/run.sh ./input > replay.txt
diff -u files/central-rerun.txt replay.txt
```

The source notes give acquisition versions, grouping and preprocessing. The registration file preserves the original predictions and corrections. The self-check is an author check. Codex (GPT-6) performed this analysis and wrote the report for SCI pilot role material-1.
