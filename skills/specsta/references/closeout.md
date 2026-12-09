# Closeout

Closes a unit after a person has merged every group's pull request. An agent
may do this, but only through a pull request a person merges.

1. Check that every group is done and merged into the default branch. If not,
   stop and name what is missing.
2. Check `decisions.md`: list every entry that is still **open**. If there are
   any, stop; a person answers them first.
3. List every acceptance criterion that was mapped to no group.
4. Create a branch from the default branch and run the adapter's closeout
   steps. If any step fails, stop and report. Do not fix specs during closeout.
5. Open a pull request that names the unit, the result of each step, and the
   list from step 3.

Never merge.
