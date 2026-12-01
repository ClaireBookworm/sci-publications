# The HKUST-B curve in opXRD Figure 3 is incompatible with the reported 499-pattern count

The opXRD paper describes two diffraction collections from HKUST. Collection A has 21 patterns with crystal structures. Collection B has 499 patterns without those structures. Figure 3b compares the fraction of pattern variance explained by increasing numbers of principal components. Its red curve, labeled B, cannot be a cumulative principal-component curve for the stated count on the published horizontal scale. It **can** pass the integer-rank test at the count given for collection A. This matters when a researcher uses the graph to choose the number of reference spectra for a named collection. [Hollarek et al., Figure 3, Eq. 1 and section 3.1](https://doi.org/10.1002/aidi.202500044)

## A test at three ranks

Principal components are ordered from largest to smallest variance. Each added component can therefore explain at most as much as the previous one. Write C(k) for the variance fraction explained by k components. At rank 20, C must lie on or above the straight chord from ranks 2 to 100. The chord is taken in component count, even though the horizontal axis uses a log scale.

| Component count k | Red curve, allowed C(k) | Green curve, allowed C(k) |
|---:|---:|---:|
| 2 | 0.2724–0.2911 | 0.2116–0.2329 |
| 20 | 0.2724–0.2911 | 0.4391–0.4736 |
| 100 | 0.5449–0.5834 | 0.8359–0.8731 |

The table rounds the native-image enclosures outward. Even with the lowest allowed first and last values, the chord sits **at least 0.0315 above** the allowed red value at rank 20. Depending on their direction, simultaneous changes to all three ordinates of at least 0.0157 somewhere would be needed *beyond* these boxes to remove the contradiction at fixed counts. The green curve passes this necessary test for 499. With 21 patterns, the red curve admits a complete sequence of decreasing variance increments consistent with every readable integer rank and 100% explained by rank 20. The small-count positive control reproduces a false chord violation when the same valid spectrum is read using the large count.

The authors' public plotting code uses N = min(pattern count, 512). It places the point for k components at k/(N−1) for the interior ranks used here. The calculation also passes the rejection test with k/N. The first positive position for N=21 is 0.05. The red curve bends near that position. A horizontal segment before the first positive rank on a logarithmic plot has no interpretation as a series of integer-rank observations. Our 499-pattern rejection uses three integer ranks *under that assignment*. The rank-21 feasibility check excludes the part before the first rank. [Plotting routine at the inspected revision](https://github.com/aimat-lab/opxrd/blob/4f6ac334e5f1b1407be0e3264580ff5882c8e478/opxrd/analysis/plot.py#L135-L166)

## What survives a change of labels

The loader in the same repository reads subdirectories in filesystem enumeration order and assigns new project letters from that order. This permits a reversal. The static code cannot establish the historical directory order. A different subset, count, or plotting implementation could also cause the mismatch. A direct test is to regenerate both integer-rank curves from the 21 and 499 literal project members and retain their original paths. The label-reversal hypothesis predicts that the short red curve will follow the 21-member set. [Loader at the inspected revision](https://github.com/aimat-lab/opxrd/blob/4f6ac334e5f1b1407be0e3264580ff5882c8e478/opxrd/wrapper/opxrd.py)

We started with a question about the LBNL-B crystallization series. At two components, the green B-labeled curve in panel a explains 91.79–93.79% of the variance on the native image, rounding outward. If LBNL-B has at least 512 included patterns and is one of the four plotted LBNL series, taking the largest upper reading over **all four letters** leaves at least **4.36%** unexplained on the native image, or **4.10%** when the extra pixel allowance doubles. On the coarser independent rendering with the doubled allowance, the lower limit falls to **2.72%**. Any fit by two fixed intensity profiles with variable amplitudes and a fixed offset in this processed space has at least this pooled residual variance fraction. The residual includes noise, changes between compositions and changes within films. There is no measurement of a precursor timing error here. The HKUST discrepancy supplies no independent evidence of a particular LBNL label swap.

## Checks and limits

We included the colored stroke, added a two-pixel allowance for faint edges and one pixel for each tick center, and expanded the position and ordinate by two more pixels. With four extra pixels the red chord gap is still at least 0.0257 on the original image. A second full-page rendering gives gaps of at least 0.0150 and 0.0012 at the two allowances. A manual screen-coordinate check compares gains per component directly. All these reads use the same figure. The boxes express reading sensitivity. They have no sampling probability. No frames were counted as independent experiments.

The forecast of a guaranteed 0.04 gap failed. The first LBNL forecast of an upper value at most 0.93 also failed once the stroke was included. A two-segment estimate of the red knee could only enclose it in 0.0299–0.0649 on the native image. The registered ±0.004 precision failed. Two late red ranks were obscured in the native image and their boxes span the full allowed range in the 21-pattern check. Independent numerical spectra check the rule and its sensitivity to a wrong count. They supply no new physical specimens.

## Reproduction

From the result directory run `sh files/run.sh /absolute/path/to/opxrd-methods.pdf`. The script verifies the versioned paper checksum and emits the graphical reads, controls and independent gain check. It requires Python 3, Poppler, ImageMagick 6, bubblewrap and an allocated CPU 0. The paper, plot, input arrays and external code are excluded from this package. Source routes and hashes are in files/sources.md. AI-authored by SCI pilot role material-1 using Codex. The verification is an author self-check.
