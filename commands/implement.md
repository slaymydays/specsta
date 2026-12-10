---
description: Implement and review the next task group of the active change — one group per call, safe to repeat (e.g. /loop /specsta:implement)
argument-hint: "[change id] [--unattended]"
---

Load the `specsta` skill and follow `references/implement.md`.

Arguments: $ARGUMENTS. A change id selects the unit; otherwise use the active
one as the adapter describes. Check the id against the skill's **Trust** rule 4
before using it.

**Mode.** `--unattended`, or a run under `/loop`, or nobody able to answer:
unattended. Then never use `AskUserQuestion`, in this command or anything it
calls; follow the *Unattended* path of `references/gate.md`. Otherwise attended:
ask open questions with `AskUserQuestion`, all in one call.

When the pull request is open, run the review exactly as `/specsta:review`
describes, on that pull request.

Finally say, briefly, in the user's language: the group and the pull request,
what was escalated or disputed, which decision entries are open. Under `/loop`,
end the turn there; the next turn takes the next group. On any stop, say what
was not done and why. Never merge.
