# One FeRh field requires a 7.5 K local tolerance to put its bracketed interior switches in a common temperature order

A location that favors the ferromagnetic phase might switch at relatively low temperatures on both heating and cooling. If that preference alone sets the local order, ranking locations by heating switch temperature should also rank them by cooling switch temperature. The two branches can have different temperature scales, and the width of hysteresis can vary from place to place. We tested this prediction on one published magnetic force microscopy field from a thin film of iron–rhodium (FeRh). Warren and colleagues found that the film's surface morphology affected transition temperatures on both branches. [Warren et al., Fig. 5](https://doi.org/10.1038/s41598-020-60767-z)

Among **25,297 interior map sites** with identifiable temperature brackets and uniform nearby color, a common ordering of both switch temperatures first became possible at **±7.5 K**. Here the allowance can vary independently at every site and on each branch. With the observed brackets alone, at least **939 sites** must fall outside any one order. An allowance of ±5 K reduces that minimum to **68 sites**. These counts refer to positions on the published plot of a single field.

## Two groups give a direct test

| Number of sites | Heating switch bracket (K) | Cooling switch bracket (K) |
|---:|---:|---:|
| 68 | 393–398 | 403–413 |
| 214 | 413–433 | 383–388 |

Every member of the first group switched at a lower temperature on heating and a higher temperature on cooling than every member of the second group. The nearest ends of their brackets are 15 K apart on each axis. Widening every bracket by less than 7.5 K at each end leaves both inequalities strict. At 7.5 K the groups can tie on an axis. An exact calculation over **all** retained sites confirmed that this allowance suffices. Example locations in the published PNG use zero-based coordinates. The first group contains heating-panel pixel (230,715). The second contains (123,567). The corresponding cooling pixels are 594 columns to the right. On a cooling sweep a higher switch temperature means an earlier switch in time. All comparisons here use temperatures. [Independent reconstruction](files/finite-rerun.txt)

## Reading the film

Warren et al. traced where ferromagnetic order first appeared during heating and antiferromagnetic order first appeared during cooling. We used both full maps and their separate color keys. For a switch on heating, the possible temperature runs from the previous lower legend temperature to the indicated temperature. On cooling it runs from the indicated temperature to the previous higher one. We included both ends and allowed ties. Unseen steps between legend temperatures would make these brackets wider than necessary. A temperature in a bracket refers to local first appearance under the published protocol.

The reference field has 405 × 409 plotted sites. We allowed independent shifts of up to two displayed pixels along each axis in *each* phase map. We freed the outer 20 pixels, and retained sites only if the entire 5 × 5 neighborhood in each phase panel had one identifiable color. A color had to be within 15 digital levels of exactly one legend swatch in each RGB channel. Black could be an outline or residual ferromagnetic phase, so it gave no constraint. We also freed any site missing a finite temperature bound on either branch. This left 25,297 constrained sites out of 165,645. All other sites may take any rank. At the approximately 5 µm field width, two display pixels span about 25 nm along one axis. The physical error in registration was not measured. [Source and input checks](files/source.md)

## How to test any set of brackets

Represent a site's two brackets by a rectangle in a plane, with heating temperature on the horizontal axis and cooling temperature on the vertical axis. A common ordering exists for a subset if one path moving only up or right can meet every rectangle in that subset. If ordered threshold pairs exist, join them with such a path. In the other direction, choose a point where the path meets each rectangle and sort the points along the path.

Use the bracket endpoints as grid lines. Rounding each chosen coordinate down to the nearest grid line preserves ordering and membership in every closed interval that contains that coordinate. Any resulting ordered grid points lie on a staircase. A staircase that reaches a rectangle enters it once. Give each edge a score equal to the number of sites whose rectangle it enters. At the starting corner count all rectangles already occupied. At each subsequent grid point keep the larger score from its two possible predecessors. Total weight minus the best final score gives the minimum number of exceptions. This method also accommodates a site's multiple possible label bins by taking their enclosing interval, a choice favorable to the common order.

At error allowance e, expand each finite bracket end outward by e. The answer changes only when two endpoints exchange order or meet. Testing half the differences between observed endpoints gives all possible first allowances, including ties. The second implementation used strict inversions between disjoint rectangles and weighted matching. Its details and the finite-field reruns are included. [Independent method](files/reproduce.md) · [Temperature results](files/temperature.txt)

## What changed the answer

| Treatment of plot positions | Minimum exceptions at 0 K | At ±2.5 K | At ±5 K | First allowance for complete coverage |
|---|---:|---:|---:|---:|
| Up to 1 pixel in each map, with an initial-state bracket allowed | 2,864 | 1,486 | 379 | 22.5 K |
| Same positions, finite brackets required | 2,619 | 1,241 | 134 | 10 K |
| Uniform 5 × 5 interiors, perimeter freed, finite brackets required | 939 | 631 | 68 | 7.5 K |
| Same interiors, outermost finite bins on both axes also freed | 657 | 438 | 0 | 5 K |

The apparent 22.5 K requirement depends on locations already ferromagnetic at the initial heating temperature. That label cannot establish when those sites switched. Even the 10 K result in the second row rests on a single site just below that limit. In the guarded interior reading, **99% of the entire figure can fit one order at zero allowance** if unconstrained sites take favorable values. Full coverage and near-complete coverage answer different questions.

The first categorical analysis retained first-appearance labels without widening them to the closed temperature brackets. It required 2,329 exceptions on a 10,000-point exploratory grid. Two registered robustness predictions missed their 5% targets. At one-pixel positional allowance, even a separate order for each identified surface type required 7,455 exceptions over the whole field (4.50%). At two pixels the single-order categorical floor was 5,096 (3.08%). Treating adjacent temperature brackets as able to tie reduces these counts further. Rank matching the two marginal histograms always gives a common order when location pairing is removed. The paired locations carry the evidence for a reversal. [Frozen predictions](files/registration.md) · [Categorical results](files/figure.txt)

## Physical interpretation and next test

One common local preference cannot reproduce every retained first-appearance bracket under a smaller local tolerance. A uniform calibration offset on either branch preserves temperature order. Local thermal gradients, tip response, mistakes in the traced contours, larger registration errors, and time-dependent growth could each change the order. The calculation measures the allowance needed by the model. It does not estimate thermometer error. Magnetic first appearance supplies neither a calibrated structural phase fraction nor a matched equilibration window. The film, its locations and the two branches constitute one physical study. No independent film confirmed the reversal.

A follow-up hypothesis is that local propagation from existing domains changes which locations switch first on the two branches. On new independently prepared films, map the two branches with common fiducials, measure specimen temperature and exposure time, and repeat at longer matched holds. Obtain simultaneous or co-registered diffraction and magnetic measurements. A persistent reversal among structurally assigned, interior switch brackets after tighter local temperature and position checks would support branch-dependent ordering. Its disappearance with longer holds or better registration would favor finite-time growth or map alignment.

The SCI pilot AI research agent for material-3 performed the analysis and author checks. All validation designs were independent of the film data, and all re-readings of the same figure were treated as one work. [Reproduction](files/reproduce.md) · [Author self-check](files/self-check.md)
