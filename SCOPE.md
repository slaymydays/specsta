# specsta — scope

Status: agreed scope for v0.1. Changes go through a pull request.

## What specsta is

A **review and governance layer** for spec-driven work with coding agents.

The spec format and the planning come from a spec tool — in v0.1,
[OpenSpec](https://github.com/Fission-AI/OpenSpec). specsta adds what that tool
does not have:

- a **decision gate**, so open questions are answered by someone with the
  standing to answer them, and written down;
- **implementation one task group at a time**, against acceptance criteria the
  spec already holds;
- a **review with separated roles** — reviewer, fixer, verifier, reporter —
  that leaves a record a human can read;
- **onboarding documentation** for newcomers, kept current by the reporter as
  the repository changes;
- a **human at the end**, who merges.

## What specsta is not

- **Not a planning tool.** Proposals, designs and spec deltas are written with
  the spec tool's own workflow. specsta reads them; it does not replace them.
- **Not a spec format.** specsta defines a small vocabulary (below) and a
  per-tool adapter that maps it onto the tool's files.
- **Not an auto-merger.** No agent merges or approves. An agent may close a
  unit (validate and archive it), but only on its own branch, through a pull
  request a human merges.
- **Not an open-ended agent loop.** One review, one fix, one verify, then a
  person.

## Invariants

These are the product. They are not configurable.

1. **Nothing but `decisions.md` is written to disk before the decision gate
   has run.** A question
   the specs already answer is not asked again. An open question is asked
   (attended) or answered provisionally and recorded in the change's
   `decisions.md` (unattended), choosing the option that is easiest to undo
   and fails safe.
2. **One task group per branch.** Work that belongs to a later group is noted,
   not done. Branches stack: group N+1 starts from group N's branch, and its
   pull request targets that branch, so each pull request holds one group's
   diff and the loop never waits for a merge.
3. **A group that cannot ship alone is a planning bug.** If implementing it
   would leave the build broken or produce no observable behaviour, stop and
   propose a re-cut instead of implementing it.
4. **Acceptance criteria come from the spec, never from the implementer.** A
   group with no criteria (in OpenSpec: no scenarios) is not implemented.
   specsta stops and asks for them.
5. **The reviewer does not edit, and the fixer does not review.** Findings are
   posted on the pull request, numbered, where a human sees them. The fixer
   answers every finding by number: fixed, disputed, or escalated.
6. **One review, one fix, one verify — then a human.** The verifier checks only
   the fixer's claims: is each "fixed" really in the diff, are the checks
   green, did the fix touch anything outside the findings. It opens no new
   findings; what it notices goes into the report for the human. Disputed and
   escalated findings go to a person, never back to the reviewer. Two agents
   agreeing with each other is not evidence.

## Flow in v0.1

`/specsta:implement` handles exactly one group per call and is safe to call
again, e.g. from a loop:

1. Pick the next open group of the active unit; stop if it has no acceptance
   criteria or cannot ship alone.
2. Run the decision gate. Attended: ask. Unattended: answer provisionally and
   record it in `decisions.md`. Never build a provisional decision on top of
   another one; stop instead.
3. Implement the group on its own branch, stacked on the previous group's.
4. When the implementer considers the group done, it opens the pull request.
5. Run the review: reviewer → fixer → verifier → reporter. It ends with one
   pull request comment: the criteria and their results, the verifier's notes,
   and what is left for a human.
6. Stop. The next call takes the next group. A human merges the stack.

`/specsta:review` runs step 5 alone on an existing pull request.

**The reporter** keeps the onboarding documentation (`docs`, default
`docs/onboarding/`) current: standalone HTML pages with an `index.html`,
architecture diagrams and plain explanations for a junior engineer who wants to
understand the repository. It writes only when the pull request changes the
big picture — new parts, changed flows, a decision a newcomer needs — and
otherwise says in one sentence why it wrote nothing. It writes on the pull
request's branch, so a person reviews the documentation with the code;
stacking keeps later groups building on it. It touches nothing but the
documentation. `/specsta:init` writes the first version for the whole
repository.

When the last group is merged, an agent may validate and archive the unit on
a separate branch and open a pull request for it.

## Vocabulary

The procedures speak only in these terms. An adapter says where each lives.

| Term | Meaning |
| --- | --- |
| Unit of work | The change being implemented |
| Group | One shippable slice of the unit's tasks |
| Acceptance criteria | What must be observably true when a group is done |
| Binding decisions | What has been decided and must not silently change |
| Provisional decisions | Answers taken without a person, awaiting confirmation |
| Project context | Mission, stack and constraints of the project |
| Closeout | How a finished unit is validated and archived |

## v0.1

| In | Later |
| --- | --- |
| `/specsta:init` — writes `.specsta.yml` and the first onboarding docs | `native` adapter for a plain `spec/` folder |
| `/specsta:implement` — the next group of the active change | Unattended loop over several groups (`/specsta:next`) |
| `/specsta:review` — reviewer → fixer → verifier → reporter | Security audit per closed unit |
| Decision gate with `decisions.md` in the change folder | `review.rounds: 2` (second review of the fix diff only) |
| OpenSpec adapter | Other spec tools, GitLab |
| GitHub only | Evals and example repositories |
| Claude Code only | Wrappers for other agents |
| | Reviewer as a GitHub Action |

Configuration in v0.1:

```yaml
# .specsta.yml
version: 1
adapter: openspec
check: "npm test && npm run lint"   # what "the checks are green" means
branch: "{change}/{group}"
docs: docs/onboarding        # where the reporter keeps the onboarding pages
review:
  verify: true    # default on
  rounds: 1       # fixed in v0.1
```

## Design rules

- **Process knowledge is tool-agnostic; only the wrapper is Claude-specific.**
  Procedures live in `skills/specsta/references/` as plain prose with no
  Claude-only terms. Agents and commands are thin wrappers that point at them.
- **State lives in the repository, in prose a human reads.** Nothing durable is
  kept in agent context or in `.claude/`. A decision that exists only in an
  agent's context did not happen.
- **Roles are enforced by tools, not by politeness.** The reviewer and the
  verifier get no edit tools.
- **Fail visibly.** Every stop says what was not done and why.
