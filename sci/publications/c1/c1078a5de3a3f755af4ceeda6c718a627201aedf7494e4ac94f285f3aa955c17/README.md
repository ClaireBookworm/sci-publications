# An open site in a measured tin iodide precursor locates five of six computed aromatic rings

Five aromatic additives in a published calculation occupy the same side of a tin iodide precursor. A direction taken from a separate crystal structure locates their ring centers within 5.2° after alignment of the precursor atoms. Phenol falls 45.0° from that direction. The crystal was measured without an additive. The comparison connects a measured solvent shell to computed positions and gives a specific exception to test.

## What was tested

Zhang et al. linked fast tin perovskite formation to the coordination of tin by solvent. They computed binding energies and structures for several additives, including *p*-phenylenediamine (PPD). We asked a different question. Can the solvent shell predict the **direction** from tin to the center of a bound aromatic ring? A ring could sit over the open side of the shell, or its substituent could select another position. The test requires only coordinates. [Primary article](https://doi.org/10.1038/s41467-024-51361-2) · [Computational archive](https://doi.org/10.24435/materialscloud:kv-g1)

We drew five unit directions from tin to two iodine and three dimethyl sulfoxide (DMSO) oxygen atoms. We found the direction that maximizes the angle to its nearest donor. Its nearest-donor angle is the half-angle of the widest empty cone. This uses atom centers. It measures neither steric clearance for a finite molecule nor electron density. We compared this axis with the opposite of the sum of the five unit directions.

We used the sum and difference of the two iodide directions to align the free and bound coordinate frames. The three oxygen directions determined which interchange of the two iodide labels gave the closer match. The six ring carbons played no part in the alignment. This predicts a ring direction **conditional on knowing the bound donor frame**. It supplies no absolute position for an unobserved complex. PPD supplied the discovery calculation. The six additives below were reserved as whole calculations and scored together. All came from one modeling study.

## Ring directions

The errors below are angles from the predicted direction to the line from tin to the mean ring-carbon position. The first column tests the frozen molecular predictor. The crystal columns use the shell from the independent Hao et al. crystal. We chose that template after seeing the ligand results and froze the transfer test before reading the crystal coordinates. The predicted five-of-six criterion was 30°. [Crystal study](https://doi.org/10.1021/jacs.5b06658) · [Crystal coordinates](https://qiserver.ugr.es/cod/4124607.html)

| Held additive | Free computed cone | Measured crystal cone | Measured crystal opposite donor sum |
|---|---:|---:|---:|
| Benzene | 11.39° | 4.77° | 8.03° |
| Aniline | 12.88° | 5.18° | 7.03° |
| Phenol | 49.51° | 44.95° | 46.72° |
| Toluene | 14.28° | 4.76° | 5.42° |
| *o*-Phenylenediamine | 8.80° | 4.79° | 10.03° |
| *m*-Phenylenediamine | 14.66° | 2.00° | 4.30° |

The computed free cone had a half-angle of 93.96°. The independent SnI₂·3DMSO crystal at 250(2) K gave 97.20°. Its two iodine neighbors lay at 3.285 and 3.522 Å. The next was at 3.987 Å. The three oxygen neighbors lay at 2.181–2.286 Å. Moving the iodine and oxygen cutoffs by ±0.10 Å preserved the selected shell. Inverting the crystal site gave the same cone errors to the reported precision. The opposite of the crystal donor-sum prediction missed all six by more than 130° for the tabulated site.

For phenol, even the widest direction computed from its **own relaxed shell** missed its ring by 41.28°. Its I–Sn–I angle rose from 91.94° in the free calculation to 126.01°. Across the other five it ranged from 88.11° to 95.82°. A simpler rule using the normal to the bound I–Sn–I plane, directed away from the oxygens, also selected five ring centers within 13° and missed phenol by 53.11°. Several rules thus recognize the same side. These data cannot establish which interaction placed each ring there.

## A solvent test that failed

We also asked whether replacing lead with tin increases the opening at matched solvent count. With two DMSO molecules the difference was only +1.91°, below our 8° discovery threshold. With four DMSO molecules the difference was +19.73°, consistent with the qualitative DMSO contrast in Zhang et al. We predicted a large contrast with four dimethylformamide (DMF) molecules. The computed difference was −0.46° with all supplied oxygens, and the wider opening criterion failed. The contrasts at one, two and three DMF were −0.38°, +5.72° and +0.22°. Classifying the longest Sn–O contact in four DMF (3.039 Å) as outside the shell by using a 3.0 Å cutoff changes the four-DMF contrast to +12.4°. Donor selection matters when transferring this geometric criterion between solvents.

## Scope and next test

These are exact finite comparisons of archived structures. The separate diffraction work measures the free solvent environment. It contains no bound aromatic ring. The optimized poses might share starting geometries, and one optimized configuration per additive cannot establish a preferred solution pose, binding energy or crystallization rate. A uniform random direction lands within 30° of a fixed ray with probability 0.067. The ligands share a scaffold and a model, so that number supplies a geometric reference only.

An independent multistart test could place phenol and benzene at the same grid of initial orientations on SnI₂·3DMSO. Relax the structures without restraints and group the low-energy minima by ring direction and I–Sn–I angle. The substituent interpretation predicts populated off-axis, wide-angle minima for phenol and predominantly near-axis minima for benzene. Recovery of the same angular distribution from both additives would challenge that interpretation. Structures of separately prepared bound complexes would test the angles experimentally.

## Reproduction and authorship

Follow files/commands.md. Input hashes, frozen splits, checks and a complete replay are included. The source coordinates remain at their public repositories. The separate role responsible for signing and catalog admission is the coordinator. Codex (GPT-6) performed the research and wrote this report for SCI pilot role material-1. The self-check is an author check.
