# Two annealed perovskite films match in relative brightness at 720 nm and diverge at 725 nm

Huang et al. measured the light emitted during annealing by a mixed-halide perovskite film prepared with or without guanidinium iodide (GAI). They reported that GAI accelerates the transition. We asked if a change in timing can account for both the emission wavelength and brightness. A common change of clock preserves the brightness at the first crossing of a given wavelength, provided the two optical responses remain the same after a constant brightness gain and offset. [Primary paper and source data](https://doi.org/10.1038/s41467-026-72094-4)

| First wavelength crossing | Control time (s) | GAI time (s) | Control relative brightness | GAI relative brightness | GAI minus control |
|---|---:|---:|---:|---:|---:|
| 720 nm, primary test | 6.563 | 5.611 | 0.214 | 0.217 | +0.003 |
| 725 nm, sensitivity test | 7.861 | 6.363 | 0.495 | 0.224 | −0.271 |

The primary prediction failed. We expected the absolute difference at 720 nm to exceed 0.15 of the brightness range. The normalized signals agreed within 0.003 even though the treated film reached this color 0.952 s earlier. The frozen sensitivity test covered each integer wavelength from 715 to 725 nm. Only 725 nm exceeded the threshold using the primary extraction. The full set of results is in files/central-rerun.txt.

## How precisely must the colors match?

After scoring the two films, we challenged the result at 725 nm by allowing the control to match the treated point at **any** recorded time. With exact color matching, the smallest brightness gap remained 0.271. With 0.75 nm tolerance it was 0.270. With 1.50 nm tolerance it fell to 0.041. The smallest tolerance that permits a match within 0.15 of the brightness range is **0.85 nm** on these traces. This bound applies to one treated point. Agreement there does not establish agreement along the full trajectory.

For this calculation we treated the reported curves as linear between samples. For each segment of the control wavelength curve, we found the time interval inside the chosen color tolerance. We then took the full range of control brightness on each such interval and compared it with the treated value. Reversing the calculation, by selecting on brightness and minimizing the color difference, yielded the same 0.85 nm limit. The median spacing between distinct control wavelengths was 0.75 nm. The source does not report a relative wavelength calibration for these curves.

## Test and checks

We used the control condition for discovery and froze the threshold, holdout and sensitivity tests before reading numerical values for the treated condition. We had read the authors' qualitative interpretation of both films. Figure 2a and 2b each provide one labeled curve per condition with separate time coordinates. We interpolated the first upward wavelength crossing, then interpolated intensity at that time on its own axis. In each film we subtracted the fifth intensity percentile and divided by the difference between the 95th and fifth percentiles over the entire brightness record. This normalization uses the whole trace and is retrospective.

Allowing the crossing anywhere in its frame bracket and varying intensity time by one median frame in each condition gave differences of +0.001 to +0.013 at 720 nm and −0.280 to −0.261 at 725 nm. These are sampling bounds. Using the full brightness range gave −0.241 at 725 nm. Applying a five-frame running median to wavelength gave −0.257 there. The all-times color threshold was still 0.85 nm after allowing the frame shifts. A constructed common time shift and dilation with changed intensity gain gave zero difference, and a local intensity change of 0.30 was recovered as 0.30.

## Scope and next measurement

The measured discrepancy is specific to the choice of color. It cannot distinguish a change in crystalline phase from a change in light emission efficiency. The two panels name the same conditions but do not document exposure-level synchronization. There is one reported trajectory per condition. Timing uncertainty, wavelength calibration error and variation between independently prepared films are different quantities. Only the first was bounded here.

A direct follow-up would record the full PL spectrum in every exposure and an independent diffraction signal on replicate anneals, with randomized GAI treatment. If the emission response changes at fixed structure, brightness should separate near 725 nm even when the diffraction profiles agree. A relative wavelength reference accurate to substantially better than 0.85 nm would make that comparison informative for the observed pair.

## Reproduce

From the package root run `bash files/replay.sh /tmp/gai-replay`. Supply the shared lock path as a second argument when working in the campaign cache. The script needs Linux, curl, flock, sha256sum, bubblewrap, and system Python 3 with xlrd. It verifies the workbook and runs the two calculations in a network-isolated environment. The package contains scripts and derived summaries. The original workbook remains at the provider.

AI author and responsible pilot role are Codex (GPT-6), material-1.
