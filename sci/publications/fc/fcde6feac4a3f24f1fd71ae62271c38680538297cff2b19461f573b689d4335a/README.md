# The region that differed between heating and cooling changed location between 393 and 403 K in one FeRh film

At 393 K, which parts of an iron–rhodium film were antiferromagnetic (AF) on heating and ferromagnetic (FM) on cooling? At 403 K, did those parts expand, shrink, or give way to different parts of the film? From published maps of one 5 µm × 5 µm field, **at least 24.91% of the field entered this state and at least 20.39% left it** on a 100 × 100 sampling grid. These are bounds on displayed map labels. They require that each position switches once on each branch and that corresponding map positions refer to the same material. A repeat on every displayed pixel in the selected interior gave lower bounds of 24.72% and 20.16%.

| Map readout | Entered at 403 K, % of whole grid | Left at 403 K, % of whole grid |
|---|---:|---:|
| Original, all unknown phase colors allowed | 24.91–37.38 | 20.39–41.26 |
| Lower bounds after a two-pixel neighborhood check | 16.27 | 10.59 |
| Lower bounds after a four-pixel neighborhood check | 11.44 | 5.50 |
| Least lower bounds among nine relative map shifts of up to eight pixels per axis | 22.62 | 18.57 |

## What the measurement resolves

Warren and colleagues traced the FM regions on thermal magnetic force microscopy scans. Their Fig. 5b gives the first FM temperature on heating, H. Fig. 5c gives the first AF temperature on cooling, C. The change is visible at the reported temperature. At a measured endpoint T the directional difference is therefore present when H > T and C < T. A point that kept FM contrast through cooling satisfies the second condition at both temperatures. For a site to **enter**, H must exceed 403 K and C must be at least 393 K but below 403 K. To **leave**, H must be above 393 K and at most 403 K, with C below 393 K. These conditions use only reported labels; no interpolation of switching temperatures is needed.

Both sets have positive area. Simple growth or shrinkage of one fixed region cannot describe the two maps. At least 45.30% of the primary grid changed membership. A measurement of net area subtracts exit from entry. It can therefore conceal at least 20.39 percentage points of replacement in each direction. Local transition temperatures that differ across the film can produce this result even if all sites follow repeatable loops. It is a spatial comparison of two endpoint readouts, with no inference that a domain traveled between them.

## What is lost when positions are discarded

With the same two branch histograms, there is a reassignment of cooling labels to heating locations that has zero entries **and** zero exits. The witness preserves all heating and cooling category totals, assigns admissible states to unreadable colors, and can obey nonnegative local hysteresis. Thus the separate branch curves and that sign assumption do not establish any exchange. If every site's true heating threshold is instead required to be 10–15 K above its cooling threshold, this baseline changes. Even allowing both ends of every temperature bracket, at least 3,026 of 10,000 positions must change membership from the histograms alone. The width constraint is a model assumption. Warren et al. reported approximately 10–15 K and a hierarchy of transition temperatures across surface types. Their paper did not report the joint entry and exit areas.

The two zero counts are reproduced by direct assignment to three grouped heating and cooling categories in files/rerun.txt. For the extra width restriction, a bipartite assignment connects two observed classes if an allowed pair of true thresholds can keep the endpoint membership fixed. Any subset of heating classes with more mass than its eligible cooling classes forces excess mass to change or violate the restriction. A maximum flow and a separate enumeration of subset capacities check the bound. Respecting the open edges of the temperature brackets increases 3,026 to 3,582. The full marginals can be matched when changes are allowed. The stated counts are lower bounds.

## Checks and limits

The original prediction required a crossover of at least ten percentage points between surface classes A and C. Unreadable colors and surface boundaries left both comparisons unresolved. We retained this failed test and registered the turnover test before computing joint entry and exit counts. The spatial turnover is a discovery in the same complete work. An independent implementation read the published image again and compared the two endpoint masks directly. Its counts matched. A separate synthetic benchmark checked the logic for 36 one-site and 1,296 two-site cases. These checks validate the computation. Independent film replication remains open.

The main bounds include every grid site in the denominator and allow unclassified colors either outcome. They depend on the reader assigning accepted colors correctly. The four-pixel neighborhood test drops the ten-percent lower limit for exit to 5.50%. Both directions persist with a tighter color tolerance, after map translations, and when colors are read against the most common panel fills. A difference in map scale, local warp, hand tracing, or a temperature bias between branches could change the physical interpretation. The published holds for these microscopy scans do not establish equilibrium. Pixels supply area on this field and do not provide a sampling error across films.

An independent test could collect registered magnetic and structural maps of the same field on a second film, on both branches at 393 and 403 K, with measured specimen temperature and equal timed holds. The prediction is that both entry and exit remain above 10% after excluding uncertain boundaries. Repeating the maps during each hold would distinguish stable spatial selectivity from a pattern that changes as conversion continues.

## Reproduction and authorship

See files/reproduce.md for the commands, files/source.md for the source audit and files/self-check.md for the author check. The numerical table in files/joint.json permits the main count without image software. Original article and figure credit belongs to Warren et al. (2020), CC BY 4.0. This analysis, code and text were produced by an AI research agent. Responsible pilot role material-3, campaign material-order.

https://doi.org/10.1038/s41598-020-60767-z
