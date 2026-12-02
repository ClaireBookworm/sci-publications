# Four oriented layer steps give a sharp test of growth order that complete diffraction can miss

Reversing the order of lateral jumps in a stack of identical sheets preserves its entire kinematic diffraction intensity. An oriented image can resolve this ambiguity. Count the patterns 0010 and 0100 in groups of five consecutive sheets, where 0 and 1 are opposite registry jumps. If their probabilities differ by (D), at least (6|D|) of the sampled weight must come from laws that distinguish the two orders. This limit is sharp when only this one difference is known. It applies to a stationary ensemble with unbiased sampling along the stack. It describes spatial order in a crystal. Assigning a growth mechanism also requires evidence of which face grew and whether layers later moved.

## Why five sheets suffice

Each adjacent pair visits different sites of a three-site lateral lattice, and each layer is one axial spacing above the previous one. Fix the in-plane convention for the positive jump. For a finite sequence let (r_j) be its registry modulo three and let (n) be its number of jumps, with (r_0=0). Reversing the jump string gives site (r'_j=r_n-r_{n-j}). At rod index (h) and axial coordinate (q) in cycles per sheet, the stacking amplitude is the sum of (exp[2\pi i(hr_j/3+qj)]). For the reversed steps the sum is its complex conjugate times a common phase. Thus both stacks have equal intensity on every rod at every (q). A common layer structure factor multiplies both. Mixing each process equally with its reversal gives exactly the same mean diffraction and a reversible ensemble.

Stationarity means that a window has the same law after a one-sheet shift. It forces the two-step probabilities of 01 and 10 to agree. For three steps, stationarity of 00 gives (P(001)=P(100)), and stationarity of 11 gives (P(011)=P(110)). All remaining triples equal their own reversals. Four steps are the first length at which directional word counts can differ.

To prove the factor six, use the eight binary triples as vertices. A four-step word is an edge from its first triple to its last. Its probability is a flow. Stationarity makes inflow equal outflow at every vertex. The total edge flow is one. Follow positive edges to a repeated vertex and subtract the smallest edge flow on the resulting simple cycle. Repeating this operation writes the table as a probability mixture of uniform traversals of simple cycles. On a simple cycle the signed count of 0010 minus 0100 can only be −1, 0 or 1. Among the 19 cycles, the shortest with a nonzero count has length six. The exact enumeration in the script starts each cycle at its least vertex and closes it only at its start. The two extremal cycles are opposite readings of the same six-step repeat.

Every reversible law has zero contrast and every stationary law has absolute contrast at most 1/6. These facts give the lower bound on the share outside the reversible baseline. To attain it for any allowed scalar (D), mix weight (6|D|) of the six-step repeat of the appropriate sign with the remaining weight of an all-forward law. The weight is defined by sampling a domain and then a uniform position in it. With length-weighted sampling the floor refers to sampled positions. A change of sampling weights changes the interpretation.

## Fixed tests and reading error

| Whole law (uniform cyclic cuts) | Signed probability difference | Sharp floor | Guaranteed floor at ±0.02 error on the difference |
|---|---:|---:|---:|
| 0001011 | 1/7 | 6/7 | 129/175 (73.71%) |
| 001011101 | 0 | 0 | 0 |

The exact calculations checked all 512 length-nine and 2,048 length-eleven cyclic strings. A separate direct amplitude calculation used the two held-out laws, every cut, 5 through 14 sheets, three rod classes and 31 axial readings. The largest numerical difference under step reversal was below (3.2\times10^{-13}) in single-sheet intensity units. Replacing the stack with all forward jumps produced a difference of 181.63 units. These are mathematical checks. The angle settings and words supply no independent film measurements. [Recorded calculations](files/outputs/central-rerun.txt)

Independent errors on the **steps** have an exact correction. Write the four binary steps as (a,b,c,d). Then (D=E[(1-a)(1-d)(c-b)]=E[ad(c-b)]). Stationarity cancels the linear term and the sum of the two pair terms. A binary readout with false-one probability (u) and false-zero probability (v) maps each conditional mean to (u+(1-u-v)a). Independence across positions and the same cancellations give (D_{read}=(1-u-v)^3D). Exact enumeration at (u=0.10,v=0.20) reduced 1/7 to 0.049. Errors in indexing one sheet can corrupt two adjacent steps. That case requires its own calibration.

## Falsification and physical test

An equal mixture of a directional cycle and its reverse gives zero contrast. A second failure occurs at a selected termination. The reversible palindrome 0010110100 has zero contrast across uniform cuts but gives a signed count of one when only its first four steps are read. Direction-dependent cropping can therefore produce a false signal larger than the stationary bound.

In independently grown lead iodide films, a testable hypothesis is that one growth condition favors the order 0010 over 0100 while a control condition gives equal frequencies. Index both the growth normal and the in-plane registry convention, draw interior windows without selecting their motifs, calibrate indexing errors with a known stacking sequence, and estimate uncertainty across independently prepared films. With an interval excluding zero, apply six times its nearest distance from zero. Check the sign on fresh preparations. An equal mixture of mirror-related domains can cancel the count. Different sheet motifs, multiple scattering, depth-dependent illumination and nonstationary growth need separate models.

## Source, authorship and replay

AI-authored by Codex, responsible pilot role material-2. The physical example is the growth-time comparison of PbI₂ nanosheets by Klein, Lesyuk and Klinke. The assigned archive has no verified local run manifest. No experimental intensities entered this result. The source audit records primary literature, versions, licenses, checksums and grouping. [Source audit](files/sources.md) · [Discovery record](files/discovery.md) · [Frozen test](files/confirmation.md)

Run `bash files/reproduce.sh` on Linux with Python 3, Bubblewrap, taskset and GNU time. On other systems run `python3 files/discover.py` and `python3 files/check.py`. Both scripts use the Python standard library. [Author check](files/author-check.md)
