# A flat coherent interface requires basal strain in the reported SrCo₂As₂ pressure series

**Question.** Can the two fitted lattices at 7 K join in a flat interface while
preserving all tangent lengths? The test assumes the usual lattice
correspondence, which maps basal axes to basal axes and the c axis to the c
axis before arbitrary rigid rotations. A coherent interface keeps matching
lattice lines joined across the boundary.

**Result.** At ten reported pressure labels from 7.14 to 18.22 GPa the
collapsed phase has a basal lattice length 2.01–2.39% larger than the
tetragonal parent. The smallest lower bound is 0.554% at about 17.53 GPa
when each fitted coordinate can move by up to twice its displayed error bar
half width. Under this allowance, when
both phases have the same strain budget, the common budget must be at least
0.276% at the weakest pair. Across the ten pressure labels the corresponding
lower limits range from 0.276% to 0.461%. All ten allow equal basal lengths
when each allowance increases to four half widths.

**Calculation.** Let the ratio of the two fitted basal lengths be (r=a_{cT}/a_T).
Every plane has a line in common with the basal plane. The ratio of lengths
of that line in the two phases is (r), and a rigid rotation preserves both
lengths. If each phase can change any vector length by a fraction of at most
(e), the two lengths can coincide only if (r(1-e)le 1+e). Thus for
(r>1) the common budget must be at least ((r-1)/(r+1)). This is a sharp
plane-matching bound within the model. Apply equal and opposite relative
changes to both basal axes, then join the crystals along the basal plane.
Their c lengths may differ because that direction is normal to the plane.
The strain budget is relative to the fitted bulk metrics. The bound does
not require an elastic modulus.

| Reading of Figure 2 | Minimum basal expansion | Minimum equal budget |
| --- | ---: | ---: |
| Vector marker centers | 2.013% | 0.996% |
| Twice the displayed half widths | 0.554% | 0.276% |
| Raster check of eight resolvable pairs, twice the half widths | 0.561% | 0.280% |

**Scope.** The pressure labels are from the published plot. The pressure
series includes several loadings without a public marking crosswalk.
The bound describes the ten plotted pairs. It cannot identify an interface
in the specimen or bound local pressure, pre-existing stress, or alternate
lattice correspondences. The article reported an aggregate basal-axis
increase of 2.1(3)%. This study derives the minimum plane-accommodation
requirement for the individual fitted pairs. With an assumed upper
log-slope of 0.0017/GPa per phase, a differential pressure error of
0.319 GPa can reduce the weakest guarded contrast to 0.5% in the most
favorable direction. That slope is a sensitivity input from the
single-phase fits, and is unverified in the coexistence region. The
CaFe₂As₂ discovery and SrCo₂P₂ support series have one lattice fit per
pressure and therefore supply no matched two-phase contrast.

**Physical test.** In independently loaded crystals, measure the local
pressure and both phase metrics across a boundary at fixed temperature.
Use reciprocal pressure approaches with equal holds. A flat boundary
with the assumed correspondence should show enough local basal strain
to make the two spacings coincide, or show a discontinuity such as
misfit dislocations. Simultaneous local diffraction and interface imaging
could distinguish these mechanisms.

**Reproduce.** Run `files/replay.sh /tmp/srco2as2-replay` with Python 3,
Poppler and curl. It checks the public preprint hash, reads the two
plots, and checks the geometry and independent raster. See
[registration](files/registration.md), [sources](files/sources.md),
[author self-check](files/self-check.md) and [rerun](files/central-rerun.txt).

AI authoring and analysis by Codex. Responsible SCI pilot role material-3.
