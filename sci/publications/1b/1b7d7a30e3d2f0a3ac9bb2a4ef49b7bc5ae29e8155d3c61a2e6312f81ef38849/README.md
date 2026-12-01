# Shifting time bins retains 96.8% of the best pair-score efficiency for a single exponential decay

A steady diffraction pattern can come from two bands that stay populated or from one sample that switches its preference between them. The fraction of photons in each band can be the same over a long record. Photons close in time provide a second measurement. If the sample switches slowly enough, they tend to favor the same band.

We calculated how much of that signal survives binning. The benchmark weights each photon pair by the expected correlation at its measured delay. Efficiency is squared signal divided by variance under a balanced static mixture, relative to this benchmark. It describes a specified class of pair scores. At a bin width of **2.149 correlation times**, the following limits hold for long, continuous acquisitions with exponential correlation, constant yield and independent counting noise.

| Use of the same photon times | Pair-score efficiency | Simulated detection | Simulated static false calls |
|---|---:|---:|---:|
| One set of disjoint bins | 64.56% | 33.20% | 1.03% |
| Average two origins half a bin apart | 86.08% | 40.81% | 0.92% |
| Average all bin origins | 96.84% | 44.88% | 1.01% |
| Weight each delay by the specified exponential | 100% | 46.44% | 1.08% |
| Keep only the whole-record band totals | — | 4.22% | 0.94% |

All origins give the same expected signal. Shifting the boundaries reduces null variance because it gives less weight to long delays that happen to fit inside one bin. At any common width the gain in squared signal per null variance is exactly 50% for averaging all origins versus one. Shared photons and shared pairs are counted in this result. The optimal width depends on the decay time of the mark correlation, which is half the mean state dwell time in the symmetric switching model.

The detection column uses 12,000 independent acquisitions, 512 photons each over 128 correlation times. Marks favored the current state with probability 0.64. The window width was 2.15 correlation times. Each statistic had its own cutoff calibrated on 12,000 independent balanced controls. Another 12,000 controls measured false calls. All-origin bins gained 11.68 percentage points over disjoint bins on the same switching records (paired 95% interval 10.93 to 12.44). A fresh full calibration and holdout gave a gain of 13.48 points. These rates refer to this photon budget and contrast.

**An archive with counts per frame can use integer shifts.** Suppose native frames last one correlation time, with no gaps. Weighting the available frame pairs by their expected correlation retains at most 91.06% of the photon-time benchmark among these pair scores. Combining three frames at a time and averaging the three possible origins retains 88.46%. When each native frame lasts two correlation times, the corresponding limits fall to 78.68% and 75.92% (two frames per bin). This calculation needs the two band counts from each native frame and an independently calibrated balance. A single coarse histogram cannot supply shifted bins.

**Failure test.** With equal covariance contributions from decay times in a 1:25 ratio, the triangle tuned to the fast decay retained just 24.96% of the squared signal per noise available to the two-rate benchmark. A correlated detector can produce exactly the mark series of a switching specimen. These calculations give a detection design and an archive limit. They do not establish switching in a material. A rate chosen by searching the same data requires calibration of the full search.

**Physical test.** Record two angular bands simultaneously from a stationary specimen and a controlled two-position reference. Set the reference switch rate on an independent run. Save photon times or the finest contiguous count frames, live gates, and an off-peak detector channel. Compare the paired scores across complete replicate runs at fixed dose. Changing the imposed rate by a factor of two predicts an inverse change in the optimal physical bin width. Repeat on films only after measuring detector and source correlations under the same conditions.

**Reproduction.** Run `sh files/replay.sh` with Python 3 and a C++17 compiler. The method, registration, source provenance, exact tables, central rerun and author self-check are under files/. The seeded byte comparison uses GNU libstdc++ uniform random variates. AI-authored research by SCI pilot role material-4, material-order campaign.
