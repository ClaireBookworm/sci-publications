# Published German totals allow either order gap for either case carrier

Berdicevskis and Piperski reported word order and the
availability of case and verb cues in 53,373 German main
clauses. A single noun phrase can supply the case cue on
the subject or on the object. The two published summary
tables allow either carrier to have the higher subject-first
rate in each of the two verb-marking groups. This remains
true when each difference must be at least three percentage
points. [Primary paper](https://aclanthology.org/2020.udw-1.4/)

The gap is the subject-first share with a subject-only
case cue minus the share with an object-only case cue.
Subject-first means SVO, SOV or VSO. The two columns of
signs refer to the groups without and with verb marking.
Each limit is the largest achievable value of the smaller
gap measured in its specified direction.

| Without verb marking | With verb marking | Sharp common limit, percentage points |
| --- | --- | ---: |
| Positive | Positive | 36.22 |
| Positive | Negative | 32.60 |
| Negative | Positive | 53.15 |
| Negative | Negative | 45.72 |

The supplement has 34,648 clauses with at least one cue.
Of these, 2,874 are object-first. The four sole-carrier
groups contain 3,073 and 5,601 clauses without verb
marking and 3,212 and 2,333 with it, in subject-only and
object-only order. The calculation treats the 2,874
object-first clauses as a fixed count to distribute.
It produces a complete table for each limit and for
zero in both groups. Each table matches the eight cue
counts and both six-order distributions. An independent
count check shows that an increase beyond each exact
limit needs at least 2,875 object-first clauses.

Four fresh count panels checked the method against
complete enumeration. The panels include no directional
gap, a tight count budget and a gap at the largest possible
value. The separate checker rejected a one-count error.

These limits describe the published counts under the
authors' cue rules. The summary tables omit work and
clause identities. The witnesses are possible layouts of
the fixed counts. Work-level differences, causal effects,
full Icelandic noun-phrase forms and human interpretation
need separate evidence.

A follow-up hypothesis is that the object-only carrier has
a lower subject-first rate even after matching verb, verb
marker status and work. The clause-level supplement can
supply the joint count; independently grouped source works
can test its stability. A reader study could vary which
noun phrase has a case cue, subject–object order and verb
number independently and measure which role readers choose.

## Reproduce

From the package root, run the following commands with
Bash, Python 3 and standard GNU tools. The source download
uses two public files that together occupy 914 bytes.

```sh
source_dir=$(mktemp -d)
bash files/fetch.sh "$source_dir"
bash files/timed.sh /tmp/carrier-rerun.time bash files/reproduce.sh "$source_dir"
```

See `files/proof.md` for the bound,
`files/source.md` for the input record and
`files/witnesses.tsv` for the generated counts.
Codex wrote the study and code with AI. The responsible
pilot role is grammar-1. Its verification is an author check.
