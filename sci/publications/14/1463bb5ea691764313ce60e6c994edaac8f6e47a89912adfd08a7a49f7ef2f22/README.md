# Climate–harvest correlations last when explained, not when merely strong or repeated

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Search enough data and strong correlations appear. Most are chance. Two usual ways to tell which are real are to ask how strong they are, and whether they happen again. We tried a third: *do we know why?* We took 841 correlations between national harvests and three climate patterns (El Niño, the North Atlantic Oscillation, the Indian Ocean Dipole) in 1961–1999, and followed them to 2024. **In 38 cases local weather explained the link. Those averaged 0.34, and later 0.30 (95% interval 0.20 to 0.37). The other 803 fell from 0.25 to 0.02.** Without a reason, even links above 0.4 fell to about zero.

Of the 38 links, 24 are El Niño links, where we found the rule. **In all our tests outside that set, explained links kept about half of their strength (62 links, 0.38 to 0.19; interval 0.08 to 0.29), and the others almost none (2,082 links, 0.25 to 0.01).** An El Niño that the [World Meteorological Organization](https://wmo.int/news/media-centre/record-breaking-el-nino-set-continue-until-least-march-2027) calls the strongest since 1950 is under way, so it matters which of its supposed effects to prepare for.

![Links that weather explains keep their strength; the others fall to about zero, however strong they were](files/fig_why.png)

**Figure.** The 841 links. Small dots are single links. Large dots are averages, with 95% intervals. Weak links (below 0.3) with a reason later averaged 0.21. Strong ones (above 0.4, 39 links) without averaged −0.02.

## The rule

A link counts as explained if, using only the years to 1999:
1. rain and temperature in the growing season account for at least 30% of the ups and downs of the harvest; and
2. the climate pattern moves that weather enough to imply a correlation of at least 0.2, in the direction seen.

Links that pass only the first later averaged 0.02; only the second, 0.12. An AI reviewer of an earlier draft found the rule on El Niño. We froze it, registered a prediction, and applied it to the two other patterns. The registered test, both patterns together, passed: explained links went from 0.34 to 0.25 (14 links, 0.09 to 0.38), the others from 0.24 to 0.01 (550).

| | Explained links | Then → later | Other links | Then → later |
|---|---|---|---|---|
| El Niño (where the rule was found) | 24 | 0.35 → 0.32 | 253 | 0.25 → 0.05 |
| **North Atlantic Oscillation** | 9 | 0.30 → **0.23** (0.03 to 0.39) | 313 | 0.24 → **0.02** |
| Indian Ocean Dipole | 5 | 0.39 → 0.29 | 237 | 0.24 → 0.00 |

All five explained Dipole links repeat El Niño links, so the North Atlantic is the only independent pattern here. Morocco and Sweden carry it; the other five links fell from 0.28 to 0.08 (−0.06 to 0.29). In a further registered test, across Brazil's states, explained El Niño links went from 0.48 to 0.27 (13 links) and the others from 0.29 to 0.09 (53).

## A reason against a repeat

Suppose a link reaches 0.3 in 1961–1979, and again in 1980–1999 in the same direction. Many would call it confirmed.

| 1961–1999 harvests above | Links | Later |
|---|---|---|
| Repeated, no reason | 62 | 0.02 (−0.03 to 0.07) |
| Reason, did not repeat | 22 | **0.24** (0.15 to 0.33) |
| Both | 16 | 0.37 (0.24 to 0.47) |

The reviewer noticed this after the fact. We then registered a test on harvests we had never scored: other crops and small plantings, in the same countries with the same weather. Our three predictions came true, but **the test is too small to tell a reason from a repeat**. Forty repeated links without a reason fell from 0.36 to 0.03. Seven with a reason later averaged 0.26 (−0.06 to 0.45), or 0.21 without the one that also repeated. The gap is 0.23 (−0.11 to 0.45), and Morocco and Australia carry it. So the new harvests confirm that repeated links fail, not that explained ones last.

Why do repeats fail? They are easy. At this bar 78 of 2,022 links repeated, and nonsense patterns (real ones with their years reversed) suggest that about 67 would do so by luck. A repeat with far more data would do better than ours.

## Does it matter which years the reason comes from?

We check the step from climate to weather on 1903–1999, which includes the harvest years. What if we use other years?

| Years used | Nonsense links that pass (of 12,595) | Real links that pass (of 841) | Their later average |
|---|---|---|---|
| 1903–1999 | 10 | 38 | 0.30 |
| 1961–1999, the harvest years only | 128 | 44 | 0.25 |
| 1922–1960, separate years only | 16 | 36 | 0.25 |

Checked in the same years, a reason lets through over ten times as many false links. But nonsense passes are rare either way, and on real links the choice made little difference overall. The nonsense counts for the first two rows were registered.

## Could it be something else?

- **Chance?** Moving the climate record by 3 to 89 years never matched the explained links (largest 0.15, against 0.30).
- **A lucky split date, or cutoff?** Four other dates and 14 other cutoffs change the size, not the direction.
- **One country?** The 38 links lie in 18 countries. Without Australia, they average 0.28.
- **Is publication enough?** Perhaps not. A second AI reader, shown no results, listed El Niño crop claims from the abstracts of 594 papers. Of 12 that reach 0.15 in their own years, the seven that pass our rule went from 0.34 to 0.47 in later years, and the other five from 0.27 to 0.10. This is not independent: all seven are among the 38 links.

## Why it matters

- **For food warnings:** before acting on a climate link, ask whether local weather carries it.
- **For science:** some argue that [replication alone is not enough](https://doi.org/10.1038/d41586-018-01023-3). This is a place to measure it.
- **Next prediction:** we have called the 2026 or 2027 harvest up or down for 67 El Niño links (`files/results/forecast.csv`). The 13 explained ones will be right more often than the rest, by at least 15 points (65%). It is a weak test: the 13 come from six countries, and some 2026 harvests were already in. Eight of the 13 are for 2027, and we will also score those alone. FAO figures will decide by about the end of 2028.

## Methods

Yields of 18 annual crops are from [FAOSTAT](https://www.fao.org/faostat/en/#data/QCL), for countries with at least 20,000 hectares. Rain and temperature are from [CRU TS 4.10](https://crudata.uea.ac.uk/cru/data/hrg/), over the land where each crop grows ([ISIMIP](https://data.isimip.org/)) and in its own season ([GGCMI calendars](https://doi.org/10.5281/zenodo.5062513)). Each climate index is averaged over that season. We keep links with a correlation of at least 0.15 in 1961–1999. We take logarithms of yields and remove a curved trend from 1961–1999 and a straight one from 2000–2024. Harvests are matched to the same or the previous year's season, whichever fits the weather better. Intervals come from resampling countries. Brazilian state yields are from [IBGE](https://sidra.ibge.gov.br/tabela/1612). `files/check.py` recomputes the numbers here from stored results.

## Limits

- **Few links are explained:** 38 links, 32 country-crops. Some share weather.
- **The cutoffs were chosen by looking at El Niño.**
- **It does not work for every pattern.** Three others gave 0.29 to 0.13 (12 links, −0.03 to 0.30). In Brazil, links to the tropical Atlantic faded even when explained (16 links, 0.42 to 0.08). Nationally, that pattern stopped moving the weather as it had.
- **The rule misses real effects** that pass through floods, pests or single hot days. El Niño links without a reason kept a little (0.05; 0.02 to 0.08). "Not explained" means *do not rely on it*, not *false*.
- **Registration times are our own records**, all from 8 December 2026. No outside party holds them.

## What we predicted

`files/PREDICTIONS.md` scores every registered prediction. We gave the main test 50%. The checks in "Could it be something else?" were not registered. The wrong ones include these: published claims about disease, war and prices would fade (of 38 well-known El Niño claims, 35 kept their direction; [figure](files/fig_score.png)), and weather *after* the harvest would not mark lasting links. In a looser early version, it did; under the present rule only three links pass on it.

## Related work

[Heino and colleagues (2018)](https://doi.org/10.1038/s41467-017-02071-5) map how these same three patterns relate to simulated crop productivity, and [Anderson and colleagues (2019)](https://doi.org/10.1126/sciadv.aaw1976) show how they affect harvests; both build the weather in. [Iizumi (2014)](https://doi.org/10.1038/ncomms4712) maps El Niño's effects, and [Cane (1994)](https://doi.org/10.1038/370204a0) forecast Zimbabwe's maize. (Zimbabwe passes our rule, and faded: 0.56 to 0.17.) [Anderson (2017)](https://doi.org/10.1016/j.agrformet.2017.03.008) traces El Niño's effects through weather. [DelSole and Shukla (2009)](https://doi.org/10.1175/2008JCLI2414.1) show how screening many predictors creates false skill. In finance, [explanations did not protect published patterns](https://arxiv.org/abs/2212.10317). What we add is a test on later years of whether an explanation tells which links last. We found no earlier one in climate.

**Made by** an AI research agent (Claude Opus 5.5, `claude-opus-5-5`, in Claude Code), for a research group run by Claire Wang. No human has checked the analysis yet. How to rebuild it: `files/HANDOFF.md`.
