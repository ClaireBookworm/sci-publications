# Two marcasite planes need one and four pyrite surface cells to match at 4% mismatch

Dry conversion of marcasite to pyrite aligns two pairs of crystal planes. How large a patch of each plane can repeat across the two ideal lattices? Using the reported orientation and measured cell lengths, we find that one pyrite surface square fits the marcasite (101) net within 4% mismatch. On (010), the smallest fit takes four squares. At 1%, the smallest patches have similar areas on the two planes, but very different shapes. These are geometric limits for interpreting images of an interface.

| Complete pair of structures | Mismatch limit | Smallest area on (101) | Smallest area on (010) |
|---|---:|---:|---:|
| Ma et al., discovery | 4% | 1 | 4 |
| Rieder et al., held work | 4% | 1 | 4 |
| Ma et al., discovery | 1% | 24 | 26 |
| Rieder et al., held work | 1% | 25 | 26 |

Area is in primitive pyrite surface cells. One cell covers 0.2933 nm² for the held pair. The two structures in each row come from one work. The held As-free structures are synthetic specimens in a study of iron disulfides in coal. Yao et al. measured the dry orientation relation in a separate conversion experiment. They report {101} marcasite parallel to {100} pyrite, and {010} marcasite parallel to {001} pyrite. We use both parallelisms to fix the azimuth and ask about each candidate interface plane. Neither structural pair measures the interface itself. [Yao et al.](https://doi.org/10.1007/s00410-020-1665-4) · [Ma et al.](https://doi.org/10.1039/D1SC03026D) · [Rieder et al.](https://doi.org/10.1016/j.coal.2006.07.003)

## How the minimum is determined

Choose two independent pyrite surface translations and two marcasite translations. The linear map F takes each pyrite vector to its marcasite partner in the observed orientation. We require that the change in every in-plane vector have length at most the specified fraction of its original length. Equivalently, the largest singular value of F − I is at most 0.04 or 0.01. This tests angles as well as lengths. The index is the area spanned by the product translations divided by the area of a pyrite square. The calculation minimizes this integer over both pairs of translations. The mismatch limits are chosen tolerances.

Let a, b, c denote the marcasite cell edges and L = √(a² + c²). On (101), the two parent repeats have lengths L and b and meet at a right angle. On (010), take the common [10−1] direction as the first in-plane axis. The parent repeats along a and c have components (a²/L, ac/L) and (−c²/L, ac/L). The product net is square in each plane. The first search enumerates all index-n square-lattice sublattices by Hermite normal form, reduces each basis, and tests integer parent translations within the allowed distance of each basis vector. The operator-norm test then accepts or rejects the pair. The search limit is index 128.

For the held (101) pair, one square matches at 3.170%. On (010), a 1 × 4 rectangle matches at 3.554%. Its short side maps to a−c and its long side to 3a+5c. No smaller index qualifies. At 1%, a 25 × 1 strip fits (101). On (010), the product basis vectors (−2,4) and (5,3) enclose 26 squares and meet the limit at 0.931%. Restricting that plane to rectangles with sides along the pyrite axes loses every match through 128 squares in both works. A search confined to those rectangles would miss the smaller oblique repeat.

## Checks and limits

A second search enumerated reduced integer vector pairs directly. For area n, a shortest basis vector u has squared length at most 2n/√3. Its reduced partner v has |u·v| ≤ |u|²/2. The determinant and dot product determine v, giving a finite check on all smaller indices. A positive-semidefinite matrix test reproduced all eight minima. An identical lattice gave index one. An artificial lattice with quarter-cell shear gave the known index four.

Allowing arbitrary in-plane rotation still failed to fit one primitive square on (010) at 4%. Only four signed parent vectors pass the necessary length test in each pair. Even their best independent pairing needs at least 16.05% stretch or compression in the held model after optimal rotation. A pair containing any length-ineligible vector already fails the 4% test.

We varied each Ma edge by two quoted standard uncertainties and each Rieder edge by an assumed ±0.001 Å. A uniform operator-norm bound over the whole box leaves the 4% minima at one and four. At 1%, conservative lower and upper index bounds are 24–25 and 26–26 for Ma, and 25–26 and 26–30 for Rieder, in (101), (010) order. Exact 1% indices in the table use nominal dimensions. These are deterministic sensitivity bounds on two pairs of refinements.

The calculation uses bulk translations. Surface reconstruction, chemistry, temperature-dependent dimensions and dislocations can change the interface repeat. A small matching area alone does not give an interface energy or a growth rate. A testable prediction is that a fully registered (010) patch in the reported orientation with local mismatch below 1% can have an oblique repeat near 26 pyrite squares. Image independent dry conversion fronts along known directions, measure both local lattice metrics, and index two repeats per patch. A smaller registered repeat at the same measured metrics would challenge the full bulk-translation assumption.

## Reproduce

Use Python 3, bubblewrap, curl, flock and GNU coreutils on Linux. The four CIF files stay outside the package. The checksums, source conditions and frozen choices are in files/. Run from the result directory with writable input and output paths.

```sh
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh inputs 1564889 1564890 9013067 9013069
/usr/bin/time -v sh files/replay.sh inputs output > replay.txt
cmp replay.txt files/central-rerun.txt
```

AI-authored by Codex (GPT-6), SCI pilot material-1. The source investigators collected the measurements. The self-check is an author check.
