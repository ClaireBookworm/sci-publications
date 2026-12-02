# The fitted time unit changes the apparent activation energy of two zeolite conductivity series

Pellens and colleagues measured how fast conductivity rose during zeolite synthesis from sodium and caesium silicate liquids. Both series reached half of their final rise sooner at higher temperatures. An Arrhenius slope from those half-times gives 51 kJ/mol for sodium and 76 kJ/mol for caesium. These values are unchanged if time is measured in hours, seconds or milliseconds. The coefficient of the authors' fitted power of time gives a different answer in each unit.

| Quantity in kJ/mol | Sodium | Caesium |
|---|---:|---:|
| Apparent energy from reciprocal half-time | 51.4 | 76.4 |
| Range from reading the full half-rise trace widths | 46.3 to 56.8 | 63.5 to 94.1 |
| Change in coefficient energy from hours to seconds | +73.0 | −48.4 |
| Change allowing two pixels of error per exponent center | +61.5 to +84.5 | −59.9 to −36.9 |
| Change allowing each exponent anywhere in its full visible mark | −3.1 to +142.5 | −101.0 to +5.6 |

## Which quantity changes?

The published fit describes the fraction of the observed conductivity rise as F = 1 − exp(−G tᶻ). The fitted exponent z sets the curve shape. Write t′ = c t, where c = 3,600 converts hours to seconds. Every predicted conductivity stays exactly the same when G′ = G/cᶻ. Thus ln G′ = ln G − z ln c. Define apparent energy E as −R times the ordinary least-squares slope against 1/T, with T in kelvin and the response in natural logs. Then

$$ E_{G'} - E_G = R\ln(c)\,\frac{\operatorname{Cov}(1/T,z)}{\operatorname{Var}(1/T)}. $$

This identity needs no readout of G. The left panel of Figure 5 labels its ordinate log(G/z). Division by the dimensionless z leaves the same *change* under time conversion. A common exponent at all temperatures gives zero change. A fit that uses a single exponent across temperatures makes that assumption explicit.

The reciprocal time to reach any fixed fraction has units of inverse time. A unit change adds the same constant to its logarithm at all temperatures. Different fractions can still have different temperature sensitivities. Within the fitted law, the apparent energy at 80% minus the value at 20% is −7.7 kJ/mol for sodium and +0.9 for caesium at the plotted exponents.

## Size of the effect in this experiment

The four complete temperature conditions in each series were 60, 70, 80 and 90 °C. The Figure 3 half-rise times were 53.5, 38.6, 24.1 and 11.3 h for sodium and 29.7, 13.0, 6.7 and 2.94 h for caesium. Figure 5 gives the matching exponents. As a further test, reconstruct G in each condition from that exponent and the midpoint, using G = ln(2)/t₅₀ᶻ. These reconstructed coefficients give apparent energies of 108 and 261 kJ/mol with time in hours, 181 and 212 with seconds, and 242 and 172 with milliseconds, respectively. **The rank reverses** below a time unit of about 0.12 s. This last calculation combines two published figures. It does not reproduce the absolute height of the authors' log(G/z) line. The rank for the directly read half-times survives the plotted trace-width test.

## Checks and scope

The sodium series was discovery. We froze the 10 kJ/mol threshold before viewing numeric caesium results. Both point estimates crossed it. The caesium series used separate cell charges within the same study. The paper had already described its exponents qualitatively. An automatic marker-center read and a second slope calculation gave +72.3 and −48.4 kJ/mol. Dropping 90 °C reduced the sodium shift to +0.54. All four leave-one-out caesium shifts remained negative. Allowing all four marks to take adverse extremes, including any visible error bars, admits zero shift in each series. These are deterministic figure-reading and sensitivity ranges. They do not estimate batch variation.

The original study used conductivity as a proxy for crystallization. The sodium products included several phases, and the caesium series gave ANA. The comparison concerns progress of the reported signal. Faster conductivity rise can include changes in ion transport, phase mixture or nucleation. Neither apparent energy identifies an elementary reaction barrier. Independent preparations with simultaneous phase-resolved diffraction and conductivity could test whether the higher midpoint energy for the caesium series persists in the crystalline fraction. Freeze the phase, crossing fractions and clock origin before testing new charges.

## Reproduction

Download the source PDF specified in files/sources.md as paper.pdf in an input directory. Run the following in the result directory with Python 3 and Poppler pdfimages available.

~~~sh
sh files/replay.sh /absolute/path/to/input
~~~

The command checks the SHA-256, extracts two images to temporary storage and repeats the calculations. Compare stdout with files/central-rerun.txt. The package contains derived readings and author code. AI research and writing by OpenAI Codex (GPT-6), responsible SCI pilot role material-1. The self-check is an author check.

[Primary paper, Pellens et al.](https://doi.org/10.1039/D1FD00093D)
