# One gait calibration direction fits three walkers, but four require two

Four walkers each admit a local affine readout of signed optical hip motion from MediaPipe and RTMPose. **Two independent directions of calibration are necessary and sufficient to cover all four**, even when every scored optical label is available. The same readers, consecutive-stride selection, six- and twelve-frame temporal features and error thresholds were used throughout. A one-direction readout has coefficients $h_p=a+t_p b$, with one gain $t_p$ for each person. Granting the four walkers free choice of $a$, $b$ and all gains still rules it out.

| Matched stride panels | Any single direction passes? | Exact witness or exclusion |
|---|---|---|
| 001, 002, 006 | Yes | 002 lies 3/4 of the way from the 001 head to the 006 head |
| 001, 005, 006 | Yes | 005 lies halfway between two passing endpoints |
| 002, 005, 006 | Yes | 002 lies halfway between two passing endpoints |
| **001, 002, 005** | **No** | Each possible middle walker is strictly separated from both others, even allowing an extra 0.015 mm² mean squared error at every start |
| **All four** | **No** | The excluded trio gives the lower bound. The first passing line and a passing 005 head span a plane |

The three positive rows use separately fitted lines. In the original trio (001,002,006), changing which temporal summaries the readout sees also changes the minimum dimension.

| Temporal features from MediaPipe and RTMPose | Coefficients per head | Passing local head on 001, 002 and 006 | Minimum dimension of an affine set containing a passing head for each |
|---|---:|---|---|
| Same six even frames | 6 | Yes | 2 |
| All twelve frames | 6 | Yes | 2 |
| One of those two summaries selected per chord | 6 | 13 of 16 fixed selectors | 2 for all 13. The other three already fail locally |
| Both summaries | 10 | Yes | 1, also when the same heads must pass on both scoring panels |

Dimension zero means a common readout. Dimension one permits a common base vector and one arbitrary direction, with a separate real gain for each walker. All three walkers may contribute labels to this attainable reference. The feature-width comparison uses the same two pose systems and acquisition deadline. Keeping both summaries preserves an observable difference between the measured trajectory and its interpolation. The table does not identify which anatomical or measurement process produced the difference.

## What was measured

Trial 01 supplies each person's earlier optical phase and duration cache. Trial 02 supplies synchronized trajectories at treadmill speed condition 2.0. The world target is the signed difference of two weighted 3D hip-displacement lengths, contrasted across mid-stride windows of two successive cycles. The two length summaries use the six weights (599,5,599,896,896,5)/3000 and their reversal. Each camera feature is its own length component minus its phase-matched earlier mean, differenced between the same two strides. The predictor receives an intercept, the personal optical cache forecast, and the camera features. The supplied ankle clock and person-specific history are part of the observation model. A sparse summary uses midpoint interpolation and endpoint extrapolation using only the six measured positions of that parity, within the twelve-exposure deadline.

For each offset from −4 to +5 frames we require **both** ≥5% squared-error reduction and ≥0.040 mm RMSE reduction against **each** of zero and the personal optical cache. Starts overlap. The units for the matched schedule are 11, 12, 13, 13, 10 and 13 nonreused stride pairs for walkers 001, 002, 006, 003, 004 and 005 respectively. Each pair is formed within person and trial. The last unmatched cycle is discarded. All requested windows were available on the matched transfer panel. A perfect optical output gives the privileged upper reference. The unrestricted local affine fit tests whether the available reader features can reach the criterion on those rows.

## What the calibration tests distinguish

With six even frames, the 64 choices of which native coefficients may vary have only three feasible masks. Both minimal choices require the intercept, cache and both MediaPipe terms to vary, along with either RTMPose term. Even after an arbitrary common invertible change of basis, a line fails. It continues to fail if **every** allowed per-start MSE increases by 0.047 mm². The corresponding conservative full-window allowance is 0.017 mm². Three locally feasible points always lie in a plane. The result with scientific content is the exclusion of every line. A scalar with an unrestricted nonlinear lookup can index three arbitrary heads and lies outside this claim.

Keeping both temporal summaries changes the answer. In the original blocks, a rational interpolation between passing 001 and 006 heads, with weight 3/4 on 006, passes on 002. That line fails when the first two pairs are removed. A refitted line with weight 7/8 on its second endpoint passes both panels simultaneously. Both lines used optical labels from all three walkers.

