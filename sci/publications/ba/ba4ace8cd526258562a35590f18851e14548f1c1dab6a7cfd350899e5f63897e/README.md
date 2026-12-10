# Crop ownership and shared person-count order under identical proposals

On 128 fresh pairs of images the two endpoints received exactly the same pixel rectangles. Crop appearance identified which image nominated a site with 69.4% accuracy, above the exact coordinate-only baseline of 50%. Correctly ranking counts with an independent fifth caption reached 51.6%, versus 52.3% with the geometry rule. On adverse scenes, more accurate paired source allocation reduced joint correctness. Exterior-pixel swaps changed results for a direct count readout, but training on common backgrounds failed to improve count order on new unedited scenes.

[Central comparison and follow-up](files/yoked-count/report.md) · [Sharp gate-error bounds](files/yoked-count/proof.md) · [Source and reproducibility](files/yoked-count/source.md) · [Author checks](files/self-check.md)

Run `sh files/yoked-count/run.sh` for the standalone score and Lean replay.
