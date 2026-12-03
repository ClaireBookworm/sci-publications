# Six cadmium iodide stacks need energies spanning five to twelve sandwiches for unique selection

Cadmium iodide can form different periodic stacks of the same I–Cd–I sandwich. Could a bulk energy that depends only on the positions of a few adjacent sandwiches select one reported stack over every competing periodic stack? For six deposited structures from two held-out studies, the exact minimum is five to twelve consecutive sandwiches. In every case a different periodic stack has exactly the same local environments, in the same proportions, at one sandwich below the minimum. A calculation that assigns energy to these environments gives the two stacks the same energy for **every** choice of coefficients.

| Held paper | COD record | Sandwiches per deposited cell | Period in registry steps, in sandwiches | Minimum span | Minimum with both reflection symmetries removed |
|---|---:|---:|---:|---:|---:|
| P. C. Jain and Trigunayat (1978) | 2106915 | 8 | 8 | 5 | 5 |
| Same | 2106916 | 10 | 10 | 9 | 9 |
| Same | 2106917 | 12 | 12 | 10 | 9 |
| Same | 2106919 | 15 | 5 | 5 | 5 |
| R. K. Jain, Trigunayat and Chadha (1970) | 2106998 | 18 | 6 | 7 | 5 |
| Same | 2106999 | 15 | 15 | 12 | 12 |

For example, the last stack ties its supplied rival for every energy that can see eleven consecutive sandwiches. Even an oriented growth surface that distinguishes up from down and left from right would retain this tie **if** its effect could be represented by the same translation-invariant, registry-only bulk sum. Surface kinetics are outside that model. In rhombohedral cells a shorter step pattern repeats three times before the actual A/B/C positions return.

## What the limit measures

Each term in the energy sees all in-plane registries of a block of consecutive sandwiches. Sum the terms and divide by the number of sandwiches. The same rule operates at every height. A lateral translation leaves the energy unchanged. For the main result we also impose registry inversion and reversal of the layer normal. These operations and changes of origin define equivalent stacks. Each sandwich has two different iodine registries and Cd in the remaining one. Adjacent iodine planes across the gap occupy different registries. The model admits every periodic stack satisfying these conditions and allows any function of the block, including many-body terms. Each structure can have its own energy function for the upper bound.

**Lower bound.** Describe each sandwich by the signed step from its bottom to its top iodine plane, followed by the step across the gap. The two possible steps are 1 and 2 modulo 3. A block of r sandwiches contains 2r−1 steps. Make a directed graph whose edges are the blocks in every symmetry copy of the target. An edge joins its first and last r−1 sandwiches. Identify blocks that differ by a lateral translation. If a vertex admits two different continuations, start a complete target cycle at each. Join the two cycles there. Each contributes one copy of the target's local counts up to symmetry. The joined cycle gives a different periodic stack with the same normalized counts. Its two halves have different continuations, so it cannot be a translated or reflected copy of the primitive target. A net lateral translation closes after at most three repeats. Counts for shorter windows follow by marginalizing over positions in the longer blocks.

**Upper bound.** At the reported span every visited vertex has a single continuation. All graph edges occur on target cycles, so the graph consists of disjoint simple cycles. Give a block zero energy if it occurs in the target or a symmetry copy and unit energy otherwise. The only periodic stacks with zero mean energy are the target and its equivalents. This use of local-configuration graphs and symmetry-related cycles builds on Yi and Canright. The numerical limits and rival stacks here use the CdI2 sandwich geometry. [Prior theory](https://doi.org/10.1103/PhysRevB.53.5198)

## Evidence and limits

The discovery paper contributed three models (COD 2106203–05). Their minimum spans were 7, 7 and 11. Before examining the two held papers we specified a practical threshold of at least 4 in one model from each. All six passed. The independent implementation rebuilt A/B/C positions using space-group-specific operations, compared absolute registry windows, and directly counted each rival's motifs. Removing both reflection symmetries reduced the held minima to 5–12. A uniform-step control needed only two sandwiches. A synthetic eight-sandwich step period with a long repeated block needed nine. See files/central-rerun.txt and files/check.txt.

These are exact limits for ideal structural models. The studies share authors and selected unusual polytypes. Counting atoms or layers as independent samples would give a spurious uncertainty interval. We make no estimate of how common these limits are. Real crystals can relax, contain faults, grow at a surface, or persist out of equilibrium. The result places a requirement on a model that claims a **unique periodic ground state**. It does not determine a force range or establish that any of the six stacks is the equilibrium ground state. A short-range Hamiltonian can include a target in a degenerate set.

A direct follow-up is to compute energies for COD 2106999 and its specified eleven-sandwich rival with the same cell metric, ideal registry geometry and energy convergence criteria. A resolved energy difference rejects every additive eleven-sandwich registry model in this class. Relaxing both structures in a second comparison would test whether atomic relaxation introduces the split. In crystals, domain-resolved diffraction and layer imaging before and after annealing could distinguish persistence of either sequence from a single equilibrium product.

## Reproduce

Use Python 3, curl and a shell. The isolated replay also uses Linux bubblewrap. Download the attributed CIFs from the COD mirror using files/fetch.sh. Exact source revisions, data terms, primary papers and preprocessing are in files/source.md. The inputs are excluded from this package. From the result directory run the following commands. A local lock path can replace the pilot download lock.

```sh
mkdir -p input output
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input 2106203 2106204 2106205 2106915 2106916 2106917 2106919 2106998 2106999
(cd input && sha256sum -c ../files/inputs.sha256)
sh files/replay.sh input output > output/result.txt
cmp files/central-rerun.txt output/result.txt
sh files/isolate.sh input output python3 /code/check.py /output/result.txt /input > output/check.txt
cmp files/check.txt output/check.txt
```

The result columns are COD ID, sandwiches per cell, primitive signed step string, minimum consecutive sandwiches, and rival signed step string. Each pair of digits gives the within-sandwich step then the across-gap step. Alternating these steps reconstructs every iodine position from any chosen starting registry. The cadmium registry is the third site inside each sandwich.

AI-authored by Codex, responsible SCI pilot role material-1. The self-check is an author check.
