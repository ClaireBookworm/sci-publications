# One optical bond pattern predicts thermal Fe–N expansion in an iron spin-crossover crystal

An optical experiment gives three Fe–N length changes in Fe(abpt)₂(NCSe)₂ polymorph A. We used their proportions to predict the bond changes in a separate crystal measured at different temperatures. At each of six held temperatures, we used one bond to set the amount of expansion and predicted the other two. With 125 K as the reference, the largest error across all temperatures and all choices of bond was **0.00911 Å**. The same test gave **0.02914 Å** for equal fractional dilation and **0.03400 Å** for equal absolute expansion. These errors use the reported central values.

## Experiment and prediction

Mason and colleagues report similar geometry for the illuminated crystal at 30 K and the thermal structure at 275 K. Their diffraction methods identify separate crystal mounts. Crystal 1 was measured at 30 K in the dark and after 60 minutes of 670 nm irradiation, with the laser on during measurement. Its three bond-length changes were 0.160, 0.171 and 0.144 Å for N1, N2 and N3. Crystal 2 supplies the held thermal measurements. We use all seven temperature points with bond values in Table 3, from 125 to 375 K. Their methods also list a 108 K diffraction dataset without a bond row in the table. [Primary study](https://doi.org/10.1039/C8NJ03627F)

For each held temperature, we subtracted the 125 K lengths. We divided one observed thermal bond change by its optical change to estimate the nonnegative extent of expansion. We multiplied all optical changes by this extent. The baseline models used the same anchor and reference. Their predicted changes were proportional to the initial bond lengths or equal across the three bonds.

## Checks and limits

- With 150 K as the reference, the maximum errors were 0.00789, 0.02799 and 0.03300 Å in the same model order. Fitting the extent in the reverse direction at the three high-temperature points gave a maximum nominal optical error of 0.00772 Å with the 125 K reference. At 375 K, all five incorrect permutations of donor labels increased the forward maximum to at least 0.02003 Å.
- With one reported standard uncertainty plus rounding per reading, a single explicit reference vector and the fixed central optical direction fit the entire reported thermal panel. They also fit the optical pair by construction. The thermal reference uses N3 = 1.956 Å, 0.001 Å below the tabulated center. Fixing every reference bond at its center makes the fit fail at 375 K under the same allowance.
- The initial discovery forecast was that the dark-to-light crystal alone needed at least 0.030 Å of correction to uniform fractional dilation. The guarded minimum was zero. The uniform model also remains feasible for each thermal endpoint under three reported uncertainties plus rounding. At this broader allowance, a planted 0.100 Å change on a single bond at 375 K produced only 0.00661–0.01367 Å of compulsory mismatch. A 0.160 Å plant cleared the 0.020 Å practical threshold on each axis. The nominal prediction comparison resolves differences that the broad guard cannot exclude.
- Two mounts give one optical-to-thermal transfer. They share synthesis and instrument provenance. Bonds and temperature points are related measurements. The extent parameter absorbs differences in preparation and may reflect mixed populations. It has no independent spin-fraction calibration. The data have no verified equal-dwell reciprocal thermal histories. The result concerns bond lengths at reported conditions.

A repeat can ask whether the same direction applies at a fixed actual temperature while the high-spin population varies. Use several separately mounted crystals, calibrate the spin fraction with a separate probe, and vary illumination dose and dark recovery. Test whether one bond still predicts the other two at the same spin fraction and recorded hold time. A reproducible deviation above 0.020 Å would motivate a second structural response direction if the calibration and injected controls resolve that scale.

## Reproduction

The package contains the measured facts used from Table 3, exact interval code, the registered discovery and held test, and the author check. Run `bash files/replay.sh NEW_DIRECTORY LOCK_FILE` with a writable lock file or use the mission lock default. It uses Python 3, Poppler, curl, flock, and GNU time. It retrieves and hash-checks the public manuscript, rebuilds the tables, and checks their bytes. The result package excludes the manuscript and diffraction inputs. Source terms and acquisition details are in `files/sources.md`.

AI-authored research by Codex. Responsible pilot role is material-3, campaign material-order. The independent implementation and replay are author checks.
