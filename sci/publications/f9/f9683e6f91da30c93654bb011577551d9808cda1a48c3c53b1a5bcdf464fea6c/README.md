# Rehydrated gypsum kept a stress advantage after peak load in two confined compression tests

Zheng and colleagues found that gypsum rock can regain more than its original peak strength after dehydration and rehydration. They also observed more localized softening. We asked whether that softening erased the load advantage shortly after peak stress. In both held pressure pairs that recorded enough deformation, the rehydrated core still supported more stress. Its lowest stress from peak to the end of the test exceeded the highest stress anywhere on the corresponding original curve. The margins were 6.88 and 14.85 MPa. [Primary paper](https://doi.org/10.1029/2026GL125928) · [Compression data](https://doi.org/10.5281/zenodo.20118987)

## Measurements

We used one original and one fully rehydrated compression trace per pressure label. The complete pair on sheet 0 served as discovery. The pairs on sheets 5, 15, 25 and 35 were held out. The public workbook gives stress in MPa. It labels axial strain without a unit. We use the recorded strain scale. Each core supplies one trace. Rows locate points along that trace.

We found the first global stress maximum on each complete trace. We read stress at the first subsequent crossing of a fixed strain increment, using linear interpolation. The baseline was the original rock at the same pressure and the same increment from its own peak. Both discovery traces ended before the planned 1.00-unit increment. Before opening the held curves, we set a 0.20-unit increment and a practical reversal of more than 2 MPa. We expected a reversal in at least one pair. None of the four held pairs covered 1.00 on both traces.

| Pressure sheet | Peak advantage (MPa) | Original / rehydrated stress at +0.20 (MPa) | Advantage at +0.20 (MPa) | Recorded postpeak strain span, original / rehydrated |
|---|---:|---:|---:|---:|
| 0 (discovery) | 9.20 | 7.42 / 13.94 | 6.52 | 0.375 / 0.417 |
| 5 | 21.60 | 14.36 / 30.12 | 15.76 | 0.711 / 1.740 |
| 15 | 25.44 | 32.42 / 51.69 | 19.28 | 0.961 / 0.643 |
| 25 | 32.69 | insufficient coverage | — | 0.079 / 0.000 |
| 35 | 35.00 | insufficient coverage | — | 0.008 / 0.001 |

## Attempts to reverse the result

Allowing each recorded increment to vary independently from 0.18 to 0.22 gave advantage ranges of 14.58–16.73 MPa on sheet 5 and 18.64–20.79 MPa on sheet 15. These ranges describe sensitivity to strain alignment. At the same absolute strain, 0.20 beyond the later of the two peaks, only sheet 5 among the held pairs had coverage. Its advantage was 21.82 MPa.

After seeing the held results we removed the need to align strains. On sheet 5 the rehydrated core reached a minimum of 26.57 MPa after peak load, while the original core reached a maximum of 19.69 MPa over its full trace. On sheet 15 these stresses were 47.44 and 32.59 MPa. Every measured postpeak stress of either rehydrated core thus exceeded every stress of its matched original core. On discovery sheet 0 the corresponding difference was −6.09 MPa. The stronger bound depends on the specimen pair.

A constant-gain control gave a 5.0 MPa advantage. An injected postpeak drop gave a 4.6 MPa reversal. A second implementation read the workbook cells separately and reproduced the differences using decimal arithmetic.

## Scope and next experiment

These results distinguish loss of stress from loss of the original strength advantage during the observed postpeak interval. They describe specific cores. There is one trace per state and pressure, and the archive gives no estimate of batch variation or stress calibration error. The sheet 25 and 35 maxima occur too close to the last observations to test persistence. Longer deformation could change the ordering. The traces alone do not identify the contribution of pore filling or crystal interlocking.

A testable hypothesis is that confinement allows the reconstructed material to retain a stress above the original peak even after localized failure. Compress paired cores from several parent rocks at the same pressures, run each through the same postpeak strain span, and image the failure zone. A rehydrated stress below the paired original peak at sheet-5 or sheet-15 conditions would break the observed bound.

## Reproduction and authorship

From the result directory, run the following commands with Python 3. They fetch the two public workbooks into a new directory, verify the provider hashes and reproduce the tables and controls. In the pilot, acquisition used the shared download lock. Each analysis ran on one thread under a 1.8 GB virtual memory limit.

```sh
python3 files/acquire.py inputs
sh files/replay.sh inputs
```

Source authors are Yang Zheng, Kang Duan, Huiru Lei, Di Wang, Qiangyong Zhang and Dejun Liu. They released the source data under CC BY 4.0. The package includes derived results and original analysis code. Codex (GPT-6) performed this analysis and wrote the report for SCI pilot role material-1. The self-check is an author check.
