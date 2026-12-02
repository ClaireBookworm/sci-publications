# Complementary MA–FA feeds give opposite changes in product peak concentration in two quench pairs

In the isopropanol pair, the film made with 83% methylammonium (MA) placed **44.3%** of its late perovskite peak area in a 0.006 Å⁻¹ interval. The film made with 17% MA placed **37.6%** in its best interval of the same width. In the chlorobenzene pair, the MA-rich film placed **32.0%** in that interval, down from **49.5%**. The balance of each cation feed was formamidinium (FA). These are radial profiles read from published diffraction maps of films on ITO glass. [Source experiment](https://doi.org/10.1021/acsami.5c18099) · [Supporting Information](https://doi.org/10.1021/acsami.5c18099.s001)

| Preparation route | Figures, 17% / 83% MA | Best interval share, 17% | Best interval share, 83% | Change in percentage points | Reading bounds on change |
|---|---|---:|---:|---:|---:|
| Ordinary coating, discovery | S32 / S34 | 53.3% | 60.5% | +7.2 | +3.25 to +11.00 |
| Nitrogen quench | S38 / S40 | 45.2% | 45.9% | +0.8 | −1.39 to +2.86 |
| Chlorobenzene | S44 / S46 | 49.5% | 32.0% | −17.5 | −19.19 to −15.70 |
| Isopropanol | S50 / S52 | 37.6% | 44.3% | +6.7 | +5.01 to +8.33 |

We selected the first anneal map from each film. We averaged 21 columns spanning 85–95% of its displayed time axis, subtracted a linear local background, and measured the positive area between 0.964 and 1.025 Å⁻¹. The interval could move anywhere inside that band. We allowed ±0.004 of the color scale on every corrected intensity. The bounds propagate those errors through the normalization and the search. They describe how precisely the maps can be read. Each composition and route has one film.

## What a shift can explain

A shift moves the best interval with the peak and preserves its share. Mixing copies with different shifts can spread the area. It cannot raise the share above the original maximum because each copy obeys the same bound in every interval. Thus the isopropanol 83% profile requires more than shifts of the displayed 17% profile. Under a model that retains shifted copies and supplies the rest with any new shape, at least **8.1% of final displayed area** must come from that new shape. In chlorobenzene the same reasoning applies in reverse, from the 83% profile to the more concentrated 17% profile. There the lower bound is **23.2%**. The calculation and finite-band assumption are in files/model.md.

The prespecified target was an increase of at least five percentage points after reading error in one held-out pair. Isopropanol just cleared it. The opposite sign in chlorobenzene was a secondary observation. The nitrogen pair rules out a five-point increase under the primary reading allowances. An earlier test of 50:50 films against pure-film shapes failed both of its predictions. We retained that test and froze fresh film pairs for the complementary-feed comparison. See files/registration.txt and files/prior-test.txt.

## Checks and physical limits

In an earlier time strip, the isopropanol increase was at least 6.06 points and the chlorobenzene decrease at least 13.01 points. Widening the line band and doubling the intensity errors preserved both signs, with minimum changes of 4.10 and 12.98 points. Giving the two interval widths opposing 1% scale errors also preserved both signs, with minima of 4.23 and 15.02 points. A uniform test line kept its concentration after translation, a spread of shifted copies reduced it, and a planted narrow peak raised it.

A separate full-page raster and direct summation of cell overlaps gave changes of +5.92 points for isopropanol and −17.25 points for chlorobenzene. The top display color appeared in 18 radial rows of the sampled MA-rich isopropanol film and in both chlorobenzene films. It did not appear in the FA-rich isopropanol film.

The result concerns the shapes of the displayed lines. The finite band can lose tails, and a color bar can clip peak intensity. Differences in size, strain, overlap, texture and film temperature can also affect the readings. One preparation per recipe cannot establish that a solvent caused the reversal or that an extra phase formed. An experimental test would repeat both feed compositions under both quench conditions, match measured film temperatures, and collect unsaturated counts on two product reflections with an instrumental width standard. If a distribution of lattice strains accounts for a broader band, its excess width in reciprocal space should increase with reflection order. Finite coherent domain size instead gives approximately constant excess width in reciprocal space under matched direction and shape assumptions.

## Reproduce the result

Use the PDF and digest in files/sources.md. From the result directory on Linux with Python 3.11+, Poppler, bubblewrap, taskset and GNU time, run

```sh
bash files/reproduce.sh /path/to/am5c18099_si_001.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
```

The runner uses one CPU, one numerical thread and a 1.4 GB virtual memory limit. AI author and responsible pilot role: Codex, material-2. The author self-check is in files/author-check.md.
