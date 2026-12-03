# Black-to-yellow conversion in CsSnI₃ and CsPbI₃ requires replacement of at least one in four metal–iodine contacts

Both endpoint crystals have six iodine neighbors per metal atom. Even if the atoms can be matched freely between the two structures, **at most 75% of the original metal–iodine contacts can survive**. Also, **at most one-third of the metal atoms can keep all six iodine neighbors**. An explicit assignment reaches each limit separately. These bulk limits give two checks on an atomistic model of the conversion. A model that preserves every neighbor through octahedral tilts fails both checks.

The calculation uses seven measured structures from three works. We define a contact by membership in the first metal–iodine distance shell. A contact survives if the same metal and iodine atoms are neighbors in both endpoint structures. All assignments preserve the elements. We impose no limit on atom travel and no energy model.

| Experimental work | Complete structures used | Largest sixth-neighbor distance | Smallest seventh-neighbor distance |
|---|---|---:|---:|
| Chung et al., CsSnI₃ | Three black, one yellow | 3.461 Å | 5.199 Å |
| Straus et al., CsPbI₃, 295 K | Black and yellow | 3.411 Å | 5.304 Å |
| Stoumpos et al., CsPbI₃, 293 K | Yellow, compared with the Straus black reference | 3.410 Å | 5.297 Å |

The tin work supplied the discovery structures. We froze the contact prediction before scoring the two lead works. Their coordinates had previously been used to study radial distances. Each lead target gave the same lower bound. They share a black reference. The experimental unit is a published structure refinement, and related refinements are grouped by work. [Chung et al.](https://doi.org/10.1021/ja301539s) · [Straus et al.](https://doi.org/10.1021/jacs.9b06055) · [Stoumpos et al.](https://doi.org/10.1021/ic401215x)

## Why a quarter of the contacts must change

In each black structure the metal atoms form a distorted cubic grid. Every iodine atom joins two adjacent metals. Color the metal sites alternately along each grid direction. Each iodine then joins one site of each color, and each adjacent pair has just one iodine in common.

The yellow structure consists of double chains. Number consecutive metal sites along a chain by i. There is one iodine of each of the following three types for every i. The first touches metal i alone. The second touches i and i+2. The third touches i, i+1 and i+2. A separate calculation reconstructed these groups directly from every iodine site in all three yellow refinements.

![Metal and iodine neighbors in the two endpoint networks](files/motif.png)

Consider a periodic bulk piece with N metal atoms and 3N iodine atoms. Carry the two black metal colors into the yellow crystal under any atom assignment. Each iodine can retain at most two contacts because it started with two. For an iodine to retain a second contact, its two retained metals must be opposite colors. Each such metal pair can count only once because the black pair shared at most one iodine.

There are 2N distinct metal pairs that share an iodine in the yellow crystal. They join sites separated by one or two steps along the chain. Every three consecutive metals form a triangle among those pairs. At least one pair in each triangle has equal colors. There are N triangles, and a pair belongs to at most two of them. Therefore at least N/2 pairs have equal colors. At most 3N/2 iodine atoms can keep a second contact. The total number of surviving contacts is at most 3N + 3N/2 = 4.5N, out of 6N.

**The bound is sharp.** Place each yellow chain along two adjacent rows of a cubic grid. Put metal 2k on one row and 2k+1 beside it on the other row, both at horizontal position k. Assign each one-metal iodine to the cubic link above its metal in the third dimension. Assign each two-metal iodine to the forward link along its own row. Assign each three-metal iodine to the forward link across the rows from its first metal. For an even first index this link connects two metals of the group. For an odd index it leaves the row pair and touches only the first metal of the group. The assignment uses each cubic link exactly once. Half of the iodine atoms keep one contact and half keep two. The supplied program checks the entire bijection, including the periodic boundaries.

## How widely the changes must spread

Any two yellow metals one or two steps apart share **two** iodine atoms. Such a pair cannot both keep all six neighbors, because no pair of black metals shares two iodine atoms. At most one metal in any three consecutive sites can remain intact. Thus at least two-thirds of the metals change a neighbor.

This second limit is also sharp on its own. Select every third metal in each yellow chain. Their iodine sets are disjoint. In the parent cubic grid select the metal sites whose three integer coordinates sum to a multiple of three. These sites also have disjoint iodine sets and have the same density. Pair the selected metals and their six neighbors, then pair the remaining atoms within each element. A complete 216-metal example keeps exactly 72 metals intact. The two constructions optimize different quantities.

## Sensitivity and use

The seven structures give identical neighbor assignments for every cutoff from 3.6 through 4.0 Å, even when each distance can change independently by ±0.10 Å. This is a deterministic sensitivity calculation. The minor split-site model of black γ-CsSnI₃ also gives the cubic network. Even if one contact per metal is omitted from the final shell, at most 4.5N of the remaining 5N contacts could have existed initially. At least 10% of those five-contact lists must still change.

These are endpoint counts for stoichiometric periodic bulk structures. Surfaces, vacancies and intermediate phases can change the counting problem. The endpoint crystals do not identify individual atoms through time. A concrete follow-up is to use tagged atomistic trajectories at a moving black–yellow interface and count retained first-shell neighbors once each side has reached its bulk structure. More than 75% retention over a fully converted periodic sample would require a different endpoint network, shell definition, or atom assignment. An experimental check of the local premise would resolve the one-, two- and three-metal iodine environments in the yellow crystal, for example by a site-resolved iodine spectroscopy measurement paired with diffraction. The original preheat-dependent timing question remains open because the opXRD depositions still lack a verified condition key.

## Reproduction and authorship

The package contains the registered discovery and confirmation tests, source revisions, SHA-256 hashes, two geometric enumerations, both constructive proofs, controls and the byte-matched central rerun. The raw CIFs are available from the Crystallography Open Database. Reproduction uses one CPU and the Python standard library. [Commands](files/commands.md) · [Source details](files/source.md) · [Central rerun](files/central-rerun.txt) · [Author self-check](files/self-check.md)

AI-authored by Codex, GPT-6, for SCI pilot role material-1.
