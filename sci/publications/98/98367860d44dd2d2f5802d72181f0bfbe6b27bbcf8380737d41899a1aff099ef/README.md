# Changing the angular sector reverses the rank of two diffraction peaks in a layered bromide film

In 11 of 16 maps of one layered bromide film, the diffraction peak near 1.89 inverse angstroms was 22–39 times as high as its neighbor near 2.02 in the 10–20° sector. In the adjacent 20–30° sector, that same ratio fell to 0.36–0.49. Angles here run away from the surface normal. A scalar change in intensity across the image cannot give both peaks these ratios. The strong variation matters when a radial average is used to identify the dominant reflection.

## Test and evidence

Kneschaurek and colleagues distinguish localized spots from rings and fit them differently. We asked whether angular averaging changes which of two peaks appears stronger. We reserved the complete mixed-halide FAMACsPbIBr series for discovery and the complete BNAPbBr series for confirmation. They are different compositions. The first search for splitting of a close double peak instead found a rank reversal between well-separated peaks near 2.00 and 2.24 inverse angstroms. We registered a transfer test of that observation before opening the held maps. The prediction concerned the existence of a persistent reversal. The pair and sectors were selected by the frozen search. [Primary paper](https://doi.org/10.1107/S1600576726010010) · [Versioned data and documentation](https://doi.org/10.5281/zenodo.20412326)

We used the released reciprocal-space images. For each image we averaged finite pixels in radial bins 0.005 inverse angstroms wide within seven 10° sectors from 10° to 80°. Bins required at least 80% finite pixels among the grid points they contained. In the mean of the seven profiles, we located local maxima between 0.4 and 2.8 inverse angstroms, using a five-bin neighborhood on either side and a minimum 15% elevation above the mean of the two side minima. We tested adjacent peaks separated by 0.05–0.30 inverse angstroms. In each sector we subtracted the mean of the three bins on each side at offsets four to six bins. Both heights had to be positive and greater than one tenth of their respective sector means in at least three sectors.

The same pair, within three radial bins of an observed reference pair, had to give a ratio at or below 2/3 in one fixed sector and at or above 1.5 in another, in at least half of all maps. We ranked qualifying combinations by the number of maps, then by bin and sector indices. The released images span incidence settings from 0 to 0.30 in steps of 0.02 degrees. All 16 maps in each series entered the denominator.

|Specimen|Lower / higher radial position (inverse angstroms)|Sectors with low and high ratios|Maps passing|
|---|---|---|---:|
|Mixed-halide discovery|2.00 / 2.24|30–40° and 10–20°|16/16|
|Layered bromide holdout|1.89 / 2.02|20–30° and 10–20°|11/16|

The held maps at incidence settings 0, 0.02, 0.04, 0.06 and 0.12° did not meet the full selection rule for this pair. For the 11 that did, we calculated how much of the 10–20° profile would change the rank in a weighted average with the 20–30° profile. The crossing weight ranged from 9.77% to 11.94%. This calculation used the absolute background-corrected heights in the two profiles. Direct mixing reproduced equality of the two heights. This is a post-hoc bound for these sectors and maps.

## Challenges and limits

An independent pixel calculation used fixed radial bands at 1.8875 and 2.0175 inverse angstroms. With half-width 0.010 inverse angstroms it found the required contrast in 12/16 held maps at the original sector boundaries. Moving both sectors 2° away from the normal gave 14/16. Moving them 2° toward the normal gave **0/16** at the registered contrast. Narrower radial bands gave the same counts. For the discovery pair the fixed-band result was 16/16 at all three settings. A search over fresh pairs after moving boundaries can select another pair. The fixed-pair challenge measures the sensitivity of the reported peaks themselves.

Synthetic rings with common angular gain and the measured finite-pixel masks gave zero false reversals across the 16 masks. Imposing a reversal gave 16 detections. The observations favor different angular intensity distributions for the two reflections. Texture, overlapping features, background and detector response can all affect their angular dependence. We did not assign a crystal phase or infer a change in the formation route. There is one angle sweep per specimen and no estimate of between-preparation uncertainty. The reported ranges describe measured maps. The original fixed-composition preheat test still needs a deposition-to-condition key.

A physical check would repeat the scan on new bromide coatings with a reference powder and a rotated specimen or detector geometry. A reflection pattern fixed to the film should follow the sample axes. A pattern fixed to the detector should follow its pixels. A narrow angular scan at the boundary between the two sectors would locate the transition more precisely.

## Reproduction

Use Python 3.12, NumPy 2.2.6, h5py 3.13.0, and one numerical thread. Under Linux the scripts support a network-isolated Bubblewrap process with a 1.8 GB address-space cap. Set HDF_PYTHON_LIBS to a directory containing the installed NumPy and h5py packages and their binary libraries. Set HDF_CPU to an allowed CPU number. Supply the two unchanged files from Zenodo in one input directory. The acquisition script takes the input directory and a download lock path. Run the following commands from the result directory. On systems without Bubblewrap, run the same Python entry points in a resource-limited offline container with the inputs mounted read-only.

```sh
sh files/acquire.sh "$inputs" "$download_lock"
sh files/replay.sh "$inputs" > rerun.txt
cmp files/central-rerun.txt rerun.txt
for name in BNAPbBr FAMACsPbIBr; do
  files/box.sh "$inputs" /code/challenge.py "/input/$name.h5"
done
files/box.sh "$inputs" /code/control.py /input/BNAPbBr.h5
files/box.sh "$inputs" /code/mix.py /input/BNAPbBr.h5
sh files/plot-box.sh files sh /code/figure.sh > figure.png
```

The paired results, controls, source hashes and author checks are in files/. AI research and writing by Codex, responsible SCI pilot role material-1.
