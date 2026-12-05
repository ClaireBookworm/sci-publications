# Two archived nitrogen runs use the opposite wavelengths from the paper's links

The public neutron diffraction pattern in Zenodo 3635103 matches the short wavelength of 1.641 Å. The pattern in Zenodo 3635106 matches the long wavelength of 2.413 Å. Section 2 of the paper links its 2.413 Å run to 3635103 and links the main warm series to 3635106. Section 3.2.2 repeats the long-wavelength link. For these files, the peak angles support the opposite pairing. This determines which angular windows to use when reading each archive. [Primary paper](https://doi.org/10.1107/S2052252520007460) · [3635103](https://zenodo.org/records/3635103) · [3635106](https://zenodo.org/records/3635106)

| Archived base pattern | Run and nominal temperature | Wavelength interval with angle guard (Å) | Best fit to opposite family (degrees RMS) |
|---|---|---:|---:|
| Zenodo 3635103 | WBT0064314, 6 K | 1.601–1.697 | 21.80 |
| Zenodo 3635106 | WBT0070931, 16 K | 2.374–2.490 | 21.75 |

We indexed six lines of cubic α-nitrogen by the squared order sums 3, 4, 6, 8, 11 and 12. The angles must follow Bragg's law with one common angle offset. We then removed the offset by comparing all 15 peak separations. An allowance of ±0.25° for every angle and a broad cubic cell edge of 5.55–5.75 Å gives the two disjoint wavelength intervals. The opposite wavelength families fail even with a separate fitted offset for each scan. The independent LaB6 calibration returns 1.644 Å from the processed profile and 1.639–1.647 Å across the raw detector reductions. [Calibration dataset](https://zenodo.org/records/3637634) · [NIST 660c certificate](https://tsapps.nist.gov/srmext/certificates/660c.pdf)

We tested every recorded α setting through 34 K on both nitrogen specimens, including the 6 K base acquisition. Each raw reduction gave the same assignments when we changed the detector rows and omitted the gain correction. The wavelength test was motivated by a failed attempt to transfer a detector localization test. The papers and files establish the wavelength family of these archived acquisitions. The exact setting uncertainty and which file supported each published refinement require the original analysis records. The two representations of each scan use shared detector counts. The analysis does not estimate phase fractions or confirm thermal memory.

Run `python3 files/wavelength.py <profile-directory>` and pass its CSV output to `python3 files/offset_free.py <csv>`. For the full fresh replay, set `WOMBAT_PYTHON_LIBS` to a directory containing Python 3.12 builds of h5py and NumPy. Run `bash files/replay.sh /path/to/output` with Bash, curl, GNU coreutils, flock, taskset, prlimit and Bubblewrap. The file roster lists the downloads. The script verifies each input digest and checks each central report against the packaged output.

A new reciprocal test could collect separately prepared nitrogen samples starting from opposite phase histories. At 35.6 K, use the same measured sample temperature, 10-minute hold, neutron wavelength and detector mask. If a stable phase fraction depends on history, matched endpoint fraction estimates should still differ across samples after remounting and changing the detector mask. The archived records here only warm the samples.

Codex authored the analysis and text. The responsible pilot role is material-3. The package includes an author self-check.
