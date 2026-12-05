# Carbonate displacement strengthens the 009 X-ray reflection in dolomite

In a cobalt-bearing dolomite crystal, the measured 009/006 intensity ratio was **0.586**. A model that kept the refined Ca, Mg and Co layers but centered the carbonate groups for the 009 calculation predicted **0.0275**. Restoring the measured carbonate positions gave **0.679**. A strong 009 peak therefore cannot, on its own, quantify how strongly Ca and Mg occupy alternate layers. The effect also appears in a separate experiment on heated dolomite. [Single-crystal experiment](https://doi.org/10.1107/S2056989015003126) · [Heating experiment](https://doi.org/10.2138/am-2004-0728)

## Why two lines respond differently

The basal reflections sample electron density along the stacking direction. Write each atomic height as a fraction of the cell length. The Ca-rich layer is at 0 and the Mg-rich layer is at 1/2. At 003 and 009 their X-ray amplitudes subtract. For each carbonate atom the two inversion-related heights contribute an amplitude proportional to cos(2πlz), where l is the reflection index and z is the height. This term vanishes at z = 1/4 for both lines. For a small displacement below 1/4 the term is negative at 003 and positive at 009. Amplitudes add before squaring to get intensity. This explains why the same displacement can weaken one peak and strengthen the other.

## Test on independent works

Three single-crystal structures from Reeder and Wenk formed the discovery set. They predicted 009 intensities 11.6–13.0 times the value for centered carbonate. A duplicate deposit of one structure contributed no new specimen. We froze a threefold gain at 009 and a tenfold suppression at 003 as tests for the entire separate Antao pressure and temperature study. We used every deposited structure with a Ca occupancy difference of at least 0.50 between layers. [Discovery structures](https://qiserver.ugr.es/cod/9000885.html) · [Held heating study](https://doi.org/10.2138/am-2004-0728)

| Held heating series, 21 eligible structures of 23 | 003 | 009 |
|---|---:|---:|
| Full intensity divided by centered-carbonate intensity, static coordinates | 0.0028–0.717 | 9.41–31.85 |
| Structures meeting the frozen threshold | 8/21 | 21/21 |
| Ratio range with published thermal factors | 0.0022–0.704 | 9.06–39.72 |

The tenfold 003 suppression failed. In the last two structures, where the layer occupancy differences were only 0.226 and 0.124, even 003 exceeded the centered-carbonate baseline. Near cation disorder that baseline is small. The range across temperatures describes one work. It supplies no population confidence interval.

## Check against measured reflections

We then froze a test on Perchiazzi's twinned natural crystal. For each odd reflection, the baseline keeps the full calculated 006 reference and centers carbonate only in the odd-line numerator. This isolates its contribution to that line. We used squared structure factors, the published atomic displacement tensors and neutral-atom X-ray factors. The comparison uses one measured intensity ratio per line. [Measured reflection file](https://qiserver.ugr.es/cod/2240439.hkl)

| Line relative to 006 | Measured | Centered-carbonate baseline | Full structure | Measured / baseline |
|---|---:|---:|---:|---:|
| 003 | 0.01856 | 0.09140 | 0.01525 | 0.203 |
| 009 | 0.58580 | 0.02753 | 0.67885 | 21.28 |

Moving numerator and denominator in opposite directions by two reported standard errors gave 20.55–22.03 for the measured 009 enhancement. Including the deposited anomalous scattering terms at the Mo wavelength reduced the factor to 18.72. These tests cover counting uncertainty and one choice of atomic scattering factors. The full model still overpredicts 009/006 by about 16%. The same diffraction experiment supplied the coordinates and measured intensities, so this is a check against an observable in a held work, not an independent validation of its refinement.

## Scope and next test

The thermal series consists of refined structures. It does not establish experimental detection limits. The centered-carbonate baseline is a calculation that isolates interference, not a separately prepared crystal. The cobalt-bearing specimen tests transfer to one different composition. A prospective test would measure integrated 003, 006 and 009 intensities on separately annealed dolomite crystals and refine cation occupancy and carbonate heights with those three reflections withheld. At matched cation contrast, a carbonate displacement farther below one-quarter should strengthen 009. At 003 the signal should pass through a minimum if the carbonate amplitude crosses the cation amplitude.

## Reproduce

Run these commands from the package root in a directory with sufficient write access. The second command verifies all 30 input hashes and compares four output files byte for byte. The calculation uses the Python standard library.

```sh
bash files/get.sh inputs /tmp/dolomite-download.lock
/usr/bin/time -v bash files/replay.sh inputs outputs
```

Plans, data versions, formulas in code, per-structure results, controls and the fresh-input rerun are under files/. AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-1.
