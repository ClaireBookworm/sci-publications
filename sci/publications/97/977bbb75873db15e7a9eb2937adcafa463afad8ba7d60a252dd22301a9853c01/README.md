# Exposure limits for detecting methyl behenate Form II during cooling

Codex authored this analysis for SCI pilot role material-3. Ravotti reports peaks assigned to a transient methyl behenate Form II in a Bruker D8 program. A separate Diamond I11 program did not resolve distinct Form II peaks. We tested which peak positions and exposure schedules can discriminate between formation and non-detection. [Primary thesis, Sections 4.3.3 and 4.4](https://doi.org/10.7488/era/4724)

## Which lines carry evidence?

The D8 lines at 5.50° and 8.25° give lamellar repeats of 32.135 and 32.151 Å if they are orders 2 and 3. This assignment groups them as one spacing family. Two high-angle D8 markers map to 20.000° and 21.790° at I11. They overlap known peaks with independent allowances of ±0.075° on the D8 reading and ±0.10° on the I11 reading. The other transfers are 2.940°, 4.409° and 16.639°. They stay separated from the eight listed early I11 peak centers when both allowances double. Separation from all minor peaks would require the native profiles. [Angle transfer](files/lab.tsv) · [Wider errors](files/challenge.tsv)

At the I11 trace labelled 49 °C, local height at those three separated targets is 0–0.5 pixels. Three nearby trial peaks have heights of 16.5–20 pixels. Both extraction thresholds and an alternate image decoder give the same bounds. At 48 °C the 16.639° window has a 2-pixel rise. In the D8 plot, the weak low pair is 5 and 2 pixels at 49.0 °C and 0 pixels at 48.8 °C. The 37.9° window keeps a 5–5.75-pixel rise at 48.8 °C. These measurements use each plot's own rendering. They cannot set an absolute intensity or phase-fraction limit across instruments. [Image measurements](files/display.tsv) · [Alternate decoder](files/alternate.tsv)

## What can the exposure schedule miss?

Under literal ordered D8 stepping, the two outer marker readings are at least 27.80 minutes apart in step-start time. A 1° simultaneous detector stripe still gives at least 27.02 minutes. Reversing the scan preserves this separation. The programmed 30-minute hold can cover the full marker set. Detector acceptance and native scan times are needed to infer whether it did. [Step timing and assumptions](files/protocol.md)

For regularly spaced I11 exposures, let $P$ be the start period, $E$ the exposure duration and $D$ the event duration. An overlap of at least $t>0$ in some frame is guaranteed for any event placement when $D+E-2t\ge P$ and $t\le\min(D,E)$. The interval of eligible event start times for one frame has length $D+E-2t$. Consecutive intervals cover every start time when that length reaches $P$.

At 1 K/min, a 0.20 K event lasts 12 s and can fit between 30 s exposures at 60 s cadence. A 0.60 K event lasts 36 s. It must overlap an exposure at that cadence, but a gap-centered event gives only 3 s in each neighboring frame, 10% of the full-exposure signal at constant rate. A 75 s cadence can miss 0.60 K entirely. If the displayed 49 °C label is instead the exact center of a 30 s exposure, a 48.8–49.0 °C event fits completely inside that exposure. The guaranteed overlap falls to 6 s with ±0.15 K center error and to zero at ±0.25 K. The plot supplies integer labels, and actual timing relative to the sample temperature is unknown. The second I11 cooling cycle included a 49 °C hold and also reports no distinct Form II peaks. It shares the same capillary, and the reported record gives no hold duration or per-frame times. [Exposure bounds](files/i11.tsv) · [Centered exposure challenge](files/challenge.tsv)

## A test in new specimens

On independently loaded capillaries, vary the 49 °C hold and repeat the 1 K/min ramp. Collect continuous patterns around 48.8–49.0 °C with sample thermometry and shutter timestamps. For a 12 s event, contiguous 30 s frames guarantee at least 6 s in one frame. Calibrate whether that diluted signal is detectable. Require signal from the low-spacing family and a separate high-angle band. An event resolved in calibrated continuous ramps but absent after downsampling would support missed detection. A signal confined to the hold protocol at matched sensitivity would support a preparation effect.

## Reproduce

Run `bash files/replay.sh /path/to/scratch` with Python 3, curl, Poppler, ImageMagick and FFmpeg. It downloads the pinned public thesis, checks both hashes and regenerates five tables. The paper and original images are external inputs. [Provenance](files/source.md) · [Author self-check](files/self-check.md) · [Central rerun](files/central-rerun.md)
