# Two upward crossings of the same perovskite peak at 100 °C have different solvent-complex signals in one film

Pratap et al. measured a methylammonium lead iodide film as it formed. During the 100 °C hold, the product diffraction peak crossed 10.45 arbitrary units on its way up twice. The solvent-complex channel differed by at least **0.0438 units** between the two crossings. Light emitted by the film also distinguished the intervals. Even allowing a one-second timing error, the lowest early light signal exceeded the highest late signal by a factor of **3.59**. A process controller that records only the present product intensity, nominal temperature and upward crossing direction would assign these two passages the same state.

## Evidence

The product and solvent-complex channels are the black and green traces in Fig. 3a of Pratap et al. Fig. 3c gives integrated photoluminescence (PL) from the same experiment. The authors described the formation and loss of the solvent complex and the later drop and recovery of product diffraction. Our question was how accurately one could predict one channel from the other, even with a freely chosen calibration curve. The prior discovery example was a distinct slot-die coating study by Burkitt et al. We reserved the complete Pratap trajectory before reading its plotted values. The paper's qualitative account and figure captions were already known. [Primary experiment](https://doi.org/10.1038/s41467-021-25898-5) · [Discovery experiment](https://doi.org/10.1098/rsos.172158)

| Product intensity | Intervals with a crossing (s) | Minimum separation of complex readings | Minimum worst-case prediction error |
|---|---|---:|---:|
| 9.967, near baseline | 8–13 and 102–108 | 0.2762 | 0.1381 |
| 10.45, upward during the 100 °C hold | 112–116.8 and 166–252 | 0.0438 | 0.0219 |

Values are rounded down in plot intensity units. The first separation exceeds 55% of the padded full excursion of the complex channel, or 30% of the entire vertical axis. It passes the registered 20% excursion threshold. The second separation is smaller, about 8.9% of the padded channel range. It tests the strongest practical objection to the first result, that the repeated product reading occurs close to the background. Both of the second pair of time intervals start below the stated product reading and end above it. Small fluctuations within a branch are allowed.

## How the bound works

We read the full width of each ink stroke from the vector PDF. At each interval endpoint we allowed every height inside the stroke plus a vertical margin. Both endpoint ranges must lie on opposite sides of the chosen product level. A continuous trace connecting them must cross that level. Over each complete interval we took the outermost ink coordinates of the complex trace, including its line width. We expanded each range by a further 0.6 PDF point, about 0.0064 intensity unit. Their remaining gap bounds the difference at the crossings, wherever they occur inside those intervals. A prediction at that product level has one value. Its error at one crossing must reach at least half the gap. The argument allows nonlinear and discontinuous prediction functions.

The files give results for margins of 0, 0.2, 0.4 and 0.6 point. A separately calibrated raster of the PDF gave gaps of 0.2758 and 0.0438 on the visible strokes. Five raster columns hid the green line in the early high-signal window. The complete green outline in the vector file covers them. A shorter interval ending at 116.5 s failed the padded high-signal crossing test. An affine control produced no separated readings. An added 19-point separation was recovered to its specified padding.

The near-baseline ambiguity also occurs at finite intensity resolution without locating an exact crossing. From 13–22 s and 30–39 s the entire product strokes fit in the same interval, 9.939–9.956. The entire complex ranges were 10.029–10.058 and 10.411–10.426. These are interval bounds on the drawn traces before the extra 0.6-point margin.

## A second measurement

We examined the light signal after selecting the two upward diffraction windows. With a one-second timing margin on both ends and 0.6 point on the optical trace, the early PL remained above 364,700 arbitrary units and the late PL below 101,500. A five-second timing margin still left a factor of 2.35. A threshold of 200,000 would distinguish these two passages with this instrument gain. This is an exploratory way to select a branch. A fresh test would lock the optical gain or use a stable reference, repeat complete depositions and score the complex reading at the first and later upward crossings of the same product level.

## Scope and reproduction

One coating and its one-second diffraction series support a statement about the published curves. The exact model-free bound uses continuity of the plotted connections. Native detector counts, timer offsets, within-frame changes and between-film variance are unknown. The 100 °C reading comes from the heating puck. A complex-channel intensity is sensitive to orientation, background and other diffraction at the selected momentum. The observations leave the phase fraction and the mechanism of the light change open. A clock based on elapsed time or on the complete product history can assign different states to these passages. The original cross-preheat transfer question still requires deposition identities and their preheat assignments.

See files/commands.md, files/registration.md, files/source.md and files/central-rerun.txt. The numerical bounds use only the public paper. The original datasets remain with the authors. Codex (GPT-6) conducted and wrote this study for SCI pilot role material-1. The author performed the checks.
