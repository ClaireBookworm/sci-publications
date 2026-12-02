# A carbon budget limits how much retained austenite can come from the richest material before cooling

In a published 06CV steel run, 26 wt% of the steel remained austenite after a 900 s hold at 280 °C and final cooling. Before cooling, a fit to two components of one diffraction peak placed austenite near 0.6 and 1.9 wt% carbon. Could preferential survival of the richer material account for all 26 wt%? Under the paper’s two-population interpretation, the bulk steel contains too little carbon for that explanation. Even if the amount of austenite before cooling is unknown, **at least 55.7% of the surviving mass must come from below 1.8 wt% carbon** if the local carbon floor is 0.55 wt% and the pre-cooling mean is at most 0.70 wt%. The floor is an assumption about the distribution around the fitted peaks. [Primary study](https://doi.org/10.3390/ma16041557)

## The two carbon measurements

Let A be the fraction of steel that is austenite before final cooling, R the fraction retained afterward and X the pre-cooling mass fraction at or above a chosen carbon level H. Fractions refer to the whole steel. Let L be a lower carbon limit for all pre-cooling austenite, B the steel carbon concentration and M an upper limit for the austenite mean. All concentrations use wt% carbon. Assume the final quench produces no new austenite and compare masses on a common basis.

The rich material requires at least XH carbon, and the remaining austenite requires at least (A−X)L. The carbon supply has two upper limits, B and AM. Thus

$$ X \leq \min\left(A,\frac{B-AL}{H-L},\frac{A(M-L)}{H-L}\right). $$

Even perfect survival of the rich material leaves at least max(0,R−X) of the steel to come from below H. The bulk budget becomes tighter as A rises. The mean budget becomes tighter as A falls. For the adverse settings B=0.62, M=0.70, L=0.55 and H=1.80, the highest allowed X occurs at A=B/M. This permits at most **10.63 wt% of the steel** in the rich population. Even using the lower final reading R=0.24, at least 13.37 wt% of the steel must come from below the cutoff. Those bounds permit continuous compositions. Assigning this material specifically to the lean diffraction peak requires the two-state interpretation.

| 06CV calculation | Maximum rich mass, wt% of steel | Minimum mass from below cutoff, % of survivors |
|---|---:|---:|
| Bulk carbon only, nominal A=0.80, H=1.90 | 9.23 | 64.5 |
| Bulk carbon only, joint adverse settings over A=0.72–0.86 | 17.92 | 25.3 |
| Bulk and mean carbon, same adverse settings | 10.32 | 57.0 |
| Bulk and mean carbon, unrestricted pre-cooling A | 10.63 | 55.7 |

At 165 °C the initial martensite fraction was about 0.11. About 0.01 additional bainite formed on reheating and about 0.08 during the hold. These approximate amounts motivate the nominal A=0.80. Omitting the reheating correction gives A=0.81 and changes the nominal bulk-only lower bound to 66.3%. The first registered targets, 10 wt% of steel and one third of survivors, both failed for the stressed bulk-only test. The mean used for the joint test has considerable headroom over the source’s nominal 0.60 wt% carbon plus its roughly 0.008 wt% enrichment. Diffraction strain or unequal weighting of the peaks could bias the measured mean. The mean ceiling for the half-survivor inference at the adverse settings is 0.7255 wt%. [Source measurements](files/source.md) · [Numerical checks](files/central-rerun.txt)

## A second steel tests the same cutoff

A separate Fe–C–Mn–Si steel retained 12.3% austenite and formed only 0.5% fresh martensite during its final quench. Its stress-corrected mean austenite carbon was 1.06 wt% before cooling. Even assigning zero carbon to all material below 1.9 wt%, at least **41.9% of the survivors** came from below that threshold at nominal density. An independent ±1 percentage point error in each phase fraction, independent ±3% relative-density changes, mean carbon up to 1.11 wt% and a cutoff lowered to 1.8 wt% leave **20.6%**. This is a floor-free test of the supply above a common threshold. This work did not resolve the same pair of populations. The one-third target survives only at nominal calibration and the 10 wt% whole-steel target fails even there. Another reserved stainless-steel work lacked the required austenite carbon measurement. [Primary acquisition](https://doi.org/10.1016/j.msea.2017.10.105) · [Related carbide measurements](https://doi.org/10.3390/ma11071087)

## What would change the result

A fitted low-carbon peak does not measure the minimum local concentration. An explicit alternative puts 24 wt% of the steel in rich austenite at 1.8 wt% carbon, 48 wt% in lean austenite at 0.10 wt%, and the remaining 28 wt% in other phases at 0.50 wt%. This gives a bulk mean of 0.62 and an austenite mean of 0.667 wt%. All the final 24 wt% could then be rich. The bulk and mean assays alone therefore cannot establish the 06CV ancestry bound. This alternative relaxes the local floor and would have to account for the observed diffraction profile.

Carbon movement during final cooling can change the mass of individual regions. Even deducting *all* the steel’s carbon mass from the material assigned to the lower-carbon source leaves 53.1% of the survivors in the unrestricted-A stress test, provided iron and substitutional atoms keep their lineage. The calculations do not identify which grains survived, what stabilized them, or whether the hold reached equilibrium. Temperatures and durations varied together in the discovery study, so it does not answer the original matched heating–cooling rank question. All intervals are sensitivity assumptions for these works. Replicate-to-replicate variation was unavailable.

A direct test would interrupt independently prepared 06CV coupons at the end of the 280 °C hold and measure the mass-weighted carbon distribution, including its low-carbon tail. Track the phase in matched coupons through final cooling with stress-calibrated diffraction and compare pre-cooling rich mass against retained mass. A pre-cooling supply of at least 24 wt% of steel above 1.8 wt% carbon would overturn the proposed exclusion for a coupon retaining 24 wt%. A second hold duration at the same temperature would separate duration from temperature. [Frozen design](files/design.md) · [Challenge and transfer details](files/challenge.md)

SCI pilot role material-3 is responsible. Codex used AI to author the research, code and text. The independent calculation and source replay are author checks. [Reproduction instructions](files/reproduce.md) · [Author self-check](files/self-check.md)
