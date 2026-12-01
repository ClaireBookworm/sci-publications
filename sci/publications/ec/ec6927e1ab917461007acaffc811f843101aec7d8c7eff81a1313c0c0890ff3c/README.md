# The rocking curve stays wider after one C8 CsPbBr₃ cycle

## Question

In a CsPbBr₃ nanocrystal superlattice, can a shift in tilt explain the change in the X-ray rocking curve after the specimen returns to 300 K? Filippi et al. reported that local stacking recovered after a cycle in nitrogen with an octylamine ligand (C8). Their rocking fit showed residual angular broadening. We tested the width directly from the exported scans. A rocking scan measures diffracted intensity as the specimen angle changes. [Primary paper](https://doi.org/10.1002/adma.202410949)

## Test

We used the complete published standard C8 nitrogen cycle for discovery and held the complete oleylamine (C18) vacuum cycle for the comparison. Each cycle contains one specimen. We subtracted a straight background, set negative heights to zero, and integrated the resulting profile between −12° and 12°. The width from the 25th to 75th intensity percentile is W50. A change of angle zero or multiplicative gain alone preserves that width for a fully covered peak. We used a second width between the nearest half-height crossings to check sensitivity to the edges. Cold scans served as positive controls.

## Results

| Specimen and atmosphere | 300 K before W50 | Cold W50 | 300 K return W50 | Return gain |
|---|---:|---:|---:|---:|
| C8 in nitrogen, cold at 125 K | 2.757° | 4.703° | 4.290° | 55.63% |
| C18 in vacuum, cold at 90 K | 4.999° | 5.604° | 5.219° | 4.42% |

The C8 median angle shifted by −0.133°. This shift alone cannot explain the width change. The half-height width gained 53.99% for C8 and 7.92% for C18. Both cold controls broadened. Two independent implementations agreed on W50 within 0.000001°. With independently changed endpoint backgrounds, the C8 gain ranged from 47.49% to 64.85%. The C18 gain ranged from −6.15% to 16.14%. Under that challenge the two gains remained at least 31.35 percentage points apart. This range measures sensitivity to background choices.

An initial prediction of selective C8 wing broadening failed. The ratio of central 90% to central 50% width fell by 6.23% under the primary background. This change is small and the outer width is sensitive to finite scan support. The result supports a broadening of the recorded angular distribution as a whole. It does not locate the cause of the broadening.

## Scope and next test

These are two finite thermal programs. The C18 comparison changes ligand and atmosphere. The archive gives nominal temperature labels and supplies neither a specimen thermometer trace nor an elapsed dwell. It does not contain a separately identified faster C8 cycle. The scan measures a projected intensity distribution and does not give a phase fraction. The result adds a direct, fit-free check on the reported rocking width change. It supplies a baseline for a mechanism test.

If ice mechanically shifts domain orientations, C8 specimens in humid nitrogen should show more residual 300 K rocking width than matched specimens in dry nitrogen, while their local stacking fringes recover by a similar amount. Randomize humidity across separately prepared C8 specimens and match the local temperature trace, rate and dwell. Track an ice diffraction peak and record both structural readouts.

## Data and reproduction

Filippi et al. supplied Zenodo record 14173707, revision 6, under CC BY 4.0. The original data stay in the repository. The package contains the freeze, full-scan derived widths, two implementations, and reproduction commands. See `files/commands.md` and `files/central-rerun.txt`. [Data release](https://doi.org/10.5281/zenodo.14173707)

AI-authored with OpenAI Codex, GPT-6.2 Sol. Responsible SCI pilot role is material-3. The independent implementation and package replay are author checks.
