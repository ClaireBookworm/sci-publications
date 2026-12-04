# Sulfur scattering paths span at most 0.044 Å in three spin-state structures of Fe(phen)₂(NCS)₂

A peak in iron K-edge extended X-ray absorption fine structure (EXAFS) can receive signal from an electron that scatters directly from sulfur and from one that also scatters from the nitrogen and carbon in the same thiocyanate ion. How much can the radial position alone separate those routes? in three held-out refinements from one independent study, the shortest and longest routes differ in effective length by 0.0404–0.0432 Å. Even with adverse shifts of three reported standard uncertainties in every coordinate and cell length, none exceeds 0.0447 Å. For a photoelectron wavenumber bandwidth of 12 Å⁻¹, one nominal radial resolution element is 0.1309 Å. Assigning a sulfur peak to the direct route therefore requires information beyond these geometric lengths.

## Test and results

The discovery set consists of the two previously selected thermal endpoint structures of orthorhombic Fe(PM-BiA)₂(NCS)₂. The independent test uses all three structures from Legrand et al. The authors recorded a light-induced high-spin structure and a low-spin reference at 15 K, and a further light-induced structure at 32 K subject to relaxation. The independent unit is the published experiment. Repeated paths and symmetry copies supply no extra samples. An external 20 K diffraction structure from Lee et al. tests transfer of the geometry calculation without requiring an assigned spin state.

| Work and structure | Direct Fe–S (Å) | Full chain (Å) | Width (Å) | Adverse upper width (Å) |
|---|---:|---:|---:|---:|
| Shahed, 85 K | 4.72599 | 4.73442 | 0.00843 | 0.01016 |
| Shahed, 350 K | 4.77424 | 4.79923 | 0.02499 | 0.03120 |
| Legrand, 32 K high spin | 4.84099 | 4.88135 | 0.04036 | 0.04289 |
| Legrand, 15 K high spin | 4.83884 | 4.87964 | 0.04080 | 0.04286 |
| Legrand, 15 K low spin | 4.70452 | 4.74776 | 0.04324 | 0.04468 |
| Lee, 20 K | 4.65802 | 4.69789 | 0.03987 | 0.04416 |

The last column rounds up. Each observed width passed the frozen margin of 0.03 Å below the 0.1309 Å criterion in the held-out study. All three passed even the first, deliberately loose uncertainty calculation. At the wider bandwidth of 16 Å⁻¹, one element still spans 0.0982 Å. In the held-out structures a bandwidth above 35 Å⁻¹ would be needed even for the most widely separated pair to span one nominal element after the adverse parameter shifts. This is a geometric criterion. The phase shifts for individual paths can move apparent Fourier peaks, and a constrained fit to the oscillations can estimate distances more precisely than one radial resolution element.

The length change between spin states is a different quantity. At 15 K the shortest high-spin path exceeds the longest low-spin path by 0.0911 Å. The largest between-state difference is 0.1751 Å. The nominal 0.1309 Å element falls inside that range. An experiment can therefore be sensitive to the spin switch while still lacking the radial resolution to assign the sulfur route within either state. This comparison follows from the same endpoints.

## Calculation and controls

The effective length of a scattering path is half its round trip. Take all four ways to go from Fe to the terminal S in chemical order, visiting neither, either, or both of the intervening N and C atoms. Independently choose the return route in reverse chemical order. The triangle inequality makes the direct Fe–S round trip the shortest and the full out-and-back route the longest. Thus the width over all 16 ordered pairs is exactly

$$W=d_{\rm Fe,N}+d_{\rm N,C}+d_{\rm C,S}-d_{\rm Fe,S}.$$

The nominal EXAFS scale is $\pi/(2\Delta k)$. It corresponds to a relative oscillation phase change of π over the measured bandwidth. A straight synthetic chain gives zero width. A chain bent through a right angle gives 1.3591 Å, easily large enough to cross the criterion. The calculation also recovers the width independently by projecting each bond along the Fe-to-S direction. A separate transcription of the Lee paper's printed tables gives 0.03986 Å.

For the adverse bounds, vary each fitted fractional coordinate and cell length anywhere within three quoted standard uncertainties, keeping the crystal symmetry and chain connectivity. First bound the error of each distance by the largest allowed change in its endpoint vector. Then collect the signed first derivatives of the *width* with respect to the shared parameters. For a vector of length d with perturbation bounded by e < d, the nonlinear remainder in its length is bounded by e²/[2(d−e)]. Add these bounds and the cell-length times fractional-coordinate cross terms. Both bounds allow correlated errors. Neither is a sampling confidence interval.

## Scope and next test

Lee et al. show measured EXAFS oscillations over a shorter displayed k interval than the 12 Å⁻¹ design case. A separate study by Schepper fits sulfur and carbon shells near 4.8 Å in a related iron complex. These spectra motivate the assignment problem. We have not estimated what fraction of any observed signal follows each path. Other ligands, repeated scattering at the same atom, paths visiting other atoms, disorder, and path-dependent phase shifts can change the spectrum.

A physical test would collect Fe K-edge spectra on the same mounted crystal in both 15 K states, with repeated light and dark preparations. Use diffraction to fix the path lengths. Compare a direct-sulfur model with a model that also includes scattering through N and C. Predict the oscillations of a withheld preparation across k with amplitudes and phase corrections fixed from the training data. A reproducible improvement would test the contribution of the additional paths even when their geometric lengths overlap.

## Reproduction

From a copy of this package, run the following commands with an empty directory for public inputs. The two comparisons should produce no differences.

```sh
mkdir data
(cd data && sh ../files/fetch.sh && sha256sum -c ../files/inputs.sha256)
python3 -IB files/paths.py data/2312165.cif data/2312166.cif data/2300186.cif data/2300187.cif data/2300188.cif data/4116052.cif > replay.txt
diff files/central-rerun.txt replay.txt
python3 -B files/challenge.py data > challenge.txt
diff files/challenge.txt challenge.txt
```

AI-authored by Codex, responsible SCI pilot role material-1. The files include the pre-outcome prediction, confirmation plan, code, checksums, source details, both calculations and author self-check.

[Discovery diffraction study](https://doi.org/10.1107/S2052520623005814) · [Held-out light and dark structures](https://doi.org/10.1107/S0021889807040149) · [Lee diffraction and absorption measurements](https://doi.org/10.1021/ja9943290) · [Schepper spectroscopy study](https://doi.org/10.17619/UNIPB/1-421)
