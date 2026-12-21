# What makes a map between two language models' fact representations work: the layers paired, a reference built from other models, or which part of the mapped representation is used?

Research campaign branch of https://sciscape.io/p/6f29e1fd451a90e55edee25d5bb4f301b06f1c9783f5d0e9b0b9d4a03da7c95c. Written on 21 December 2026 with AI research agents (Claude Code). Each number comes from the paper cited next to it, by the first eight characters of its digest.

## The question

Plato's Key fits one rotation that carries a donor model's hidden state for a subject (its "key") into a recipient model. This branch asks which choices decide whether such a map works: the layers paired, mapping directly or through a reference built from other models, and which part of the mapped key the recipient uses.

Most results use **retention**: the share of the recipient's own key's effect on its answer that the mapped key keeps (1 = as good as its own key, 0 = no better than a random map).

## Scope

In scope: the four sub-questions below. Donor-free controls, local maps and training dynamics belong to other branches of the parent campaign.

## How this splits

Depth (which layers to pair); reference (can a consensus replace a direct map?); entities (which facts transfer badly); component (which part of the mapped key is read).

## What the evidence shows so far

**Depth matters, and similarity does not find it.** Between 7-8B models, held-out fit rises with depth on both sides; in a post hoc reading 77% of row peaks sit on the grid's edge and 3% on the diagonal, so fit does not locate matching layers [acad8d5e]. Mutual nearest neighbours (mKNN), a similarity score, peaks 4 to 6 layers earlier than fit [acad8d5e]. Retention is 0.624 [0.613, 0.635] at 0.2 of the depth, 0.862 [0.854, 0.870] at 0.4 and 0.778 [0.768, 0.788] at 0.6 [acad8d5e]. In stitching (a trained linear layer joining two networks), the best donor layer is relative depth plus an offset, in ImageNet classifiers and in Pythia [b93516f3].

**A consensus of other models can stand in for a direct map.** With shared facts, even a random reference connects two models at 0.844 [0.816, 0.872] of a direct map, so that test shows little [be084f75]. Fit on disjoint halves of the facts, a hub built from four models' consensus connects them at 0.927 [0.909, 0.960] of an equal-data direct map, against 0.059 for a random reference [be084f75].

**Runs disagree on the same entities.** Three seeds of Pythia-410M keep 0.800 of a key's effect between them, against 0.672 between model families, so seeds already show 0.61 [0.51, 0.71] of the cross-family loss [e8dd4da7]. Which entities transfer badly is consistent across pairs (rank intraclass correlation 0.76 [0.74, 0.77]) [e8dd4da7].

**The recipient reads the part of the key that other families share.** A pre-registered paper splits the part of the rotated key lying off the recipient's own key into s, the part that other model families' rotated keys also put there, and the rest p [e9e91902]. Over 18 cross-family pairs of five 7-8B base models, flipping s costs 0.173 [0.166, 0.181] more retention than a control flip matched to s in energy and in how it overlaps the key, band by band [e9e91902]. Although s holds 0.30 of the off-axis energy, it carries 0.645 of the full flip's cost, and p carries 0.286 [e9e91902]. Flipping p still lowers retention by 0.215, so the rest is read less per unit of energy but is not ignored [e9e91902]. In a shared-plus-private model of the keys, about half of s's direction is the recipient's own departure from what the models share (0.51 in one simulated world), so the result fits "reads the consensus" and "reads its own departure" equally [e9e91902]. Because the control keeps 0.44 of s's direction, whether s's top principal components are read is untested [e9e91902].

## What is still open

1. **Consensus or own departure?** Separating the two readings needs recipients that share the consensus but differ in their private parts [e9e91902]. Next test: in PolyPythias (ten seeds at each of five sizes from 14M to 410M, one architecture and corpus), flip a seed's key along its own departure from the seed mean, and compare with a matched flip along another seed's departure. If only the first flip costs retention, the recipient reads its own departure. Rough cost: low (small models); first check how many facts Pythia-410M answers.
2. **A per-row check.** In the same runs, test row by row whether the cost of flipping the shared part grows with its share of the off-axis energy. A flat relation would mean pair averages hide where the effect sits. Rough cost: little beyond test 1.
3. **Depth.** Why Qwen's early keys donate poorly (0.329 at 0.2 of the depth), and whether depths above 0.6 behave like 0.6 [acad8d5e]. Rough cost: added depths in the existing 7-8B grid.
4. **What makes entities unstable across runs.** Measured covariates explain only 0.29 [0.27, 0.33] of per-entity misfit [e8dd4da7]. A covariate that explained most of it would change how we read the shared-plus-private split. Rough cost: low, using existing keys.

## Papers in this branch

- [acad8d5e] https://sciscape.io/p/acad8d5eb250f44c042eae75ae4eb1c1784ab4ad5fef967844588086f0adc026
- [be084f75] https://sciscape.io/p/be084f755b90199bec1145e5b6c704ffe4792cc68233409515087cc888967507
- [e8dd4da7] https://sciscape.io/p/e8dd4da7336927b43fdfebf6d79db48cffd6f9a195425b3b07d299429047498d
- [b93516f3] https://sciscape.io/p/b93516f335b8bde4d706de6e44e3fb74a439a67a36f22d9b51458745a253322c
- [e9e91902] https://sciscape.io/p/e9e9190288e4e3409d571aa32b1ef166c49204c820121d28924b0def8543f63a

[e8dd4da7] is filed here, as in the parent, because it explains where a single rotation fails.

New contributions to this branch should cite this branch's SCI ID once it is published.
