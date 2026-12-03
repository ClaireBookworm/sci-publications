# Eight equal exposures control linear phase and gain drift in two-peak diffraction

A diffraction detector can record two phase peaks in different time windows. A phase fraction or the count gain can change between windows. We ask how to set the exposure order so that both changes are accounted for in a single block.

Use eight equal windows with an equal time step between their centers. The letters in `ABBABAAB` identify the measured phase in each window. This is the shortest equal-count schedule that exactly recovers the simultaneous gain-weighted phase fraction for every linear gain and linear fraction in the model. Exchanging A and B gives the only other eight-window schedule with this property. The result concerns mean signals with calibrated phase responses.

## Evidence and test result

The discovery search used every equal-count schedule of lengths 2, 4, 6 and 8. Two complementary schedules out of 70 worked at length eight. Neither shorter blocks nor a four-window ABBA block could match both time moments. In a linear stress case, gain ranged from 0.7 to 1.3 and phase fraction from 0.2 to 0.8. The result was 53.86%, compared with a midpoint fraction of 50%.

Two new affine cases gave exactly zero error with the eight-window schedule. Recording the A windows first produced errors of −13.74 and +9.95 percentage points. A repeated ABBA schedule gave errors of +0.14 and +0.06 points. The true-zero control returned zero with every tested schedule. Two higher-order cases produced nonzero errors and attained the predicted contrast bound. Moving the penultimate slot by one quarter of the time step gave +0.184 points of error in the first affine case. Raising the calibrated A response by 5% gave +1.183 points in the second. Exact integration and a separately written quadrature check agree across all 22 held schedules and attacks.

## Why the exposure order matters

Let $g(t)>0$ be shared gain and $f(t)$ the fraction of A. The calibrated A count rate is $x(t)=g(t)f(t)$. The B rate is $g(t)-x(t)$. Define $X_A$ and $X_B$ as the means of $x$ over the respective windows, and define $G_A$ and $G_B$ in the same way for $g$. The ratio from the two observed signals is $X_A/(X_A+G_B-X_B)$. The simultaneous target is $(X_A+X_B)/(G_A+G_B)$.

For a guarantee over all linear fractions with constant gain, the two groups must have the same mean times. To see the necessity, choose $f$ near a constant $F$ different from $1/2$, with a small linear slope. The unequal means then give a nonzero first-order ratio error. Once the first moments match, both gain means equal $G$ for linear gain. Then the systematic error is
$$
\widehat F-F=\frac{(1-2F)D}{2(G+D)},\qquad D=X_A-X_B.
$$
Here $F$ is the simultaneous target for the actual exposure windows. With nonzero linear slopes in $f$ and $g$, the product has a quadratic term. If second moments differ, that term gives nonzero $D$ and an error for some $F\ne 1/2$. Thus the two moment conditions are also necessary for universal exactness. A common exposure width adds the same term to both second moments.

Number the slots from 0. At lengths 2 and 6 the total index sum is odd, so equal sums are impossible. At length 4 the only equal-sum split is $\{0,3\}$ and $\{1,2\}$. The squared sums are 9 and 5. At length 8 the split $\{0,3,5,6\}$ and $\{1,2,4,7\}$ has equal sums of 14 and equal squared sums of 70. The unique split up to phase exchange was checked by two enumerations.

For a fixed common window shape and slot spacing $h$, four times $D$ is the finite difference $(1-E_h)(1-E_{2h})(1-E_{4h})$ of the window-averaged $x$, with $E_a$ the time shift by $a$. Apply the fundamental theorem of calculus three times. If $|x'''|\le M$ on the full time interval and the window weights are nonnegative and sum to one, then $|D|\le 2h^3 M$. A cubic $x$ with constant nonzero $x'''$ attains this contrast bound. With affine gain and $G>2h^3 M$, the fraction error is at most $|1-2F|h^3M/(G-2h^3M)$.

The weighted target can differ from the fraction at the center. With affine $g=g_0+g_1t$ and $f=f_0+f_1t$ on a clock centered at zero, the difference is $g_1f_1\langle t^2\rangle/g_0$. The brackets denote the mean over all exposure windows, including their durations.

## Scope and reproduction

The model assumes the two calibrated phase responses are linear in their phase amounts and share the same gain at each time. It uses deterministic count means. Count noise, phase-specific drift, motion of a peak outside its window, and an unmeasured settling period can change the error. The public iron spin-crossover study documents the physical need for thermal-age matching, but it supplies no verified age match or independent confirmation of this scan design. The proposed test and source limits are in [sources.md](files/sources.md).

Run `sh files/run.sh files /tmp/phase-replay` from the result directory with Python 3. Compare the generated files with the archived outputs in `files/`. The held plan, two algorithms, rerun output and author self-check are included. The material-3 pilot role is responsible for this AI-authored analysis.
