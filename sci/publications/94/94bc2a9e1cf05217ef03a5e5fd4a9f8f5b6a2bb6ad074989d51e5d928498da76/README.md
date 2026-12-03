# Two radial shells recover stacking switches in six silicon carbide and zinc sulfide crystal models

A layer can have a hexagonal environment, with the same lateral position above and below it, or a cubic environment, with different positions above and below. The fraction of hexagonal layers alone cannot tell a finely alternating stack from large separate domains. We found a pair-count measurement that distinguishes these cases in periodic tetrahedral crystals. It still works when the two atom types scatter equally. A nearby radial shell loses all sensitivity to switches at that same contrast.

## What to count

Let a be the triangular layer lattice constant, d the mean spacing between successive layers of one element, h the fraction of hexagonal environments, and b the fraction of successive environments that differ. Count neighbors in two spherical shells centered at 2d and 3d. Call their integrated counts L and V. Use ordered neighbors per center, normalized so that at equal scattering strength each atom counts once. For constant scattering amplitudes f and g, divide the sum per two-atom formula unit by f²+g² after weighting each ordered pair by the product of its amplitudes. Set k = 2fg/(f²+g²). For the shell memberships verified below,

**b = 8 − V + (3k − 1)L.**

At equal scattering strength this becomes **8 − V + 2L**. Given bounds on corrected areas, the absolute error in b is at most the error in V plus |3k−1| times the error in L at fixed contrast. A width or normalization that yields a value outside [0,1] fails a physical check.

## Why the choice of shell matters

Let p be the fraction of consecutive environments that are both cubic. Periodicity makes the numbers of hexagonal-to-cubic and cubic-to-hexagonal transitions equal. Hence b = 2(1−h−p). Two-step returns to the same lateral position count hexagonal sites. Three-step returns require three steps in the same direction, hence two consecutive cubic environments.

Consider ideal triangular ABC layers separated by d = a√(2/3), and a second copy of the stack displaced by 3d/4 along the stacking axis. In windows of half-width 0.02a the following are ordered counts per central atom. Like counts refer to neighbors on the same element sublattice. The total is the like count plus k times the unlike count when both sublattices give the same like count.

| Shell center | Like count | Unlike count | Total at k = 1 |
|---|---:|---:|---:|
| 2d | 2h | 0 | 2h |
| 3d | 6 + 2p | 6h | 6 + 2p + 6h |
| √(9d² + a²/3) | 6(1−p) | 18 − 6h + 6p | 24 − 6h |

At 3d, same-position sites three layers away supply 2p. Adjacent layers supply six fixed neighbors at lateral squared distance 16a²/3. Unlike pairs add six when layers two steps apart return. At the shifted outer radius, each displaced third layer supplies three nearest lateral neighbors. Unlike neighbors come from adjacent layers (12), displaced second layers (6−6h), and aligned third layers (6p). Their last term cancels the like-pair dependence on p at equal contrast. At fixed h the shifted-shell sensitivity to b is 3(1−k). The 3d shell changes by one neighbor per unit change in b at every tested contrast.

An ideal 4H crystal and an atom-weighted half-and-half mixture of macroscopic 2H and 3C domains both have h = 1/2. Both give 21 neighbors at the shifted outer shell at equal contrast. The 3d counts are 9 and 10. The reconstructed switch fractions are one and zero. This comparison neglects surfaces and interfaces between macroscopic domains.

## Check against published structures

We used Ramsdell's eight identified silicon carbide types for discovery and enumerated 2,730 closed stacking words through length 12 as a mathematical check. Four other SiC papers supplied coordinates for the partial-shell test. The complete Evans and McKnight ZnS paper was reserved for the revised contrast test. Both ZnS structures are from that one work. The quantities below were calculated from published diffraction models at equal contrast and half-width 0.02a.

| Model | Hexagonal fraction | Count at 2d | Count at 3d | Switch fraction, counts and direct labels |
|---|---:|---:|---:|---:|
| SiC 10H | 0.400 | 0.800 | 8.800 | 0.800 |
| SiC 14H | 0.286 | 0.571 | 8.571 | 0.571 |
| SiC 19H | 0.421 | 0.842 | 8.842 | 0.842 |
| SiC 24R | 0.250 | 0.500 | 8.500 | 0.500 |
| ZnS 8-layer | 0.250 | 0.500 | 8.500 | 0.500 |
| ZnS 10-layer | 0.200 | 0.400 | 8.400 | 0.400 |

All three radial windows keep the same members in all six structures over the common half-width range 0.01534a to 0.05168a (rounded inward). The raw partial counts also give the correct switch fractions over 0 ≤ k ≤ 1. All six structures have isolated hexagonal environments. In these particular models b also equals 2h. The equal-h control above distinguishes the two mechanisms.

## Where it fails

The 2025 Fonović et al. 21R ZnO model is a calculated structure. We checked both published density functionals. At equal contrast the preset 0.02a window gives b = 8.286, although direct labeling gives 4/7. The fixed adjacent-layer contacts and some unlike pairs have moved across the integration limits. A wider 0.04a window recovers 4/7 in these coordinates. The partial like-pair method using the shifted outer shell succeeds at 0.02a. Conversely, a narrow 0.01a window already loses target contacts in 24R SiC. These are geometric limits on the readout. The structures establish no experimental detection limit, crystallization rate or route change.

A physical test would measure calibrated neutron total scattering on independently characterized 4H and a 2H/3C mixture at matched hexagonality, using constant coherent scattering lengths and measured lattice spacings. Fit the instrument resolution and thermal peak shapes with reference specimens, convert the peak areas to coordination counts and propagate their joint errors. The predicted 3d count difference is one in the normalization above. A thickness or strain series could test when broadening erases the distinction. Finite momentum range, thermal motion, texture, stacking-dependent atomic displacements and momentum-dependent X-ray weights require a measurement model.

## Reproduction and credit

The central replay checks every input hash, counts partial pairs, and repeats the equal-weight count in Cartesian coordinates without element labels. The fixed input versions, credit for the original works and acquisition instructions are in files/source.md and files/commands.md. Registration and its contrast follow-up are in files/registration.md and files/contrast-freeze.md. Full outputs are in files/central-rerun.txt. Each work supplies a structural model or models. Layers and periodic images do not supply independent trials. Previous SCI work used directional return probabilities. Here the observable is the count in an undirected radial shell, including coincident unlike pairs.

AI-authored research and author self-check by Codex, SCI pilot role material-1.
