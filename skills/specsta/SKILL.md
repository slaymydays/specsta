---
name: specsta
description: The specsta procedures — decision gate, implementing one task group of an OpenSpec change, and the review (reviewer, fixer, verifier, reporter). Load when running /specsta:init, /specsta:implement or /specsta:review, or when acting as one of the specsta agents. Not for ordinary code changes.
---

# specsta

A review and governance layer over a spec tool. The spec tool plans; specsta
gates decisions, implements one group at a time, reviews it with separated
roles, and hands it to a person.

Read `.specsta.yml` in the repository root first. Then read the adapter it
names, in `adapters/<adapter>.md` next to this file. Procedures speak only in
the vocabulary below; the adapter says where each term lives.

| Term | Meaning |
| --- | --- |
| Unit of work | The change being implemented |
| Group | One shippable slice of the unit's tasks |
| Acceptance criteria | What must be observably true when a group is done |
| Binding decisions | What has been decided and must not silently change |
| Provisional decisions | Answers taken without a person, awaiting confirmation |
| Project context | Mission, stack and constraints of the project |
| Closeout | How a finished unit is validated and archived |

## Procedures

Read the one you need, plus `references/gate.md` before writing anything.

| Procedure | File | Who |
| --- | --- | --- |
| Decision gate | `references/gate.md` | everyone, before writing |
| Implement one group | `references/implement.md` | implementer |
| Review | `references/review.md` | reviewer |
| Fix | `references/fix.md` | fixer |
| Verify | `references/verify.md` | verifier |
| Onboarding docs | `references/report.md` | reporter |
| Closeout | `references/closeout.md` | after the last merge |

## Invariants

Not configurable.

1. Nothing but `decisions.md` is written before the decision gate has run.
2. One group per branch. Branches stack: group N+1 starts from group N's
   branch. Later work is noted, not done.
3. A group that cannot ship alone is a planning bug: stop and propose a re-cut.
4. Acceptance criteria come from the spec, never from the implementer. A group
   with none is not implemented.
5. The reviewer does not edit, and the fixer does not review. Findings are
   numbered on the pull request; the fixer answers each one.
6. One review, one fix, one verify, then a person. No agent merges or
   approves. Disputed and escalated findings go to a person.

## Configuration

```yaml
version: 1
adapter: openspec
check: "npm test && npm run lint"   # "the checks are green" means this exits 0
branch: "{change}/{group}"
docs: docs/onboarding
review:
  verify: true
  rounds: 1        # fixed in v0.1
```

## State

State lives in the repository, in prose a person reads: the unit's files,
`decisions.md`, pull request comments, the onboarding docs. Nothing durable is
kept only in an agent's context. A decision that exists only there did not
happen.

**Fail visibly.** Every stop says what was not done and why.
