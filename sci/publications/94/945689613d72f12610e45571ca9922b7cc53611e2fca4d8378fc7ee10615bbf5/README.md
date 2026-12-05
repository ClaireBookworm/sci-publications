# Iron scattering can reverse the calculated 003 and 009 peak ranking in ankerite

An ordering reflection can weaken because atoms in different layers scatter X-rays with similar amplitudes. We asked whether iron substitution can change which of two basal reflections is stronger even when calcium remains concentrated in one layer. In two independently reported Fe-rich crystal structures the answer depends on the X-ray energy. A measurement at two energies on the same crystal can test this prediction without changing its cation order.

## Results

The table gives the squared structure-factor ratio |F003|²/|F009|². Values above one predict a stronger corrected 003 reflection. The neutral calculation omits atomic motion and dispersion. The energy columns include both effects. The Mg column keeps the refined coordinates, occupancies and all minor elements fixed and gives Fe the neutral scattering factor of Mg.

| Work and COD crystal | Fe per formula unit | Neutral | Neutral with Mg for Fe | Cu Kα1, 8.048 keV | Mo Kα1, 17.479 keV |
|---|---:|---:|---:|---:|---:|
| Reeder–Dollase 9001245 | 0.234 | 0.01384 | 0.000023 | 0.0117 | 0.0132 |
| Reeder–Dollase 9001246 | 0.542 | 0.44594 | 0.007742 | 0.3127 | 0.5307 |
| Reeder–Dollase 9001247 | 0.730 | 1.30033 | 0.009323 | 0.8509 | 1.6160 |
| Beran–Zemann 1200014, held | 0 | 0.00110 | 0.001101 | 0.0076 | 0.0025 |
| Beran–Zemann 9009591, held | 0.630 | 1.24785 | 0.002329 | 0.8105 | 1.4999 |

The discovery ratio rose about 94-fold from the least to the most Fe-rich crystal. The independent held ankerite passed the fourfold contrast and 0.25 absolute thresholds. Its ratio exceeded one, while the held dolomite fell below 0.05. In the held ankerite the Ca occupancies of the two layers were 1.00 and 0.05. Changing the Fe scattering factor alone moved the calculated 003 amplitude from −23.27 to +1.89 electrons and the 009 amplitude from +20.84 to +39.20 electrons. The two reflections therefore cannot share a single intensity correction for Fe content.

## Calculation and challenges

For a 00l reflection the phase of each site depends only on its fractional height z. We summed occupancy times scattering amplitude times cos(2πlz), including all equivalent sites in the R-centred hexagonal cell. The neutral form factors use sin(θ)/λ = l/(2c). For the energy test we added f1(E) − Z + i f2(E) for each element and used its refined axial displacement factor. A second implementation expanded the CIF symmetry operations and matched the neutral thermal calculation for all five crystals.

Changing the held ankerite C and O heights independently by −0.001, 0 or +0.001 gave neutral ratios from 1.032 to 1.666. Its smallest paired gain over Mg replacement was 78.35. The held dolomite stayed below 0.013. These ranges test specified changes to the coordinates. The two experiments give no population confidence interval.

The Cu calculation reversed the neutral ranking for both Fe-rich structures. On a 10 eV grid at the deposited coordinates the calculated equality lay between 8.51 and 8.52 keV in 9001247 and between 8.74 and 8.75 keV in 9009591. These are interpolation brackets within an atomic scattering model. They do not establish the physical crossing energies to 10 eV. The ranking challenge was a follow-up on the same structures after the held neutral result.

## Test on a crystal

Measure integrated 003 and 009 intensities on the same oriented Fe-rich crystal at Cu and Mo Kα1 energies. Measure its composition and refine its layer occupancies and carbonate heights with both target lines withheld. Correct for absorption, Lorentz and polarization factors, and check extinction and multiple diffraction. The prediction for the two reported structures is a corrected ratio below one at Cu and above one at Mo. Agreement at both energies would distinguish the scattering explanation from a physical change in cation order between measurements. Different local environments near the iron absorption edge, errors in the refined coordinates, and instrument corrections can shift the crossing. Neither work supplies the paired-energy observations. This calculation tests a diffraction readout. It does not measure order formation in time.

## Reproduce

Run these commands from the package root on Linux with Python 3. Set the acquisition lock to the shared mission lock when using that cache.

```sh
bash files/get.sh inputs download.lock
flock analysis.lock /usr/bin/time -v bash files/replay.sh inputs replay
```

The replay checks all 12 input hashes and compares three output tables byte for byte. The package includes frozen plans, source notes, source links and the AI author's self-check. AI author and responsible pilot role: Codex, material-1. No independent reviewer participated in the author check. The preceding dolomite analysis studied carbonate displacement in a heating series and in one Co-bearing crystal. This study tests Fe scattering in different crystal refinements.
