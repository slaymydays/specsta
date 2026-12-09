# The decision gate

Runs before anything except `decisions.md` is written to disk.

Its job: every decision is taken by someone with the standing to take it, and
written down where the next person or agent will find it.

## 1. Resolve

Work down this list and stop at the first source that answers the question.
The adapter says where each lives.

1. **Binding decisions.** Do not reopen one silently. If one looks wrong, say
   so and stop; do not quietly diverge.
2. **Acceptance criteria and requirements** of the unit. Changing them is a
   planning change, not an implementation choice.
3. **Project context.**
4. **Confirmed entries in `decisions.md`.** Binding.
5. **Provisional entries in `decisions.md`.** Not binding, but not open either:
   follow the answer and cite its number. If this group's work shows it is
   wrong, add a note under the entry. Do not quietly diverge from it.

A question these sources already answer is not open. Do not ask it.
Re-asking settled questions trains people to answer on autopilot, which is
how a bad decision gets waved through.

## 2. Map the group to its criteria

Before any other question: which acceptance criteria does this group satisfy?
Take them from the spec as the adapter describes, name each one, and record
the mapping in `decisions.md` under the group's heading. If no criterion maps
to the group, stop (invariant 4).

## 3. Escalate what is left

What is still unresolved is a genuine open decision. What happens next depends
on whether a person is present.

**The invocation says which mode applies; it is never inferred.** If it says
nothing, assume attended. One exception: a run with nobody at the other end is
unattended, whatever it says. If the agent cannot ask a question, or nobody is
waiting for the answer (for example `CI=true`), it is unattended.

### Attended

Ask all open questions together, in one round. Give each option its
consequence, not just its name: the reader chooses between futures, not
vocabulary. Record the answers in `decisions.md` as **confirmed**. Then write.

### Unattended

Nobody is there to ask, so the run decides provisionally and goes on. A
person confirms or reverses each answer on the pull request before merging.

1. Record each open question in `decisions.md` under the group's heading as
   `### O<n> — <the answer in one line> · **open**`. The body says what was
   unclear, the options and what each costs, and which was taken and why.
   Number entries continuously across the unit.
2. Record anything decided on the way that follows from the specs but is not
   written in them as `· **recorded**`. It needs no answer, but a person can
   still reverse it.
3. Choose the option that is **easiest to undo and fails safe**: refuse rather
   than allow, fail visibly rather than silently.
4. **Do not choose** if every option is expensive to reverse, if one would
   contradict a binding decision, or if the answer would depend on another
   **open** entry. Commit the entry and stop, and say what was not done.
5. List the open entries in the pull request body by number.

## 4. When a person has answered

Answers usually arrive on the pull request and are worked in on the same
branch before it merges. Mark the entry `· **confirmed** (<PR>, <date>)` and
keep its reasoning. A reversed entry is fixed in the code first, then marked
`· **reversed**` with the new answer.

specsta writes decisions only to `decisions.md`. It never edits the spec
tool's planning files to record one.

## 5. Write back

Any decision taken during the work, including one resolved by simply doing
it, is recorded in `decisions.md` before the branch is pushed.

## The file

```markdown
# Decisions — <unit>

## Group 2 — Profile system

Criteria: profiles: Profile definitions / Core profile contents; …

### O3 — Unknown profile names are rejected · **open**
…
```

## Why this shape

The record is how decision-making is handed over gradually. When
`decisions.md` comes back with almost no open entries, and people confirm
rather than reverse the provisional ones, unattended work has earned more
room. Until then that record is the evidence, not anyone's confidence.
