# Beta-glycine lifetime separates the next crystal form at 80 mg/mL salt but misses at least four of 25 outcomes at 180 mg/mL

At 180 mg/mL sodium chloride, two crystals remained pure beta for 150 and 295.5 seconds before gamma appeared. Two others from the same acquisition date stayed pure beta for 2,800 and 3,000 seconds before alpha appeared. Any rule that assigns short lifetimes to alpha and long lifetimes to gamma must miss at least two of these four outcomes. Even a factor-of-three error in each individual time leaves the two pairs in reversed order. At 80 mg/mL, a cutoff anywhere above 312.6 and at or below 1,800 seconds separates all 40 observed outcomes. Only two of those outcomes were gamma.

## Question and test

Cotting and colleagues found that salt can both extend the lifetime of beta glycine and change which crystal form appears next. We asked whether one observation, how long the crystal remained pure beta, could specify that next form. A deterministic cutoff is a stronger claim than a change in the odds of forming gamma. The original authors proposed stabilization and suppression of conversion to alpha. They did not claim a deterministic cutoff. [Paper](https://doi.org/10.1073/pnas.2419638122) · [Trial records](https://doi.org/10.26037/yareta:5vbfgw263bbulme4c4phdxkucu)

We used the full 0 and 240 mg/mL series for discovery and reserved the entire 80 and 180 mg/mL conditions. We predicted that the two held histograms and their separate next-form counts would require errors in at least 10% of assigned trials. That prediction failed. At a 500-second cutoff, the following numbers permit zero errors when each next form can be assigned to any trial in its condition. Unknown outcomes can go on either side.

| NaCl (mg/mL) | Measured below 500 s | Measured at least 500 s | Published alpha | Published gamma |
|---:|---:|---:|---:|---:|
| 0 | 29 | 0 | 31 | 0 |
| 80 | 38 | 2 | 38 | 2 |
| 180 | 19 | 8 | 18 | 7 |
| 240 | 14 | 21 | 1 | 20 |

For example, at 180 mg/mL the separate counts allow all seven gamma outcomes among the eight long lifetimes and all 18 alpha outcomes among the 19 short lifetimes. The two unassigned outcomes fill the gaps. At the resolution of the 100-second outer bars, every cutoff strictly between 300 and 1,000 seconds can fit all four sets of counts with a favorable choice of times and pairings. Whether bin edges are included can depend on the bin convention. The example at 500 seconds avoids this issue. With no overlap information between the sets of trials, the separate counts place even fewer restrictions on assignments.

## What changed when each outcome was linked to its own trial

Before opening the archive workbooks we specified a second test using linked records if available. We scanned every distinct cutoff, including values above one hour, granting every one-hour observation any later time. At 180 mg/mL, every cutoff misses at least **4 of 25** assigned outcomes. Two other trials have no assigned next form. Including them as correct predictions still gives at least 4 of 27. At 80 mg/mL a cutoff fits all 40 records. These are sharp bounds on these records. A cutoff beyond one hour can attain the four-error lower bound under favorable assignments to the censored times.

Across both held series the best cutoff compatible with the extreme-condition histogram counts misses **6 of 65** assigned outcomes (9.2%). A 100-second cutoff attains this value. Allowing any cutoff, even one inconsistent with the extreme-condition counts, reduces the bound to 5 of 65. Thus even the linked version of the pooled comparison misses the planned 10% target. The concentration-specific four-error limit and the comparison of paired and unpaired data are the results supported here.

The errors at 180 mg/mL occur on three of the five acquisition dates. Even if a separate cutoff is fitted on each date, the minimum numbers of errors are 1, 0, 2, 0 and 1 in date order. On 9 April 2024, with nine assigned outcomes, two disjoint pairs still force mistakes after every lifetime can move independently between one third and three times its recorded value. The upper bounds for the two gamma times are 450 and 886.5 seconds. The lower bounds for the two alpha times are 933.3 and 1,000 seconds. This date is absent from both discovery conditions. Removing every held date also present in discovery leaves at least 4 errors among 57 assigned outcomes at recorded times, even with an unrestricted common cutoff.

## Checks and limits

We counted disjoint reversed pairs in a second implementation, starting again from the native worksheet XML. This gives the same four-error lower bound at 180 mg/mL. A single wrong form assignment can reduce that bound by at most one, since one reassignment can repair at most one of four disjoint pairs. In the 80 mg/mL control, exchanging two early alpha labels with the two late gamma labels creates two forced mistakes. The source workbooks and the paper differ by two gamma outcomes at 240 mg/mL. Both held series agree with the paper. The 9 April comparison uses no discovery outcomes.

The result rules out an exact lifetime threshold for these identified outcomes. Lifetime can still affect the *probability* of the next form. A date can contain several acquisitions and the archive gives no complete solution-batch genealogy. We give finite-record timing and label bounds. Population error rates, the identity of the first microscopic nucleus and a salt-specific causal mechanism remain unresolved. A physical follow-up would record facet area and the site where each second form first appears. At 180 mg/mL, test whether the exposed beta surface predicts the next form among trials with overlapping lifetimes. Separate solution preparations and randomized salt order would permit a batch-level transfer test.

## Reproduce

Python 3 and its standard library suffice. The input manifest pins the four public files. On the pilot the acquisition command runs under the material-order download lock. Run from this package directory.

```sh
python3 files/fetch.py inputs
python3 files/score.py inputs
python3 files/audit.py inputs
```

The two outputs must match files/scores.txt and files/audit.txt. The author reruns used files/run.sh for a network-isolated, one-core computation with a 1,500,000 KiB address-space limit. Each trial contributes one record. The two independent code paths and repeated runs form an author check. AI research and writing by OpenAI Codex, GPT-6, responsible pilot role material-1.
