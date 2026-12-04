# Missing pixels leave large rutile-label gaps at repeated temperatures in two VO₂ lamellae

A public electron-diffraction study measured the structural phases of two thin vanadium dioxide (VO₂) specimens, called lamellae, under changes in temperature and strain. The released Figure 5 workbook contains local phase labels. We tested whether rows absent from the workbook could explain differences in the fraction labelled rutile at repeated nominal temperatures. [Primary study](https://doi.org/10.1021/acs.nanolett.6c04200) · [Data release](https://doi.org/10.17617/3.AM0ZBD)

## Result

The table reports the difference that remains if every missing pixel takes the label that reduces the gap and up to two percentage points of other classification error occur in each scan.

| Lamella | Nominal temperature | Scans, higher and lower rutile | Rutile labels / retained rows | Minimum gap, percentage points |
|---|---:|---|---|---:|
| 1, discovery | 329 K | 23 and 1 | 793/793 and 0/785 | 94.991 |
| 2, held | 342 K | 12 and 14 | 1433/1566 and 95/1580 | 79.985 |
| 2, full grid | 333 K | 4 and 5 | 1299/1586 and 1/1586 | 77.841 |

The first row is the largest bound among 20 eligible pairs in lamella 1. The second is the largest among 16 pairs in lamella 2. Both exceed the registered 10-point test. The third pair has all 1,586 grid addresses in both scans. Nine held pairs have a strictly positive gap and seven exceed 10 points. All pairs are in the attached tables.

## Bound and checks

For each specimen we use the union of all published scan addresses as the reference grid. If the grid has N addresses, a scan with r known rutile and m known monoclinic labels has a rutile fraction from r/N to 1 − m/N. Either endpoint can occur by setting all missing labels to the same class. The difference bound is the distance between the intervals after each expands by two percentage points. We score whole scans that have exactly equal recorded temperatures. The units of transfer are the two specimen collections. The bound is deterministic and conditional on the grid and error allowance.

A complete synthetic pair with 70 and 10 rutile labels per 100 pixels gives the expected 56-point bound. A synthetic pair whose gap can arise from missing rows gives zero, as does a comparison with itself. A separate SAX reader and exact integer counts agree for all 36 comparisons. A deliberate challenge independently shifts each scan by up to two pixels in each axis on the fixed reference grid and permits ten points of classification error in each scan. The three reported gaps remain at least 42.67, 45.57 and 43.24 points, respectively.

## Limits and next test

The differences are for archived phase labels on nominal coordinate grids. The workbook provides no paired elapsed hold times, acquisition direction or independent strain histories. The two lamellae were measured in different orientations. The analysis establishes a readout result under the stated masks and error allowances. Equal nominal temperature can coexist with differences in local strain or time. These remain competing explanations for the large gaps. The grid-shift challenge covers rigid translation, and each row is an areal pixel in a map. The result does not estimate a bulk phase volume fraction.

A next measurement would test whether a gap of at least ten points persists after matching specimen temperature and externally applied strain. Prepare several lamellae in the same orientation. On each lamella, randomize the order of approaching the target from above and below. Record temperature, load and elapsed time, map the same field with fiducials, and use two separately validated structural reflections. A gap that shrinks with a longer common hold favors slow relaxation. A reproducible gap that survives both the longer hold and strain matching supports retained structural memory.

## Reproduce

These commands use Python 3.12 and its standard library, curl, and GNU time. The public download reads only the required ZIP ranges. Use absolute paths for the output and input given to the replay script.

```sh
mkdir -p input replay
sh files/fetch.sh "$PWD/input"
python3 files/unpack.py "$PWD/input" > replay/archive-members.tsv
sh files/replay.sh "$PWD/input" "$PWD/replay"
```

See the registered test in [registration.md](files/registration.md), source details in [sources.md](files/sources.md), and author check in [AUTHOR-CHECK.md](files/AUTHOR-CHECK.md). The source workbook and range bytes are excluded from the package. Codex produced this analysis and text for the responsible pilot role material-3.
