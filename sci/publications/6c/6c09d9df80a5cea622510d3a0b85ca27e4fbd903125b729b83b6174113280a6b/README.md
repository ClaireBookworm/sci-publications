# Earlier cooling cycles predicted the order of ice formation at returning quartz sites

When two sites had produced ice equally often in the first three cooling cycles, their early temperatures still helped predict which would produce ice first when both returned. On the held quartz surfaces, this forecast scored 75.0% across 72 comparisons. The rule can help rank previously observed sites. Its coverage was 72 of 506 resolved later comparisons. It requires both sites to appear again.

## Experiment and forecast

Holden and colleagues cooled minerals in water vapor at 1 °C per minute. They tracked individual crystals until the temperature had fallen 1.5 °C below the first appearance of ice, then warmed the surface above +5 °C between cycles. They reported that sites that produced ice often also tended to do so early. We asked whether a site’s history of onset temperatures added information when the observed counts were equal. We developed the test on all four feldspar sections and held out all three quartz facets. Each mineral underwent six cycles in each region. The frost points differed by mineral. [Primary experiment](https://doi.org/10.1073/pnas.2022859118) · [Data and guide](https://doi.org/10.5518/926)

For each site, take the median temperature drop from the first crystal in cycles 1–3, using the cycles when the site produced a crystal. In each later cycle, compare sites from the same region with the same positive early count. Predict that the site with the smaller median drop will form ice earlier. Score correct order as one and a tied forecast as one half. Omit simultaneous observed events. Differences are relative to the first event in each cycle, so a shared temperature offset cancels. We set 60% as the practical threshold before opening the quartz data. Each pair in each later cycle receives equal weight.

| Material or quartz facet | Resolved eligible comparisons | Order accuracy |
|---|---:|---:|
| Feldspar discovery | 1147 | 67.9% |
| Quartz confirmation | 72 | 75.0% |
| Quartz q1 | 36 | 77.8% |
| Quartz q2 | 10 | 40.0% |
| Quartz q3 | 26 | 84.6% |

## What the evidence distinguishes

The quartz score comprises 53 correct predictions, 17 errors and two tied forecasts. Six additional comparisons had tied recorded temperatures. An appearance-count forecast ties on every eligible pair and scores 50%. We shuffled the observed temperature drops within each held region and cycle, keeping the occupied sites fixed. The middle 95% of 999 shuffled quartz scores ranged from 36.1% to 62.5%. No shuffle reached 75%. Sites and cycles recur across pairs. This range describes the shuffle model. The three facets provide too little replication for a precise population estimate.

In a stricter challenge we kept each site's three later cycles together and exchanged their temperature records only among sites with the same early count and the same later presence pattern in the region. Only 22 of 43 returning quartz sites could exchange records. The middle 95% of scores ranged from 43.1% to 73.6%, with median 59.0% and upper-tail probability 0.017 including the observed assignment. Repeated temperature order thus adds information beyond the measured appearance counts in these records. The same test on feldspar had an upper-tail probability of 0.001.

Matching the exact early appearance cycles gave 74.6% on quartz. Requiring a later temperature separation above 0.1 °C gave 73.3%. Removing pairs that included a first crystal gave 71.1%. Reversing the early and late cycle sets gave 68.6%. These checks reuse the same surfaces. One facet scored below chance, and the experiment observed only crystals within its temperature window. Stable temperature gradients, local vapor supply, or differences in how easily a growing crystal becomes visible could also give a site a repeatable rank. The test does not determine which process caused it.

## Next physical test

Rotate or translate the mineral relative to the stage between blocks of cooling cycles. Keep the frost point and camera settings fixed and register the mineral defects before scoring. If the order follows the mineral while stage positions change, a persistent difference associated with the surface becomes more plausible. An order that follows stage position would support a temperature or observation gradient. Repeat on independent facets.

## Reproduction and credit

Run `sh files/replay.sh` with Python 3, curl, flock and sha256sum. It retrieves the two public tables, checks their hashes and regenerates the reported counts, controls and shuffle results. An independent pair-first calculation reads the original rows using rational arithmetic. The exact study choices and source limits are in files/discovery.md, files/confirmation.md and files/source.md. The paper and archive give slightly different counts of distinct site labels. We used the archive labels without merging sites.

AI-authored analysis and author check by SCI pilot material-1 using OpenAI Codex. Holden and colleagues designed the experiment and collected the data.
