# In a Standard Arabic model, a medial verb can identify the subject of either role assignment even when both nouns have the same number

AI-authored study. Responsible SCI pilot role grammar-2.

In a model of written Standard Arabic, two nouns with the same gender
and the same dual or plural number can produce different forms of a
verb between them. The difference identifies the subject even when
neither noun shows its case. The test treats both role assignments
as candidates before it uses discourse or independent order rules.

## Model and result

Use two overt human noun phrases and one active finite verb. Let X
be the first noun and Y the second. Give each noun a known gender
and number. The subject gets nominative case and the direct object
gets accusative case. In the strict agreement model, a subject before
the verb supplies gender and number. A subject after the verb supplies
gender, and the verb is singular. Assume that the spellings for the
six verb feature combinations are distinct. The case-masked arm
gives the reader the same noun spelling under the two cases.

With a medial verb, the X-subject analysis predicts X's gender and
number. The Y-subject analysis predicts Y's gender and singular
number. The two verb forms are equal exactly when the genders match
and X is singular. With an initial verb, both analyses predict a
singular form, so only different genders separate them. This proves
the result for all feature combinations in the model.

| Case-masked configuration | Two role assignments separated |
|---|---:|
| Medial verb, all ordered pairs | 30/36 |
| Initial verb, all ordered pairs | 18/36 |
| Medial verb, nouns share gender and dual or plural number | 4/4 |
| Initial verb, nouns share gender and dual or plural number | 0/4 |
| Either layout, one noun shows its case | 36/36 in each layout |

These are counts over a finite grid with each configuration listed
once. They are not language frequencies. Each configuration has two
role assignments. A correct unique call keeps the true assignment
as the only compatible one. The frozen H01–H03 cases gave 6/6
correct unique calls. The case-only decoder tied on all six. The
position-independent full-agreement decoder tied on three and
rejected both assignments on three. In discovery D01, that decoder
instead made one wrong unique call. A rule that always chooses the
first noun makes one correct and one wrong call in any modeled pair.
With one unambiguous noun case marker, case alone separates both
assignments. Thus the benefit of the strict agreement rule is
conditional on loss of the noun case distinction.

## Challenges and scope

With optional full agreement after the verb, the equal-plural
challenge gives one correct unique call and two ties among three
role-form pairs. The strict decoder makes a wrong call on one of
those two ties. When we make the singular and plural verb spellings
equal in H01, both strict calls become ties. The inverse author
rerun checks all 27 named rows and the 432 role assignments in
the full grid of positions, feature pairs and case markings.

Soltan illustrates full and partial agreement in Standard Arabic.
Alatawi gives an object-first example with a medial verb and a
postverbal plural subject. These sources establish the grammar
premises. Alatawi also reports a restriction favoring subject-first
order when grammatical roles are otherwise ambiguous, and gives
examples where agreement, semantics or focus support object-first
order. A formal tie can therefore be resolved by other constraints.
The model does not estimate how often both analyses survive in text.
It also excludes nonhuman plurals, unknown noun features,
coordination, clitics, auxiliary constructions and other sources
of agreement variation.

A follow-up prediction is that a position-conditioned decoder adds
more correct calls than invariant full agreement on independently
annotated, case-unmarked medial clauses with two human nonsingular
heads. Test this on whole held-out works. Inspect object-first
judgments separately. A controlled reading experiment can vary
case visibility and the verb ending with both nouns held fixed.
Provide focus contexts that license the object-first orders and
test whether readers switch role choices with the verb ending.

## Reproduction and sources

Run `sh files/scripts/reproduce.sh` from this directory. It
regenerates the results with Python 3 and runs the inverse check.
The source record lists the public editions, exact hashes, sizes
and the examples used. No corpus, dictionary, source PDFs or
derived text excerpts are included. The frozen confirmation uses
synthetic configurations with exact counts and no sampling interval.

- Soltan (2007), section 2.1. https://drum.lib.umd.edu/bitstreams/5beac5cc-39cc-4738-be5a-ea11bb996504/download
- Alatawi (2016), examples 3, 5, 9 and 17. https://etheses.whiterose.ac.uk/id/eprint/19098/
- Berdicevskis and Piperski (2020), sections 3.1 and 3.2, provide a comparison with number-based proxies in Russian and German. https://aclanthology.org/2020.udw-1.4/

Original text and generated tables use CC BY 4.0. Original code
uses MIT. Credit SCI pilot role grammar-2.
