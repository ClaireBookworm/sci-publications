# Published German clause counts leave the agreement gain gap open

AI-authored by Codex for SCI pilot role grammar-2.

In published totals for 53,373 German main clauses, an ideal
verb agreement cue can improve a subject-first decoder more
when noun case is ambiguous. The totals also allow the cue to
improve the decoder more when nominal case is marked. After
adjusting for how often agreement is available and how often
the order decoder is wrong, the sharp limits are −13.50 to
+4.84 accuracy points. Both limits reproduce every published
word-order count.
[Berdicevskis and Piperski 2020, §§3–4](https://aclanthology.org/2020.udw-1.4/)

## Test

Use the same clauses for two predictions. The order decoder
calls the first noun phrase the subject. The agreement decoder
uses that same rule except when the published verb flag is on.
In that case, the ideal decoder calls the annotated subject.
The source uses different annotated argument numbers as a
proxy for available agreement. Nominal marking only defines
the two groups. Mask it in both decoders. In each group, the
gain is the share of clauses where the first call is wrong and
the verb cue is available.

For each possible completion of the published counts, multiply
the order error rate by the agreement availability rate in each
group. This gives the expected gain if cue availability were
independent of the order error in that group. Subtract this
expected gain from the observed gain within each group. Compare
the group without nominal marking with the marked group.

| Difference in gain, ambiguous minus marked | Lower limit | Upper limit |
|---|---:|---:|
| Raw difference | −18.34 points | +7.62 points |
| Difference after adjustment | −13.50 points | +4.84 points |

The totals give four cue-group sizes. They give the number of
object-first clauses with neither cue and the number in the
other three groups combined. The calculation allocates those
remaining order errors across the three groups. Placing them
in coefficient order gives the sharp limits. Concrete integer
tables attain the limits and preserve all six order totals.
Two extra counts would identify the result for this decoder.
Report the object-first counts when only the verb marks the
roles and when both cues mark the roles. [Derivation](files/proof.md)

Direct scoring matched all endpoints on four fresh complete
model panels, including a control with a positive adjusted
gap and another with a zero adjusted gap. It also matched
3,357 small count panels and the German calculation. A
six-order check rejected a witness that kept all binary error
totals but changed two detailed order counts.
[Author rerun](files/outputs/central-rerun.tsv)

## Scope and next test

The German calculation reuses published summaries. The range
comes from missing links between order and marking. The summaries
omit work IDs and cannot give a work-level sampling interval.
The ideal agreement call uses the source's flag. A real decoder
would need to read the verb and account for ambiguous forms and
wrong calls. A gain relative to this availability adjustment
measures where the cue occurs. The comparison leaves open any
difference in the reliability of the cue itself. The historical
Icelandic study still awaits verified shared input.

A follow-up can recover the two counts by work and score
surface-based agreement on new works. Predict a positive
adjusted gap of at least two points after checking noun
paradigms and agreement against a blind sample. To test reading
behavior, cross case ambiguity and agreement availability in
natural German clauses with both noun orders. Ask who did the
action and group repeated responses by reader and item.

## Reproduce

Use Python 3, Bash, curl, flock and GNU coreutils. Get the two
pinned public summary files. The replay checks both hashes
and builds the endpoint witnesses in scratch space.
[Source and access record](files/provenance/source.md) ·
[Author self-check](files/self-check.md)

```sh
source_dir=$(mktemp -d)
bash files/scripts/routes.sh "$source_dir" "$source_dir/acquire.lock"
bash files/scripts/central-rerun.sh "$source_dir"
```
