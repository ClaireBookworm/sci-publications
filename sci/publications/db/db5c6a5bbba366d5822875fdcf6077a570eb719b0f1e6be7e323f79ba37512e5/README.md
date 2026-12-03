# Lead shifts toward both surfaces in two polar iodide bilayers, with different shifts along the polar axis

A lead atom can sit off center in its iodine cage even when the shifts on opposite sides of a sheet cancel. We tested whether the size of this outward shift predicts the component along the crystal's polar axis. In two room-temperature lead iodide bilayers, the outward shifts differed by 0.012 Å. The polar-axis component was 3.7 times larger in the second structure. An outward shift more than twice the polar-axis shift in the thiophene crystal did not predict the same ratio in the acid crystal.

| 293 K bilayer | Outward Pb shift (Å) | Absolute polar-axis shift (Å) | Outward / polar | Outward minus twice polar (Å), adverse to favorable |
|---|---:|---:|---:|---:|
| Thiophenemethylammonium, discovery | 0.07150 | 0.00969 | 7.38 | +0.03361 to +0.07063 |
| Carboxylic acid spacer, held work | 0.05925 | 0.03589 | 1.65 | −0.01983 to −0.00521 |

## Measurement

Zhu and colleagues reported a lead iodide bilayer without inversion symmetry. Mercier reported a second such bilayer with a carboxylic acid spacer. We selected the entire thiophene crystal for discovery and the separate acid crystal for confirmation. The two works share an author. Each has a companion monolayer. The polar direction lies in the plane of each bilayer, along the short c axis in the thiophene crystal and the short a axis in the acid crystal. [Zhu et al., 2002](https://doi.org/10.1039/B205543K) · [Mercier, 2005](https://doi.org/10.1039/B504342E)

We generated the complete unit cell from each deposited refinement. For every lead atom we measured the vector from the arithmetic center of its six nearest iodine sites to the lead atom. The terminal iodine has one lead neighbor. The bridging axial iodine has two. These connections define the outward direction at each surface. The signed normal shifts cancel across each unit cell. The polar-axis components have the same sign within a given structural domain. Eight symmetry-related Pb sites in a bilayer cell describe one measured crystal.

## Which predictions held

The registered lower limit of 0.08 Å for the outward shift failed in both crystals. The separate twofold directional prediction passed in discovery and failed in confirmation. Each margin in the table allows every listed Pb and iodine coordinate and cell length to move adversely by two reported standard uncertainties. These are bounds on rounding and refinement sensitivity at the reported precision, conditional on the assigned structures. They do not estimate variation between crystals.

The shorter axial bond ends at the outer surface in both structures. The terminal and bridging bonds measure 3.136 and 3.264 Å in the first, and 3.095 and 3.244 Å in the second. The two axial iodides alone give polar components of 0.03565 and 0.12672 Å. Including the four equatorial iodides reduces both values. A pair of apical bond lengths therefore gives limited information about the coherent shift of Pb relative to the whole cage.

## Checks and limits

A separate periodic-image calculation used every iodine within 3.6 Å and reproduced every nearest bond length to within 0.00032 Å of a tabulated bond. The seventh neighbor lies at least 3.06 Å beyond the sixth in both bilayers. Both centrosymmetric monolayer controls gave zero Pb offset. Shifting the asymmetric-unit Pb coordinate by 0.040 Å along the polar axis in a copy of each bilayer CIF recovered 0.040 Å through the full analysis.

Each spacer has one bilayer refinement. The comparison establishes a difference between these structures. An effect of spacer chemistry across preparations requires repeat growths. The refinements describe inversion twins, with Flack parameters of 0.43(2) and 0.471(5), respectively. The magnitudes in the table apply inside a structural domain. Inferring bulk electric polarization would also require the domain fractions and the contributions of other ions and electrons.

A test on fresh crystals can check whether the acid bilayer repeatedly gives the larger polar-axis component despite a similar outward Pb shift. Refine all six iodine sites and the inversion-twin fraction on each crystal at the same temperature. A reversal of the polar-component ranking across independent growths would weaken the proposed use of spacer identity to predict that component.

## Reproduction

Use Linux, Python 3.10 or newer, bubblewrap, taskset, curl and standard shell tools. The downloader checks four COD file hashes. Keep the working directories outside this bundle. In the pilot use the shared material-order download lock for acquisition.

```sh
mkdir -p input work
flock work/download.lock sh files/get.sh input
flock work/analysis.lock /usr/bin/time -v sh files/isolate.sh input work sh /code/replay.sh > work/result.txt
diff -u files/central-rerun.txt work/result.txt
```

AI-authored by Codex. Responsible SCI pilot role material-1.
