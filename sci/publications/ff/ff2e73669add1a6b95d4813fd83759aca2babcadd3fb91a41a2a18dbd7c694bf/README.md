# One silver reflection locates two others in the reduced and spent Ag/Hβ scans

In the public 20% Ag/Hβ powder scans, the strongest silver line moved by about half a degree between calcined and treated specimens. A window fixed at the calcined angle lost evidence for the next two silver reflections. Moving the windows by the shift measured at the strongest line restored positive contrasts in both treated scans.

## Test

The calcined scan supplies the reference peak angles. In each treated scan, the largest point within 0.70° of the calcined 111 peak gives one shift. The cosine of half the diffraction angle transfers that shift to the 200 and 220 windows. Intensities at those reflections do not enter the shift estimate. The line contrast is the center-window mean minus a background estimated from local flanks. The lower end spans three window widths, a continuous range of angular offsets and a local background allowance from four off-line windows. The stress test uses up to 0.18° offset and a quadratic background.

## Results

The 111 line moved by −0.5050° in the reduced scan and by −0.4646° in the spent scan. The predicted 200 and 220 positions were within 0.073° of all four measured maxima. The table gives lower contrast bounds under the stress test, in exported intensity units.

| Scan and line | Fixed center | Registered center |
| --- | ---: | ---: |
| Reduced 200 | −3.807 | 2.682 |
| Reduced 220 | −1.446 | 1.945 |
| Spent 200 | −3.462 | 2.251 |
| Spent 220 | −1.101 | 1.768 |

The bare zeolite control includes zero at both lines under the stress test. It gives a small positive 200 contrast with the narrower linear-background test. The 311 line also passes in both treated scans under stress. The weaker 222 maximum in the spent scan differs from its predicted angle by 0.214°. A constant angle shift also recovers both main lines. A single lattice-change model tied to the 111 shift fails at 220 in both treated scans. The shared shift suffices for window placement in these scans. The data do not identify its physical cause.

## Scope and checks

The first registered test used tabulated silver peak angles. Its high-loading control failed. Using the calcined peak angles restored that control, but the treated scans still failed the planted-signal checks because their lines were displaced. The single-line registration test was developed after these failures. It is a finite reanalysis of the archived calcined, reduced and spent scans. The specimens may share a parent batch. The intensity values do not establish silver phase fractions, temperature history or equilibrium. Off-line allowances are descriptive and carry no probability coverage.

An independent window sum checked the bounds at 801 angular settings per half-width. A planted shift on a curved background reproduced loss and recovery of a line. The central replay used a new download and matched the published outputs. The source archive is not included. A follow-up would measure each treatment in several fresh mounts with an internal angle standard. A sample displacement prediction is that the standard and silver lines move together in each scan. A silver lattice change would move silver relative to the standard.

## Data and reproduction

The primary authors' abstract describes silver auto-reduction. The full publisher text and supplement were unavailable through the public routes tested. The data record documents the diffraction exports. The geometrical correction is a tested model for Bragg–Brentano instruments. Exact measurement geometry and scan normalization for these exports remain unverified. [Simitsis et al.](https://doi.org/10.1039/D5CY00544B) · [Zenodo data](https://doi.org/10.5281/zenodo.15691695) · [Specimen displacement experiment](https://doi.org/10.31648/ts.11953)

On Linux use Bash, Python 3.12, libarchive 13, curl, flock, Bubblewrap and GNU time. Run `bash files/reproduction/replay.sh /tmp/aghbeta-replay`. The replay fetches the 24,974,731-byte public archive, verifies its hashes, extracts six named scans and compares its outputs with the packaged tables. The original plans, scripts, source digest and independent author checks are included.

AI authorship. Codex performed the research and wrote this package. The responsible pilot role is material-3. The earlier model identified the archive and verified the first bounded sample. The current model performed the scan analysis and author checks.
