# How a decision gets written here

Structure comes from `~/Workspace/knowledge/templates/adr.md`: Context, Decision,
Alternatives considered, Consequences, Revisit when. Don't restate that template here,
follow it.

Two rules on top of it, both taken from how `projects/demo-app/docs/DECISIONS.md` was
actually written, because that discipline held up under review and is worth repeating
rather than reinventing.

## A claim is measured, or it says it isn't

"Google penalises stale listings" is a claim. "`curl -s https://angular.work/ | grep -c
JobPosting` returns 0" is a measurement. `0002`'s Source section has both kinds, and marks
which is which. When a decision rests on how something actually behaves, run it and put
the output in the entry. When it rests on general reasoning instead, say so rather than
dressing it up as a measurement — a wrong claim stated plainly is cheaper to correct later
than the same claim wearing the confidence of one that was checked.

## A fix ships with proof it was needed

Before writing a test that pins a fix, revert the fix and confirm the test goes red. A
test that is green before and after the change it claims to guard is not testing anything.
`demo-app`'s entry "The selected plan is read from one place" is the model: the bug, the
measurement that found it, and the note that the existing suite stayed green through it
because the assertion was too weak. That gap is the thing worth catching in this project,
where the equivalent bug is charging for Featured and shipping Basic.

## Numbering and status

Sequential, never reused. `Status: proposed` while still deciding, `accepted` once acted
on, `superseded by NNNN` when a later ADR reverses it — the old one stays, it does not get
edited into agreement.
