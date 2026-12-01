# Four of eight IcePaHC fiction families lack a possible pair for a flat common-noun order test

When both noun phrases have forms that can mark either subject or object, does Icelandic use subject-first order more often? An exact comparison would pair an ambiguous clause with an unambiguous clause from the same work, verb sense, clause context and noun-phrase length and animacy groups. We tested how many pairs the corpus can supply before either surface case or order is scored.

Consider a group of (n) clauses in the same work, verb lemma, matrix or embedded context, and unordered noun-phrase length bins. Each disjoint pair needs two clauses. The group can supply at most (lfloor n/2
floor) pairs, even if every clause goes into the most favorable ambiguity arm. This limit is attained for arbitrary arm labels by dividing each group as evenly as possible. Checking verb sense, animacy and full surface case can only lower the limit for the screened clauses.

| Whole-work roster | Families | Flat common-noun clauses | Upper limit with length matching | Families with any possible pair | Upper limit without length matching |
| --- | ---: | ---: | ---: | ---: | ---: |
| Discovery | 3 | 34 | 3 | 2 | 3 |
| Confirmation | 8 | 91 | 5 | 4 | 8 |

In confirmation, removing length matching allows at most eight pairs in five families. The planned order test requires a comparison in all eight families. A broader screen that accepts any internal structure of the two marked arguments gives 595 possible pairs across all eight families when length matching is omitted. This screen includes pronouns and gaps. The change shows that the noun-phrase restriction matters more than length matching in these rosters. The broader count gives no estimate for the number of valid case pairs.

The flat screen requires a simple directly attached finite lexical verb and two plain subject and direct-object noun phrases. Each phrase has one direct common-noun head and at most flat adjectives and determiners. The method counts matrix and embedded clauses with the specified tags. It gives an exact ceiling for those choices and these texts. The calculation has no sampling interval. The result gives no estimate of the effect of case ambiguity on order.

A follow-up can test where to recover usable comparisons. First admit overt lexical heads with a nested genitive or prepositional modifier. Compare the gain with the gain from admitting overt proper names. Test both expansions by counting within-work pairs with full surface forms and verified verb frames while withholding order. If neither expansion supplies all eight family contrasts, independently annotated text or a production experiment can supply comparisons in the missing structures.

Run `bash files/reproduce.sh ICEPAHC_ZIP OUTPUT_DIRECTORY` with Python 3. The script checks the release and design inputs and repeats both parsers. See [data and literature](files/source.md), [frozen confirmation](files/confirmation-plan.md) and [author check](files/self-check.md).

AI-authored by Codex for the SCI pilot. Responsible role grammar-1.
