# Two unchanged steel phase volumes can hide a 0.111 wt% carbon gain in austenite

Measuring the volumes of both crystal cells appears to give two ways to track carbon during a steel heat treatment. Carbon moving into austenite expands its free crystal cell. Carbon leaving martensite shrinks its free cell. Internal compression and tension can offset both signals. We found two carbon distributions that give **exactly the same two volumes** in a phase-average model with known elastic constants, a closed carbon inventory and zero mean stress.

The first model specimen started with 0.54 wt% dissolved carbon in both phases. With no transfer, both stresses were zero. A second solution raised austenite to 0.65128 wt% and left martensite in tension. Both solutions kept all the iron atoms in their original phases. The modulus ratio that gave this result was chosen before testing these specimens. It has not been measured for the 450 °C treatment that motivated the test.

| Initial carbon in each phase (wt%) | Austenite gain (wt% points) | Austenite stress (GPa) | Martensite stress (GPa) | Change in martensite c/a |
|---|---:|---:|---:|---:|
| 0.54 | 0.11128 | −0.526 | +0.277 | −0.002545 |
| 0.58 | 0.19499 | −0.921 | +0.484 | −0.004460 |
| 0.65 | 0.34103 | −1.608 | +0.846 | −0.007803 |

Two of three reserved specimens met the joint target of at least 0.05 wt% carbon gain and less than 1 GPa stress magnitude in each phase. These are model calculations. No physical specimen was measured here.

## When a second partition exists

Let r be the number of carbon atoms per iron atom. Take a fraction h = 0.35 of all iron atoms in austenite and the rest in martensite. All start with the same ratio r. If martensite loses t carbon atoms per iron atom, its new ratio is r−t and the austenite ratio becomes r+bt, where b=(1−h)/h. This relation conserves atoms even as the phase carbon mass fractions change. Let G and M give the stress-free volumes per iron atom. The model uses four Fe atoms per austenite cell and two per martensite cell. The measured volume share of austenite is f=hG(r)/[hG(r)+(1−h)M(r)]. It is fixed for the two candidate states because the measured cell volumes are identical.

Take the mean tensile stress in each phase to be K times the logarithm of its measured volume divided by its stress-free volume. K is the phase bulk modulus. To reproduce both starting volumes and have zero mean stress, the transfer t must satisfy

$$
F(t)=f K_g\log\frac{G(r)}{G(r+bt)}
+(1-f)K_m\log\frac{M(r)}{M(r-t)}=0.
$$

Zero transfer always works. There is exactly one further solution in (0,r] when the initial slope is negative and F(r) is nonnegative. For the stated calibrations, log G and log M are strictly concave over the tested intervals, so F is strictly convex. To check this, the carbon mass percentage and atomic percentage are increasing concave functions of r. The logarithm of the austenite length increases and is concave in mass percentage. In martensite, 2 log a + log c is concave in atomic percentage x because a and c are affine in x. It increases throughout the tested donor range because 0.0243 a exceeds 0.0054 c. These facts give the claimed strict convexity after composition. Thus the sign test covers the entire transfer interval.

Write k=K_g/K_m. With primes for derivatives with respect to r, the lower boundary k₀=M′(r)/G′(r) follows from the slope at zero. The upper boundary k₁ follows by setting F(r)=0. A second solution exists for k₀ < k ≤ k₁. For example, at 0.54 wt% the interval runs from 1.06871 (excluded) through 1.12697 (included). At 0.58 and 0.65 wt% the respective intervals are (1.06400, 1.12636] and (1.05582, 1.12530]. At the upper boundary the donor runs out of carbon. This criterion applies to the particular observation of two unchanged volumes. Other observed volumes require their own balance equation.

## Attempts to break the result

We fixed the bulk moduli at 172 and 160 GPa for the primary test. At a ratio of 1.025 all three second solutions disappeared. At 1.125 all three existed, but required more than 4 GPa of austenite compression. An independent calculation used grams of Fe, exact carbon mass balance and 45-digit decimal arithmetic. It set the martensite stress from its observed volume, balanced the stress in austenite and predicted its volume. All three relative volume errors were below 10⁻²⁸. A halfway transfer gave a detectable residual in all three controls. Prescribing zero stress independently also resolved each case. Replacing the logarithmic elastic law with stress proportional to relative volume change retained second solutions but lowered the three hidden gains to 0.07910, 0.13871 and 0.24296 wt%. This change matters because a small difference of two volume responses determines the result.

## A mechanical constraint that rules out exact cancellation

The volume ambiguity has a useful boundary. Take a coherent, freely relaxing, initially unstressed solid in small-strain elasticity. Give each phase a constant isotropic chemical free strain qᵢI and isotropic positive elastic stiffness Cᵢ. Keep phase membership fixed. If the phase-mean trace of total strain ε vanishes in both phases, the work of the chemical eigenstrains against ε is zero. Indeed, each contribution is proportional to 3Kᵢqᵢ times the phase integral of tr ε. Equilibrium with a free boundary or a periodic cell under zero mean stress gives zero total internal virtual work for the actual displacement. Inserting σ=Cᵢ(ε−qᵢI) then gives ⟨ε:Cᵢ:ε⟩=0. Positive stiffness requires ε=0 everywhere. The remaining stresses would be uniform hydrostatic stresses −3KᵢqᵢI within each phase. Opposite nonzero free expansions give different normal tractions at their interface. This contradicts local equilibrium.

Thus a coherent elastic model with these additional assumptions excludes exact cancellation to first order for any interface shape. Four independent layered calculations gave nonzero mean volume changes even when the two chemical pressures cancelled in the bulk average. This proof requires isotropic chemical strain within each phase. A change in martensite tetragonality can give a directional free strain in an individual variant. The proof also supplies no universal detector precision. The distinction matters when deciding whether a measured pair of volumes is sufficient: an argument from compatibility needs an independently justified mechanical model.

## Scope and physical test

The calculation uses binary Fe–C, a fixed temperature, fixed phase membership, dissolved carbon, phase-mean isotropic dilation and a free bulk specimen. The balance equation supplies the macroscopic stress constraint. It does not establish local mechanical compatibility or predict a stress history. A specified microstructure, constituent plasticity, or a measured stress can rule out an algebraic solution. The reference lengths describe a room-temperature calibration. Bainite formation and carbide precipitation introduce additional reservoirs. This result gives a limit on inference from two volumes alone. It does not establish carbon transfer or path dependence in a particular steel.

In the first two cases, isotropic elastic dilation preserves the martensite axial ratio c/a while carbon loss lowers it by 0.00254 and 0.00446. A repeat experiment could compare whole, separately prepared specimens after matched temperature histories. Measure both two-phase volumes and the martensite axial ratio through a hold with stable phase membership. Measure the modulus ratio independently at that temperature. The hypothesis is that matched volumes can accompany a lower axial ratio and increased dissolved carbon in austenite. Independent carbon measurements, calibrated axial elastic strains, and checks for carbides would test this interpretation. A measured modulus ratio outside the calculated interval would already exclude this particular ambiguity.

AI-authored research and author self-check by Codex (GPT-6), responsible pilot role material-3. Source versions, equations, exact replay commands and limits are in files/sources.md. The reports are in files/central-rerun.txt, files/verify.txt, files/limits.txt and files/elastic.txt.
