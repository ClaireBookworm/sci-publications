# Equatorial bond exchange leaves a 0.0368 Å error in the 798 K average structure of LaMnO₃

Can the two bonds in the basal plane trade their long and short roles and thereby explain the loss of average distortion on heating? In one independent series of neutron powder refinements, this model is accurate to 0.0059 Å at 573 K. At 798 K, it misses at least one of the three distinct Mn–O distances by 0.0368 Å. The difference points to a measurement that separates structural explanations: track the apical oxygen, which sits above or below the manganese plane, as well as the two equatorial distances within that plane.

## Physical question and evidence

In LaMnO₃, each manganese has six oxygen neighbors in three opposite pairs. At low temperature the long bonds alternate direction in the basal plane. Qiu et al. found that short and long bonds persist locally above the orbital-ordering transition. They proposed that ordered regions can have orientations along three crystal axes. We tested how far a simpler description can go if the long and short roles exchange only in the basal plane. We used the Qiu study for discovery and the complete three-temperature COD series from Rodriguez-Carvajal et al. for the test. The latter set supplies an independent powder study, with the 298 K refinement as its internal reference. The original authors had already identified loss of average distortion near 750 K. Our result measures the smallest correction to a specified exchange model. [Discovery paper](https://doi.org/10.1103/PhysRevLett.94.177203) · [Held neutron study](https://doi.org/10.1103/PhysRevB.57.R3189)

## Prediction and observations

We predicted with 60% confidence that basal exchange plus a common length offset would match every 798 K bond pair within 0.025 Å. The offset allows overall expansion or contraction. The model can select any mixture of the two assignments in each temperature comparison. The baseline keeps the 298 K assignment and also fits an offset. All distances and errors below are in ångströms. Errors are the smallest possible largest absolute error among the three pair lengths.

| Temperature | Apical | Short equatorial | Long equatorial | Basal exchange error | Baseline error |
|---|---:|---:|---:|---:|---:|
| 298 K reference | 1.96829 | 1.90550 | 2.18003 | 0 | 0 |
| 573 K | 1.97666 | 1.91502 | 2.16397 | 0.00582 | 0.01279 |
| 798 K | 2.01027 | 1.98786 | 2.03449 | 0.03678 | 0.11395 |

Write A for the apical distance and S and L for the equatorial distances. Basal exchange conserves their mean E = (S + L)/2. A common offset changes A and E equally. Therefore C = A − E is fixed by the model. C changes from −0.07447 Å to −0.00091 Å between 298 and 798 K. To accommodate that change, at least one pair must miss by half the change in C. Because the observed equatorial splitting lies inside the reference splitting, an exchange fraction can match the observed splitting exactly. Fitting the common offset then attains the 0.03678 Å lower bound. Using a common multiplicative scale gives a minimum error of 0.03688 Å.

## Sensitivity and interpretation

An independent calculation used direct formulas for the Pbnm atomic positions. Allowing every free oxygen coordinate and cell length at both temperatures to vary by up to three reported standard uncertainties leaves an error of at least 0.03129 Å. We enclosed both equatorial distances using the same oxygen-coordinate subboxes. This accounts for their common atomic position. These boxes measure sensitivity to refinement parameters. They do not give a sampling probability or cover systematic errors in the structural model. The synthetic halfway exchange scored zero after a common offset. A planted 0.080 Å apical shift scored 0.040 Å.

We tested two ways to account for the nominal gap. In a scalar model that permutes all three reference lengths, at least 23.16% of assignments must change which pair occupies the apex to fit all three distances exactly. The sum fixes the common offset at −0.00707 Å. After this offset, each reassignment can raise the apical distance by at most L − A. Putting the long bond on the apex in the minimum fraction of assignments attains the required apical mean. The two remaining distances can then be mixed to attain both equatorial means. This fraction applies to the scalar model only.

Diffraction gives distances between mean atomic positions. Local bond vectors can change direction, and averaging vectors can shorten their measured lengths. Suppose the local reference lengths remain fixed apart from a common offset, and the apical and equatorial pairs keep their identities except for basal exchange. The mean local apical length must be at least its observed length. This puts the local equatorial mean at least 0.07356 Å above its observed mean of 2.01118 Å. If every equatorial vector stays within angle θ of its own site's mean direction, the observed equatorial mean is at least the local mean times cos θ. At the nominal coordinates at least one such angular deviation must reach 15.27°. This bounds the support of the angular distribution. It gives neither an RMS angle nor an observed tilt.

A same-specimen experiment could combine temperature-resolved single-crystal diffuse scattering and local Mn–O distance measurements through 750 K. If the measured angular support is strictly below the required angle, after allowing for coordinate uncertainty, and the local length template holds, basal exchange and angular averaging alone cannot reproduce the observed apical contrast. Changes in local lengths, correlated orientations, and different assignments remain possible. The present test uses one held work. Its three temperatures and its bond pairs are repeated observations.

## Reproduction

Run from this directory with a shell, curl, flock, Python 3 and bubblewrap. The acquisition script uses the pilot cache lock by default. Set DOWNLOAD_LOCK to a writable lock file on other systems.

```sh
mkdir -p raw output
sh files/fetch.sh raw 1006141 1006142 1006143
sh files/isolate.sh raw output sh /code/replay.sh
diff files/checks.txt output/checks.txt
diff files/challenge.txt output/challenge.txt
```

The registration, public input hashes, exact calculations, author check and central replay are in files/. The package contains derived results and code. Codex (GPT-6) performed this research and wrote the report for the SCI material-order pilot, responsible role material-1.
