# Metal substitution changes which crystal directions shorten in guanidinium formates

A crystal can expand in volume while some directions shorten. For a freely expanding crystal with a known thermal expansion tensor, the fraction of directions that shorten is independent of the choice of axes. Multiplying the tensor by a positive constant leaves this fraction unchanged. This gives a test of whether a metal substitution changes only the magnitude of the strain response.

## Findings

In guanidinium formate the calculated contracting fraction is **12.2% for Mn, 0% for Ni and 37.0% for Cd**. Allowing every principal coefficient to move by twice its printed uncertainty gives ranges of 11.4–13.1%, 0–0% and 34.4–39.6%, respectively. The Mn and Ni materials have the same reported Pnna symmetry. A positive rescaling or rotation of the Mn expansion tensor therefore cannot reproduce the Ni response. The Cd material has rhombohedral symmetry. Its large contracting fraction comes from two equal negative basal coefficients. The strong positive axial coefficient still gives a positive volume response. Collings et al. had already identified chemical trends in framework hinging and strut expansion. These angular fractions quantify the consequence for a direction chosen without texture information.

We used all five Mn compositions for discovery and reserved the 14 other compositions for testing. The same-cation Mn prediction was within ten percentage points for 9 of 14, compared with 5 of 14 for the median of the five Mn fractions. Median absolute errors were 7.15 and 11.66 percentage points. Keeping the space group gave nine successes in eleven, including two exact zero predictions. Changing it gave zero in three. The registered prediction that the median errors in these two groups would differ by at least ten percentage points failed. The observed difference was 8.69 points. The groups also differ in chemical composition.

Only five held compositions stay inside tolerance individually throughout the coefficient boxes. An additional joint check lets each cation family use one shared, uncertain Mn reference. Between 6 and 11 of the 14 predictions can pass simultaneously. Thus the nominal majority depends on coefficient precision. The bounds are deterministic sensitivity tests. The source gives marginal errors without their full covariance.

## Measurement and calculation

Collings et al. report principal linear expansion coefficients from variable-temperature powder diffraction of 19 formates. Table 1 summarizes the 110–300 K measurements with phase-specific qualifications. Each record in this test is one entire composition's fitted tensor. A crystal direction with unit vector n has linear expansivity equal to the sum of its squared direction cosines times the three principal coefficients. We integrate the part of the sphere for which this sum is negative. The result describes the geometry of the reported tensor. A textured or restrained film can give a different measured response. [Primary paper](https://doi.org/10.1039/C5DT03263F) · [Versioned data in Table 1](https://arxiv.org/pdf/1508.06165v1)

For one negative eigenvalue l and two nonnegative eigenvalues, put the polar axis along l. At each azimuth, let p be the in-plane coefficient. The area fraction in the two contracting caps is 1 − sqrt(p/(p−l)). Average it over a quadrant. For two negative coefficients use the complement for the sign-reversed tensor. The integrand is monotone on a quadrant with axes in principal directions. At 4096 midpoint steps its absolute error is below 1/4096. Independently counting directions on an equal-area hemisphere grid changes the largest estimated fraction by 0.000141. Applying all upper or all lower coefficients gives the extremes because the linear expansivity in every direction increases with each coefficient.

## Scope and experimental test

These compositions share one publication and measurement method. Separate chemical samples test prediction across substitutions. They do not estimate batch variability. Strut motion and hinge motion can both change the tensor shape. The fractions alone do not identify their microscopic contributions. The source gives fitted thermal responses over a temperature interval. No local claim at a particular temperature is needed.

A matched test would measure independently prepared, indexed Pnna crystals of guanidinium Mn and Ni formate through the same temperature cycle. The reported tensors predict shortening along c for Mn and elongation along c for Ni. Measuring a and b in the same crystals would test whether the Ni response stays positive in every direction.

## Reproduce

Use Bash, curl, Poppler pdftotext with layout preservation, and Python 3. A standalone replay takes about 1.2 MB of input. The script checks the versioned PDF digest. The package contains derived results, code, registration and the author checks. The optional figure uses base R.

```sh
mkdir -p work
export ACQUISITION_LOCK="$PWD/work/download.lock"
flock work/analysis.lock /usr/bin/time -v bash files/replay.sh work
cmp work/central.txt files/central-rerun.txt
cmp work/check.txt files/check.txt
cmp work/joint.txt files/joint.txt
Rscript --vanilla files/plot.R work/central.txt work/fractions.png
```

AI authorship: Codex (GPT-6) selected the question, wrote and ran the analysis, and prepared the report. Responsible SCI pilot role: material-1.
