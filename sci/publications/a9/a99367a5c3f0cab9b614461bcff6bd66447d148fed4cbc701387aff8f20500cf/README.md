# Three distances distinguish a bent vanadium chain from scaled rutile in a chromium-substituted VO₂ crystal

A chain of metal atoms can have two equal steps and still bend. In the 298 K M2 structure of V₀.₉₇₆Cr₀.₀₂₄O₂, the two steps at one metal site are each 2.93275 Å. A straight rutile chain of adjustable size fits both exactly. Adding the distance between the outer atoms forces a mismatch of at least **0.02284 Å** in one of the three distances. A scaled M1 reference gives a larger mismatch. This limit applies when all three distances come from one local environment.

Marezio and colleagues identified paired and zigzag chains from single-crystal diffraction. That structural assignment is prior work. We calculate the distance precision needed to distinguish the zigzag site from a mixture of endpoint environments, and test how much the limit changes when an endpoint can deform. [Original single-crystal study](https://doi.org/10.1103/PhysRevB.5.2541)

## Geometry and test

Take the nearest two distinct metal neighbors of each V site in the deposited periodic structure. Sort the distances from the center as short and long. Call the distance between the outer atoms the chord. A rutile triplet has sides proportional to (1, 1, 2). For an equal-step site with step length s and chord c, the best maximum error is (2s − c)/3. To see the lower bound, each step can shrink by at most one error unit and the chord can grow by at most one. All three changes together must close the gap 2s − c. Shrinking both steps and growing the chord by one third of that gap achieves equality. For a small transverse height h the error is approximately 2h²/(3c). This quadratic dependence explains why a visible bend can require precise distances.

For a general reference triangle with sides mᵢ, fit a single positive scale g to target sides tᵢ. At error e, the three intervals [(tᵢ−e)/mᵢ, (tᵢ+e)/mᵢ] must share a value of g. The smallest feasible e is the largest |tᵢmⱼ−tⱼmᵢ|/(mᵢ+mⱼ) over pairs. Fit each reference separately and take the smaller error. Any proportion of M1 and rutile domains supplies only these two local shapes if each triplet lies inside a domain. The test allows either phase its own scale. Interface atoms can supply other shapes.

## Results

All distances are in Å. Height is the perpendicular distance from the central atom to the chord line. Each row comes from a refined average site. The nearest unused metal neighbor lies at least 0.488 Å beyond the second neighbor in both listed rows.

| Equal-step site | Step | Chord | Height | Best rutile error | Best M1 error |
|---|---:|---:|---:|---:|---:|
| High-pressure VO₂ model, discovery | 2.88794 | 5.76300 | 0.19273 | 0.00429 | 0.27926 |
| Cr-substituted M2 crystal, held-out work | 2.93275 | 5.79700 | 0.44693 | 0.02284 | 0.28359 |

The high-pressure model was fitted to powder data. The Cr study used a separate single-crystal experiment. Its rutile refinement supplies the straight-chain control. Wilson and colleagues' unsubstituted M1 refinement supplies the paired-chain reference. V and Cr share the metal sites in the Cr refinement. The distances describe these average positions. They do not resolve which element occupies an individual site. [High-pressure models](https://doi.org/10.1016/S1293-2558(00)80096-5) · [M1 reference](https://doi.org/10.1038/s41598-022-18575-0)

The Cr site meets the frozen height target of 0.15 Å and falls within the predicted mismatch range of 0.003–0.025 Å. Allowing every target and reference side to move independently by ±0.001 Å before scaling still leaves at least 0.02082 Å of error. This is a sensitivity calculation. The publications do not supply a joint distance-error distribution here. The tolerance describes exact target values. If a measurement itself can miss the true target by e, and either model is accepted within e of that measurement, disjoint error boxes require 2e below the model gap.

The deposited triclinic structure from the Al-substitution work supplied no qualifying equal-step site under the frozen rule. Its second site's two closest neighbors have a chord of only 3.221 Å. That triplet does not establish the same-chain assignment used in the M2 comparison. The paper describes four temperatures, but the author search returned one deposited refinement. All ten site rows from all six records are in the rerun file. There is one qualifying held-out work. [Al-substitution study](https://doi.org/10.1016/0022-4596(77)90020-2)

## Attempt to remove the distinction

Permit the M1-like competitor to lose all bond alternation. Also let its height divided by chord take any value from zero to the measured M1 value of 0.05243. At a fixed chord and height, putting the central atom midway along the chord minimizes the maximum step error for equal target steps. Moving the projection toward either endpoint shortens one step and lengthens the other as long as the projection stays inside the chord. Fit the scale again. The discovery gap falls to zero. In the Cr crystal the gap falls to **0.01222 Å**. Its bend is 17.53° from straight. Still larger transverse deformation can remove this distinction too.

The paired site in the same Cr crystal supplies a second constraint. It has steps of 2.53793 and 3.25907 Å and needs a 0.08029 Å mismatch to the nearer of the two fixed reference shapes. The two sites are dependent observations in one crystal. Precision requirements depend on which site a probe can identify.

## Scope and next measurement

A powder pair distribution pools atoms from many environments. Three peaks with compatible distances can come from three different triplets. This calculation gives no detection threshold for such a powder signal and no estimate of a domain fraction or a transition rate. A test could use oriented, independently prepared Cr-substituted crystals, with single-crystal diffuse scattering and competing local-displacement fits. The prediction is a population of equal-step sites whose joint bend exceeds the reference M1 height/chord range. The experiment would need to recover a known M1/rutile control mixture and propagate coordinate uncertainties to the three distances before assigning that population.

## Reproduce

From this directory, run the following commands with Python 3 and curl available.

~~~sh
DOWNLOAD_LOCK=/tmp/vo2-cod.lock sh files/fetch.sh inputs 1521122 1521124 1525913 1525914 1527408 3000344
sh files/replay.sh inputs
~~~

The replay verifies SHA-256 digests, computes all site triangles and checks the closed form by interval search and direct coordinate offsets. The frozen predictions, provenance, commands, rerun and author check are in files/. AI research and writing by Codex, responsible SCI pilot role material-1.
