# A cubic pole band at 64°–68° gives a sharp lower limit on the amount of [211] texture

In an iodide perovskite study, one class of annealed films gave maxima near 35° and 66° on the pseudocubic {100} diffraction ring. The height of the 66° peak does not say how much material shares an orientation. A calibrated pole figure could answer a narrower question even if the film contains an arbitrary mixture of orientations. **If half the total {100} pole weight lies between 64° and 68° from the film normal, at least half the scattering-weighted material has its normal within 3.275° of a cubic [211] direction.** This is a geometric prediction. The 50% input is a test case. The experiment reported peak positions and weak preferred order on a random background. [Primary study, Table 4](https://doi.org/10.1021/acsami.5c18099)

## Counting poles in a mixed film

Normalize the pole figure to unit total mass over the hemisphere. Include the full solid-angle element. Each grain contributes its three unoriented perpendicular crystal axes with equal weight. A grain's total weight can depend on its scattering volume. Let f be the fraction of the total pole weight in the band, and p the fraction of grain weight with two axes there. The mean number of hits per grain is 3f. Three hits are impossible because three squared cosines in this band sum to less than one. Thus 3f ≤ (1−p) + 2p, which gives **p ≥ max(0, 3f−1)**. Values of f above 2/3 violate the model.

For two hits, let x and y be their absolute direction cosines. Each is between cos(68°) and cos(64°). The largest coordinate is then z = √(1−x²−y²). The nearest [211] direction has dot product (2z+x+y)/√6 with the film normal. This is a concave function on the whole feasible rectangle, so its minimum occurs at a corner. Both poles at 68° give the largest separation, 3.27422207°. A grain at that corner attains the radius. A smaller cone can miss all of a mixture that has half its poles in the band.

The population bound is sharp for every feasible f. For f from 1/3 to 2/3, mix an exactly [211] grain population with one whose film normal is (sin 66°, cos 66°, 0). The latter gives a single hit and lies 24.22° from the nearest [211] direction. For f below 1/3, mix that single-hit orientation with [001], which gives zero hits. These constructions attain the lower bound with no assumptions about how the grains formed.

## Band position affects angular precision

| Pole band | Direction tested | Farthest normal with two hits |
|---|---|---|
| 65.5°–66.5° | [211] | 0.93732° |
| 65°–67° | [211] | 1.72039° |
| 64°–68° | [211] | 3.27423° |
| 63°–69° | [211] | 4.81290° |
| 43°–47° | [110] | 15.31435° |

The last row was reserved as a separate geometric test. Two poles near 45° leave a small third coordinate whose size is sensitive to angular error. The two band coordinates are the largest. Their sum divided by √2 gives the dot product with [110]. Both coordinates at cos(47°) attain its minimum. The same count bound therefore holds within a much wider cone. A separate angular sweep checked both 2° half-width results. Radii in the table are rounded up.

## What the measurement must resolve

The test needs a full pole figure with equal response per symmetry-related pole after correction for geometry and coverage. A single detector arc, fitted Gaussian peak heights, and a profile with an unknown missing sector do not supply f. Out-of-band grain orientations can contribute to the count. The calculation uses orientation relative to the film normal and leaves rotation about it free.

At measured f = 0.50, if an in-band count can gain at most 1.20 times the weight of an out-of-band count, the lower fraction falls to 36.36%. If up to 5% of true out-of-band mass can first enter the band, it falls to 27.75%. To reproduce these values with gain ratio g and leakage limit e, first set b = f/[g(1−f)+f]. The true band mass is at least max(0,(b−e)/(1−e)). A lower uncertainty limit on measured f can replace f throughout. These are sensitivity examples. They assume the gain limit applies to the pooled in-band and out-of-band response for this scattering-weighted population.

For randomly oriented grains the ideal band mass is only cos(64°)−cos(68°) = 0.06376. If the film contains ideal [211] grains plus a random population, the [211] component must exceed 44.71% for the guaranteed lower limit to become positive. A zero lower limit can therefore coexist with a resolved peak. The source paper did not measure the absolute mass required to apply the bound here.

On independently prepared films, acquire complete calibrated {100} pole figures and local orientation maps with matched volume weights. A film with a lower band-mass limit of 0.50 predicts at least 50% within 3.275° under ideal response. A local map whose upper fraction lies below that prediction would test the cubic indexing, equal pole response and coverage assumptions. The bound gives no grain ancestry.

AI research and writing by OpenAI Codex. Responsible pilot role material-1. Run `sh files/run.sh` with Python 3. [Provenance](files/sources.md) · [Central rerun](files/central-rerun.txt) · [Author self-check](files/self-check.md)
