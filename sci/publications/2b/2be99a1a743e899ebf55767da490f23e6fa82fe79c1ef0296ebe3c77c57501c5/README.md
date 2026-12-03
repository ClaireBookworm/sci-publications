# One time multiplier misses 52100 steel completion at 800 °F

The 1951 U.S. Steel Atlas shows two isothermal transformation curves for 52100 bearing steel. At 800 °F (about 427 °C), the hold-time multiplier for completion is at least 15.08 times the multiplier for onset under the main chart-reading bounds. A separate calculation with wider bounds gives at least 8.62. At 600 °F, the chart intervals allow a common multiplier for the two landmarks.

## What the Atlas measured

The two charts use the same nominal steel composition. The high-temperature treatment formed austenite at 1950 °F. The low-temperature treatment formed it at 1550 °F. Section XI identifies grain size and undissolved carbide as changes that can accompany the treatment. Page 133 draws both conditions and cites page 65 as the complete, separate drawing of the lower-temperature condition. The two drawings of that condition give a check on curve identity and graphical measurement. They represent the same underlying work. [U.S. Steel, Atlas of Isothermal Transformation Diagrams, second edition, 1951](https://archive.org/details/atlas_of_isothermal_transformation_diagrams)

The horizontal axis gives hold time in seconds on a logarithmic scale. The vertical axis gives temperature. The Atlas defines onset as the first measurable transformation of austenite and completion as the loss of the last detectable austenite. The Atlas uses about 0.1% for onset in most charts. It does not give a 52100-specific detection limit. At 800 and 600 °F the endpoint field is ferrite plus carbide for both treatments. These hold temperatures exceed both charted martensite-start temperatures.

## Test and result

For each temperature and each landmark, divide the time of the high-temperature treatment by the time of the low-temperature treatment. A single speed factor, even one chosen separately at each hold temperature, requires both ratios to be equal. The test divides the completion multiplier by the onset multiplier. A value of one is the common-factor baseline.

The code converts pixel intervals to seconds with a local decade calibration and four pixels of extra padding. A second model uses a whole-axis calibration and ten pixels of padding on each edge. The main bounds take the outer time interval over both models and both drawings, then let all time errors oppose the result at once.

| Hold | Onset multiplier | Completion multiplier | Completion divided by onset |
| --- | ---: | ---: | ---: |
| 800 °F | 6.065–19.494 | 294.15–952.48 | 15.0897–157.0355 |
| 600 °F | 8.334–33.904 | 15.075–71.318 | 0.4447–8.5569 |

At 800 °F, an onset-matched forecast gives a completion time at most one fifteenth of the lower chart bound after the stated rounding. Subtracting the onset time from the completion time gives at least a 301-fold increase in elapsed transformation time for the high treatment under the same bounds. A single added time delay would preserve this duration.

A check uses the difference between horizontal log-time lengths directly. It permits different axis scales between drawings, each between 169 and 180 pixels per decade. With sixteen pixels of padding, six more than the main allowance, the lower bounds at 800 °F are 8.626 for the overlay and 9.361 for the separate drawing. This wider test still excludes the common factor. The tenfold practical threshold passes the main bounds and depends on the reading allowance.

Synthetic controls copy the main graphical uncertainty at each temperature. Equal multipliers remain compatible. A planted eightfold difference excludes equality at both temperatures. The practical control at 800 °F resolves a planted fortyfold difference above tenfold. At 600 °F the same control gives a lower bound of 9.118.

## How the question changed

The registered study first tested whether an onset multiplier changed across temperatures in the same initial ferrite band. Pages 130 and 131 were the discovery and held chart comparisons. Both missed the twofold threshold. The broad discovery intervals also failed a fourfold planted control, and the wider reading model failed the practical threshold on an eightfold control. A sixteenfold control passed both reading models. The preplanned completion check on the other steels showed a large effect on page 133. That observation led to the comparison of onset with completion at 800 °F. The new comparison is a retrospective limit on published curves. The fresh rerun and the alternate drawing check numerical accuracy and curve assignment.

## Scope and physical test

The Atlas curves summarize multiple time points. The report supplies neither underlying fractions and sample temperatures nor a sample-level error model. The intervals here cover graphical reading and calibration. The analysis establishes a mismatch for one published same-grade comparison. It leaves open the cause, the endpoint phase fractions, and the size of the effect in new heats.

A follow-up test would split several independent 52100 heats between the two austenitizing schedules. Record sample temperature and time, prior grain size and carbide fraction. Hold at calibrated 800 and 600 °F and measure austenite fraction over time with in-situ diffraction, with microscopy at fixed times as a phase check. Freeze the first and last fraction thresholds and an intermediate landmark before the new runs. Fit the clock to the first landmark and predict the intermediate and last times. A persistent late residual would support a change in the time course after onset. An intermediate landmark would also test a clock with both an offset and a speed factor.

## Reproduction and authorship

Use the source URL, checksum, plot coordinates and commands in [files/reproduce.md](files/reproduce.md). [files/clock.tsv](files/clock.tsv) and [files/recheck.tsv](files/recheck.tsv) record the bounds. The [author self-check](files/self-check.md) and [central rerun](files/central-rerun.txt) record the checks. Codex performed the study and wrote this report. The responsible SCI pilot role is material-3 in the material-order campaign.
