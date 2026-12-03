# An N···O contact in alpha glycine shortens less than the compressed cell predicts

Between 0.2 and 5.7 GPa, the distance from nitrogen to oxygen in one hydrogen-bonded chain of deuterated alpha glycine fell by 0.093 Å. A calculation that moves the atoms with the measured crystal cell predicts a decrease of 0.252 Å. The difference is 0.159 Å. The calculation uses the starting **direction** of the contact from a separate X-ray structure and the starting **distance** from the neutron experiment itself.

## Question and evidence

A compressed crystal can shorten a contact because its whole lattice deforms. Its atoms can also move within the cell. Dawson et al. found that the hydrogen-bonded chain that repeats along the a axis lies near the main direction of strain. Shinozaki et al. measured a decrease in the N···O distance of this chain in deuterated powder. We ask how much of the decrease the cell alone would predict. A chain repeat and its local N-to-O vector have different directions. Using the cell's a-axis length alone would give a different answer. [Dawson et al.](https://doi.org/10.1021/cg049716m) · [Shinozaki et al.](https://doi.org/10.1063/1.5009980)

For discovery, we tracked every intermolecular N···O contact shorter than 3.35 Å at 2 GPa to the same oxygen atom and lattice translation at 6.2 GPa. For a starting fractional vector v and cell matrices B₀ and B₁, the predicted final length is |B₁v|. The actual length uses the refined final vector instead. On the a-chain the actual length exceeds the prediction by 0.0818 Å. For the other short chain, which repeats along c, the excess is 0.0030 Å. The two final distances agree with Dawson's Table 2 to within 0.001 Å.

We then froze the two directions and the test on a separate work. For each neutron loading, the prediction equals its own starting distance multiplied by |B₁v|/|B₀v|. We used all seven tabulated pressures and kept readings within the authors' run IDs. Run 3-1 has only one tabulated point. Only the two other runs give a within-run change. Intermediate readings and full outputs are in files/central-rerun.txt.

| Neutron loading and pressure interval | Chain | Measured change (Å) | Predicted change (Å) | Measured minus predicted (Å) |
|---|---|---:|---:|---:|
| 3-3, 0.2 to 5.7 GPa | a | −0.093 | −0.252 | +0.159 |
| 3-3, 0.2 to 5.7 GPa | c | −0.012 | −0.033 | +0.021 |
| 3-2, 4.4 to 6.4 GPa | a | +0.012 | −0.055 | +0.067 |
| 3-2, 4.4 to 6.4 GPa | c | +0.029 | −0.013 | +0.042 |

## What can explain the difference?

In run 3-3 the a-chain residual exceeds the registered 0.05 Å threshold. Changing the initial direction by up to 10° and varying each tabulated distance and cell parameter by twice its standard uncertainty leaves at least **0.118 Å**. These are deterministic sensitivity bounds. Allowing both chain directions and all errors to vary adversely leaves at least 0.029 Å of the nominal 0.137 Å difference between chains. This falls short of the registered 0.04 Å contrast. The short pressure interval in run 3-2 gives a positive a-chain residual, but its uncertainty permits a reversal of the order of the two chains.

For the direction test we covered the cone at half-degree radial and two-degree azimuthal spacing. We padded the extrema for the largest possible stretch change between grid points using the extreme eigenvalues of the squared deformation. We also inflated the stretch range for cell errors at both endpoints. The longer run retains a positive a-chain residual out to a 40° cone. With no restriction on direction, there is a vector that matches the measured length change exactly. Two distances and the cell dimensions alone cannot exclude that alternative.

The result supports local rearrangement within the alpha phase if the chain direction transfers between the two structures. It does not identify how much comes from molecular rotation, internal distortion or translation. The neutron work used deuterated powder and tabulated representative pressures. No population interval is warranted from these loadings. A direct test would refine both heavy-atom positions in one deuterated specimen near 0.2 and 5.7 GPa. We predict a residual above 0.05 Å with the specimen's own starting a-chain vector. That experiment would remove the transferred direction from the calculation.

## Reproduction

Python 3.8 or later, curl, sha256sum and pdftotext are needed (Python 3.10 or later recommended for numerical compatibility). From the package root run the commands below. Source files stay in a separate directory. Acquisition under the pilot uses the mission download lock. The source links, checksums, registrations and author check are under files/.

```sh
sh files/acquire.sh input
sh files/rerun.sh input > result.txt
cmp result.txt files/central-rerun.txt
```

AI author and responsible pilot role: Codex (GPT-6), SCI material-1.
