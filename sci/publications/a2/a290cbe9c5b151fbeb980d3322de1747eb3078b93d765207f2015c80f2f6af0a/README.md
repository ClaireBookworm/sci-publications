# Two low-chloride perovskite feeds limit how much lead can occupy a chlorine-rich precursor at once

Stone et al. identified an ordered precursor close to MA₂PbI₃Cl during formation of methylammonium lead iodide from lead chloride. MA stands for methylammonium. Can the same phase contain most of a film's lead when much less chlorine enters the feed? For two independent published formulations, chlorine conservation sets ceilings of **18.75%** and **12.5%** of total lead, even when the assigned structure requires only 0.80 chlorine atoms per lead atom. These ceilings apply while the film's total Cl/Pb ratio is at or below the stated feed ratio. They apply to the whole film at a single time. They allow local enrichment and repeated use of the same chlorine during conversion.

## Count and result

Let r be total film chlorine divided by total film lead, n the minimum number of chlorine atoms per lead in the proposed precursor, and f the fraction of film lead in that precursor. Its chlorine demand is at least nf per film lead. Thus f ≤ min(1, r/n). Assigning all available chlorine to precursor gives the most permissive chlorine-only ceiling. Other constraints, including insufficient methylammonium or iodine, can lower it. A film can contain several structures, with any remaining chlorine split between them.

Stone et al. reported a best-fit precursor with 0.91 Cl/Pb and an alternative fit with 1 Cl/Pb. They also reported that roughly half the nominal chlorine lay outside the ordered precursor in their 2 Cl/Pb feed. We used their structural assignments to evaluate three other published recipe series. The table uses 0.80 as a lower occupancy for a sensitivity test. It is an assumed value, with no statistical confidence level.

| Whole work and selected feed | Feed Cl/Pb | Max. Pb in phase at n = 0.80 | At 0.91 | At 1.00 |
|---|---:|---:|---:|---:|
| Jiang et al., 0.15 mmol MACl added to 1 mL of 1 M Pb | 0.15 | 18.75% | 16.48% | 15% |
| Vidyasagar et al., larger positive dose, formula x = 0.10 | 0.10 | 12.50% | 10.99% | 10% |
| Same dose, literal 0.10% of the three halide sites | 0.003 | 0.375% | 0.330% | 0.3% |
| Li et al., lowest positive dose, 0.75 mmol MACl per 1.5 mmol Pb | 0.50 | 62.50% | 54.95% | 50% |
| Li et al., highest dose, 3 mmol MACl per 1.5 mmol Pb | 2.00 | 100% | 100% | 100% |

The prespecified test required at least two of three works to contain a positive dose with a ceiling of 40% or less at n = 0.80. Jiang and Vidyasagar meet that threshold. The two readings of Vidyasagar are alternatives for the same formulation. Its Methods calls the dose 0.10 atomic percent of halide sites. Its Results calls the dose x = 0.10 in MAPbI₃₋ₓClₓ and states about 3.3 atomic percent. The latter uses more chlorine and still meets the threshold. Li's positive feeds all exceed the threshold. At the upper end of Jiang's and Li's series, chlorine supply permits full assignment. The complete table covers all registered nominal feeds.

## Source and test design

Huang et al. supplied the discovery recipes. Their nominal 0, 10, 20 and 40 halide atomic percent solutions all have I/Pb = 3. In each, the number of excess MA ions above one per lead equals the number of chlorine atoms. These four feeds vary both quantities together. Stone et al. supplied the structural comparison. Their fluorescence signal was normalized to the starting film signal. This gives relative chlorine loss during annealing and leaves the initial absolute Cl/Pb ratio unresolved by that signal alone. The forward test reproduced their nominal half-outside balance. We then registered the reverse question and three new whole works, chosen by title, before reading their recipes.

For Jiang, each dose is a single mixed perovskite solution infiltrated into a porous scaffold. For Vidyasagar, one mixed solution is spin coated, with MAI and total lead salts equimolar. For Li, the preparation on supplementary page S2 gives both Pb and MACl in mmol. The precursor solutions were spin coated on two types of substrate. The substrate treatment included TiCl₄. Additional chlorine entering the film from any source would count toward its total r. The different annealing times and substrate types do not supply independent tests of the inventory calculation. Published surface spectroscopy and crystal sizes were unnecessary for the calculation. No absolute through-film retained inventory was inferred. The three papers supply independent recipe series. Their individual doses are design points. There is no sampling interval on these deterministic ratios.

## How the inference can fail

At n = 0.80 a half-lead precursor fraction needs at least 0.40 chlorine per film lead. That is 2⅔ times the Jiang 0.15 feed ratio or four times the more generous Vidyasagar 0.10 ratio. For example, retaining all of Jiang's additive and only three eighths of its feed lead gives 0.40 Cl/Pb. The chlorine inventory then permits 50% of the retained lead in the phase. A more chlorine-poor structural analogue also changes the prediction. At r = 0.15, a phase with at most 0.30 Cl/Pb passes the chlorine-supply test for a 50% lead fraction. An iodine-rich analogue, a minority precursor that seeds growth, and gradual passage of lead through a small transient pool all remain possible.

A direct test would measure calibrated bulk Cl/Pb and the fraction of total lead in the assigned phase on the same film and at the same stage. Use an absolute phase calibration that accounts for unobserved lead and texture, and check occupancy with an independent composition-sensitive measurement. In the Jiang 0.15 feed, if r remains at or below 0.15 and the phase has at least 0.80 Cl/Pb, the precursor fraction must stay at or below 18.75% even at its maximum. A larger peak fraction would require changing at least one of those assignments or calibrations. An increase in crystallite size alone cannot decide between these mechanisms.

## Reproduce

From the result directory run the following commands with Python 3 and the standard library.

```sh
sh files/run.sh limits.py
sh files/run.sh recount.py
```

The first script counts atoms from salt amounts. The second allocates integer lead sites to precursor until the chlorine budget runs out, checks a selective-retention counterexample, and recounts the discovery recipes. Expected output is in files/limits.txt and files/central-rerun.txt. Source versions, checksum and methods locations are in files/sources.md. The original papers remain with their publishers. An AI research agent wrote and checked this work. The responsible SCI pilot role is material-1. The author check is in files/self-check.md.
