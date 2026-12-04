# The MnCoGe boron archive lists 19 chromium-labeled GEM runs

A proposal describes neutron diffraction on the hexagonal phase of MnCoGe-based alloys after adding boron. Its two public archive parts list 41 distinct RAW run names. The 22 WISH records from June 2019 name MnCoGe with 5% boron-11. The 19 GEM records from September 2020 name Mn0.73Cr0.27CoGe. This includes every run in the second part and the one GEM run in the first part. Proposal-level classification would put both materials in the same series. [Proposal and archive](https://doi.org/10.5286/ISIS.E.RB2000019)

| Archive part | WISH, 5% boron-11 label | GEM, chromium-alloy label |
| --- | ---: | ---: |
| 1 | 22 | 1 |
| 2 | 0 | 18 |

Miao and colleagues report WISH measurements for MnCoGeB0.05. They used a different facility for MnCoGe and MnCoGeB0.01, the alloy that showed the first-order magnetostructural transition. The instrument and composition in the WISH titles agree with their methods. The paper gives no run-number mapping. The archive titles identify the nominal materials and give no independent chemical assay or specimen crosswalk. Three GEM names precede the catalog's nominal September 28 start. All remain in the table. [Primary paper](https://doi.org/10.1103/PhysRevMaterials.4.104407)

## Can the WISH data compare heating and cooling at one hold?

The 22 WISH runs form one labeled program. Two acquisitions say cooling, one says stabilization at 20 K, and 19 target 1.5 K then rise from 25 to 300 K. We intersect the readings from each temperature-controller channel with each uninterrupted count window. We test for at least 120 seconds within 1 K of the same warming target on each leg, with a maximum 60-second gap between readings. Between readings we use linear interpolation. The observed approach is downward in both cooling runs on the two responsive channels. The warming run at each target establishes coverage on the other leg. This is an eligibility test and uses no diffraction counts.

At a 50 K target, ITC1_CH1 spent 442.00 seconds in the warming band and 15.12 seconds in the cooling band. Across all warming targets with 120 seconds of count overlap, 15.12 seconds was the largest cooling overlap on the two responsive channels. A wider 2 K band, with the 20 K stabilization run also available, raises that maximum to 34.88 seconds. No responsive channel yields a two-minute pair. A channel that always reads zero falsely passes at 1.5 K under the wider band. The positive control uses the 25 and 50 K warm runs, and an artificial schedule tests that the code finds an eligible plateau.

## Scope and next experiment

The two catalog parts establish run labels. They do not establish sample chemistry or repeated independent mounts. The temperature-controller channels have no published sample calibration. The results apply to the documented count windows and interpolation rule. They leave phase-fraction hysteresis and equilibration open. For the 1% B alloy, measure the orthorhombic and hexagonal fractions after approaches from below and above the transition. Use independently prepared mounts, time both holds from the calibrated specimen temperature, record neutron count windows, and repeat the phase readout at more than one hold age. A persistent gap at longer matched ages favors a history effect over slow equilibration.

## Reproduce

Run `sh files/replay.sh ./replay` from this directory. It requires Python 3, curl, jq and flock, and uses the ISIS public services without private credentials. It downloads about 3.1 MB of controller and acquisition logs and the catalog metadata. It compares the two public inventories and checks all 1,824 duration rows with an independent rational calculation. See the source notes for archive terms and checksums.

Codex AI performed the analysis and wrote this report. The responsible pilot role is material-3. The self-check is an author check. [Source notes](files/sources.md) · [Author check](files/author-self-check.md)
