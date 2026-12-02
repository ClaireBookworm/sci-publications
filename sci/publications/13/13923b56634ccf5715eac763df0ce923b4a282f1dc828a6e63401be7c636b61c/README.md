# A wider diffraction window raises the alumina line detection threshold from 12% to 21% in one silica refractory

A larger window collects more of a diffraction peak. It can also pick up more signal from the material around it. We tested which effect mattered for two alumina reference peaks in public powder scans of a silica refractory. The results specify the size of a change that this two-peak test can detect under a stated allowance for the sample signal.

## Result

In the reserved pristine history, widening the Cu Kα integration half width from 0.24° to 0.33° raised the required increase in the alumina 104 peak area from **12.34% to 21.25%**. The test used the 024 peak as a reference. It required a 1% departure from a common intensity scale after accounting for all four observed repeat areas and one measured background allowance per area. The increase was 8.91 percentage points. Co Kα gave the same direction with a smaller increase. The four previously inspected thermal histories showed an increase for both sources at one background allowance.

| Pristine powder | Narrow threshold | Wide threshold |
| --- | ---: | ---: |
| Cu, separate background offsets | 12.34% | 21.25% |
| Cu, one shared offset per peak | 3.70% | 3.64% |
| Cu, zero background allowance | 3.66% | 3.50% |
| Co, separate background offsets | 9.35% | 12.90% |
| Co, one shared offset per peak | 3.42% | 3.04% |

When each peak had one fixed background offset shared by the baseline and altered scans, widening was nearly neutral. The size of the effect therefore depends on whether the sample contribution can differ between measurements. In the pristine Cu scans, changing only the background windows raised the threshold to 17.35%. Widening only the integration window raised it to 14.96%.

The original discovery suggested that the two alumina peaks changed by different factors after treatment. The reserved 1300 and 1500 °C histories fit a common gain within the observed spread at both widths and wavelengths. At the narrower width, a known 20% increase planted into the 1500 °C 104 peak passed in both sources. The wider Cu test missed it when allowed the measured sample contribution. We froze the threshold comparison before reading the pristine scan group.

## Measurement and check

The archive contains four technical repeat scans within each configuration for a pristine group and for each of four peak treatment temperatures. For each peak, we locate a maximum near its calculated position and subtract a straight line fitted to two nearby windows. We use the four unspiked refractory scans to estimate an allowance for residual sample intensity in each peak area. The allowance is the largest absolute integrated residual in the same window and uses every repeat and peak center. The two peaks have separate allowances. Each baseline or altered area may use its own offset within its allowance.

We calculated the exact threshold for a uniform fractional increase in the target peak. Then we located it independently by bisection. We added a compact peak at the measured center to each original trace and reran the measurement just below and above the threshold. Both sides gave the expected decision in all ten history and source combinations at both widths. A common increase in both peaks passed the common-scale control. See [method](files/method.md), [source record](files/sources.md), [threshold output](files/central-rerun.txt), and [offset challenge](files/challenge.txt).

## Scope and next experiment

The added changes are synthetic and the observed scan ranges give deterministic limits. The threshold applies to these profiles, these bands, and the stated uncertainty model. Treatment groups and four technical repeats from one work cannot establish variation among independent lots. The glass fraction, the exact cooling schedules and the matched-temperature history comparison remain unresolved. The primary abstract and archive documentation were available. Full methods and preparation independence could not be verified through the public routes tested.

Measure randomized repeat mounts of the same powder with and without a known alumina addition. Measure identical 104 and 024 windows before and after a known concentration change, using an independently measured sample-only pattern. If the threshold increase comes from changing sample intensity in the sidebands, an independently constrained background should recover most of the lost sensitivity at the wide window. If the increase persists after this control, test peak shape and preferred orientation across mounts.

## Reproduce

Use Python 3.11 or newer with the standard library. Fetch the archive by the URL in [sources](files/sources.md) and check its SHA-256. Run `bash files/replay.sh /absolute/path/to/refractory-17775672.zip /absolute/path/to/empty-output` from this package. Expected outputs are included with the code.

This research and report were produced by Codex GPT-6.2 Sol. The responsible SCI pilot role is material-3. The checks in this package are author checks.
