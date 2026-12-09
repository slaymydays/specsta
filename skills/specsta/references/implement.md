# Implement one group

Ships exactly one group of the active unit as one branch and one pull
request. Safe to call repeatedly: each call takes the next group.

## 1. Where are we

1. Read `.specsta.yml` and the adapter. Find the active unit and check it is
   ready to implement; if not, stop.
2. Find the next group: the first one not done. If none is left, say so and
   point to `references/closeout.md`.
3. Find the base branch: the branch of the previous group if its pull request
   is still open, otherwise the default branch. If a lower pull request has
   been merged, the next open one must target the default branch; fix the
   target and say so. If `.specsta.yml` is not on the default branch yet because the
   setup pull request is still open, stack on the setup branch.
4. **After a lower pull request was merged**, bring every open group branch
   above it up to date, bottom first: retarget its pull request if the host
   has not, then merge the new base into the branch. A squash merge makes the
   lower group's commits reappear as conflicts; resolve those by keeping what
   the base already holds plus this branch's own additions. If a conflict is
   anything else, or the checks fail after the merge, stop and name the files.
   Never rebase or force-push a branch that has a pull request.
5. The checkout must have no uncommitted changes and no unpushed commits on
   the current branch. Otherwise stop and name the branch. Never stash or
   reset someone's work.

## 2. Before writing code

1. Read the unit: proposal, design, requirements and criteria, tasks. Then the
   project context.
2. Run the decision gate (`gate.md`). Nothing but `decisions.md` is written
   before it has run.
3. Create the branch from the base, named after `branch` in `.specsta.yml`.

## 3. Two stop conditions

Check both before implementing. Either one means **stop and report**, not
implement anyway and mention it.

- **The group cannot ship alone.** If implementing it would leave the build
  broken or produce nothing observable, the group is mis-cut. Propose a re-cut
  of the tasks (which groups, in what order, what each ships) and stop.
- **The group has no acceptance criteria.** Ask for them. Do not infer them
  from the tasks and do not write code against criteria you invented: the bar
  is set before the work, by someone other than the implementer.

## 4. Scope

Implement only this group. Work that belongs to a later group is **noted, not
done**: a line in the pull request body. This holds even when it is small and
obvious. The exception is work this group's own criteria require.

## 5. Check

Run `check` from `.specsta.yml` and report the result with its output. Name
each acceptance criterion and how it is shown to hold (a test, a command, a
manual step). A criterion you could not show is reported as not shown, never
as met.

Never make a check green by weakening it: do not delete, skip or loosen a
test, do not edit CI configuration, and do not change a criterion. If that is
the only way to green, it is not a fix; stop.

## 6. Open the pull request

When you consider the group done:

1. Mark its tasks done as the adapter says, and make sure `decisions.md` holds
   every decision taken on the way.
2. Commit with subjects that say what changed and why, following the
   project's convention if it has one. Never put `[skip ci]` in a message.
3. Push and open the pull request against the base branch. The body names the
   unit and group, the criteria, the check result, the open decision entries,
   and work noted for later groups. If the base is another group's branch,
   say so.
4. If the repository runs CI on pull requests, wait for it. If it is red, try
   once: re-run a failure outside the diff, or fix a failure in the diff with
   one commit. Still red: stop, name the job and what was tried.

## 7. Review

Run the review on the pull request (reviewer, fixer, verifier, reporter) as
the review command describes. Then stop. The next call takes the next group.

Never merge.