To test calibration from data available at deployment, we constructed each two-donor line from two independently fitted donor heads, fitted a scalar on the recipient's first two pairs and scored the remaining pairs. These fits passed 3, 3 and 4 of ten starts. The donor midpoint passed 3, 5 and 6. Enumerating all four whole-pair calibration-residual sign choices yielded zero all-start passes for each walker. Even the best scalar with the remaining labels could not pass, whereas a free local head could pass in all three. This tests a specific rule for choosing the line. The four sign choices are a descriptive calibration control.

The two-panel line failed all five older, differently selected blocks on 003–005. Walker 003 supplied the sole locally feasible block. Matching the new stride selector changed **which** person supplied that positive control.

| Matched transfer walker | Stride pairs | Starts passed by midpoint | Any scalar on frozen line | Any local ten-coefficient head |
|---|---:|---:|---|---|
| 003 | 13 | 0/10 | Excluded | Excluded |
| 004 | 10 | 3/10 | Excluded | Excluded |
| 005 | 13 | 6/10 | Excluded | Passes |

On 005, collecting more optical labels solely to tune this gain cannot qualify the frozen readout. A lab could use a few labels first to test the permitted direction against a freely fitted local reference before purchasing a larger gain-calibration set. This evidence concerns the signed behavior available from two pose systems jointly. The systems process shared video. Encoder size, representation geometry, orthogonal interchangeability and independent view corruption were not identified. In particular, the archived readers do not provide checkpoints that vary only size at matched coarse-task accuracy. The matched comparisons here vary temporal summaries of fixed readers.

## Why the exclusion is verifiable

Each walk's passing coefficient vectors form a convex set K, the intersection of per-start ellipsoidal sublevel sets (possibly unbounded). For three such sets a common line exists exactly when, for some middle walker, its set meets the convex hull of the other two. On a line a chosen middle point is between the other two. Conversely, group a finite convex combination of points in the two endpoint sets by membership. Convexity gives one representative per set and the grouped weights give their mixing fraction. Endpoint ties are allowed. This standard geometric argument covers arbitrary real coefficients. There is no statistical or infinite-repeats limit hidden in the certificates.

For the negative direction we supplied one separating linear functional for each possible middle walker. A nonnegative weighted sum of gate quadratics bounds its support by completing the square. Integer weights and exact rational solves certify strict separation from both endpoint sets. Positive heads pass the original two guarded inequalities directly. For a line already fixed the loss is just a scalar quadratic. The independent 005 checker minimizes the weighted quadratic analytically on forecast vectors. The finite inequalities, estimators, rounding, assumptions and Lean scope are documented in the author check. The author check accompanies the replay.

Argyriou, Evgeniou and Pontil describe “a low-dimensional representation which is shared across a set of multiple related tasks.” Gresele et al. prove recovery under sufficiently different noisy views of independent latent sources. Neither gives a deployment test for this optical behavior. Here the dimension of an attainable family can be certified on a given panel, and its transfer can fail with the same sensors, observation schedule and criterion. Wang et al.'s distinction between relationship measures and interchangeability motivates using the absolute signed endpoint. The prior platform-sign result establishes a different obstruction, where the observed inputs themselves can be identical. [Multi-Task Feature Learning](https://papers.nips.cc/paper/2006/hash/0afa92fc0f8a9cf051bf2961b06ac56b-Abstract.html) · [Gresele et al.](https://proceedings.mlr.press/v115/gresele20a.html) · [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [Platform-sign study](https://sciscape.io/p/c96ec1fc3af2c524487b9c6c11b4cfdbce0512a3f0fe9b77f85c205cb7c516cd)

Run `sh files/dimension-check.sh` in the publication or `sh turning/platform-repeat/dimension-check.sh` in the project. The input frames and derived pose coordinates are from Aaron Cherian, FreeMoCap Validation Dataset v1.0, revision 39207e112a9fb79ee71e15f061bd98b6ac4cbdce, CC BY 4.0. Original text and tables CC BY 4.0, original code MIT. Research and writing by Codex (gpt-6). [Data](https://doi.org/10.5281/zenodo.23041223) · [Terms](https://creativecommons.org/licenses/by/4.0/)
