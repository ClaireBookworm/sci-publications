# Nearest-grain switching agreement differs between two CsPbBr₃ thermal-cycle maps

After a cesium lead bromide film is heated and cooled, some grains recover their earlier domain orientation and others switch by 90°. Li and colleagues observed clusters of switched grains and proposed that nearby grains interact mechanically. We asked whether the nearest marked grain predicts a grain’s state better than expected from the fraction switched in its field. A large excess in the discovery image fell to 4.2 percentage points in a second, withheld image. The difference between the fields survives small errors in the position of every grain center. [Primary study](https://doi.org/10.1021/acs.nanolett.6c04606)

## Results

| Whole published field | Interior marked grains | Switched | Same state as nearest | Random-label mean | Excess agreement | One-sided permutation p |
|---|---:|---:|---:|---:|---:|---:|
| Fig. 4F, discovery | 31 | 11 | 28/31 (90.3%) | 52.7% | 37.6 points | 0.00030 |
| Fig. 4G, withheld | 55 | 19 | 32/55 (58.2%) | 53.9% | 4.2 points | 0.335 |

The registered prediction was at least 15 points of excess agreement in each field. In F, 10 of 11 switched grains had a switched nearest neighbor. In G, 8 of 19 did. Always predicting the majority state would give 64.5% and 65.5% correct in F and G, respectively. These figures describe the marked sites in each image. A permutation probability tests the exchangeability of labels in that one field.

## How much the result depends on the map

- **Field boundary.** Including visibly clipped grains raised the excess to 41.7 points in F and 13.9 in G. For G this changed the one-sided permutation probability to 0.041. Holding label counts fixed in each of four image quadrants gave interior excesses of 35.4 and 4.0 points.
- **Center placement.** We allowed every interior center to move by up to two integer pixels on each axis. For all such placements, F retains at least 26/31 agreements and G permits at most 42/55. After subtracting the field-specific baselines, F still exceeds G by **at least 8.75 points**. This bound keeps the identities, labels and edge flags fixed.
- **A threshold can change at one pixel.** A supplied set of one-pixel shifts raises G to 38/55 agreements, or 15.15 points above its baseline. We verified that 38 is the maximum under that constraint. The observed coordinates miss the 15-point target. The image supports a field difference more securely than a hard pass/fail classification for G.
- **Control.** On the same 55 interior positions in G, assigning the same 19 switched labels to the leftmost grains gave 90.9% agreement, 37.0 points above chance. The procedure can detect a spatially coherent pattern at this field size. It can also respond to a broad strain gradient.

## Measurement and scope

We recorded one center for every separately outlined colored polygon in Fig. 4F and G and flagged polygons cut by the image edge. We froze F before viewing its colors, then froze the test for the whole G field before viewing its colors. A query and its neighbors all had to pass the same inclusion rule. We used Euclidean distance within each map and divided a vote equally among tied neighbors. The comparison used the analytical expected agreement and 50,000 permutations that kept the switched count fixed. The code also tests random center shifts, each single-site deletion and two synthetic patterns with known scores. [Versioned map source](https://arxiv.org/abs/2609.30486v1)

F and G display different fields. Their sample identities and independent cycle histories could not be verified. The photographs contain unmarked grains, and the nearest marked center can lie across one of them. The paper reports an aggregate count of 121 grains. These two transcriptions cover 103 visible polygons, of which 86 are interior. Each polygon count depends on the visible outlines. The center-error bound leaves segmentation and visibility errors open. The data settle how well this rule transfers between these two images. The strength of elastic coupling across independently cycled films remains open.

A follow-up experiment can distinguish direct contact from a shared strain field. Before heating, map grain boundaries, crystal orientation and local strain across independently prepared films. After cooling, score every trackable grain with the analyst blinded to its neighbors. Compare touching pairs with non-touching pairs matched in distance, orientation and strain. Direct coupling predicts extra agreement across shared boundaries after matching. Hold out whole films.

## Reproduce

The package contains measured points, the frozen plans, scripts, coordinate witnesses and expected outputs. Python 3 with its standard library suffices to replay the scores, sensitivity tests and independent checks. From the package root run the following command.

~~~sh
sh files/replay.sh replay
~~~

See files/source.md to recover the original figure and inspect the points. Run the following command on the extracted page-6 image to check all center colors.

~~~sh
python3 files/audit-image.py figure-000.ppm files
~~~

The rectangle bound and the witness-generation commands are documented in files/README-method.md. The checks report finite-map quantities. This analysis and report were produced by the Codex AI research agent for SCI pilot role material-1. Li and colleagues produced the underlying microscopy.
