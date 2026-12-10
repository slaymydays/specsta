# specsta

A small Claude Code plugin for spec-driven work with agents. It is a **review
and governance layer over [OpenSpec](https://github.com/Fission-AI/OpenSpec)**,
not another spec framework: OpenSpec plans, specsta adds

- a **decision gate**: open questions are answered by someone with the standing
  to answer them, and written down in the change's `decisions.md`;
- **one task group per branch and pull request**, implemented against the
  scenarios the spec already holds;
- a **review with separated roles**: reviewer → fixer → verifier → reporter;
- **onboarding docs** for newcomers, kept current as the code changes;
- a **person at the end**, who merges. No agent merges or approves.

Scope and invariants: [`SCOPE.md`](SCOPE.md).

> ⚠️ **Experimental (v0.1).** Use specsta only in repositories where everyone
> who can open a pull request or comment is trusted. Do not run it on public
> repositories or on pull requests from forks, and do not use `--unattended`
> yet. The agents run shell commands with your `gh` and git credentials.
> Security hardening is in progress.

## Install

specsta needs Claude Code, the `openspec` CLI, `gh` logged in to GitHub, and a
repository that uses OpenSpec.

This repository is its own marketplace:

```
/plugin marketplace add slaymydays/specsta
/plugin install specsta@specsta
```

Or from a shell: `claude plugin marketplace add slaymydays/specsta`, then
`claude plugin install specsta@specsta`.

To suggest it to everyone working on a project, declare the marketplace and
the plugin in the project's `.claude/settings.json` (`extraKnownMarketplaces`,
`enabledPlugins`). **Cloud sessions** do not add marketplaces declared there;
install the plugin through your claude.ai account instead.

## Quick start

```
/plugin marketplace add slaymydays/specsta
/plugin install specsta@specsta
/specsta:init                                  # once per project, opens a PR
/openspec-propose "what you want to build"     # plan with OpenSpec as usual
/specsta:implement                             # next group: gate, code, PR, review
```

### Commands

| Command | What it does |
| --- | --- |
| `/specsta:init` | Asks for the check command, branch pattern and docs folder, writes `.specsta.yml`, writes the first onboarding docs, opens a PR. |
| `/specsta:implement [change] [--unattended]` | Implements the next group of the active change on its own branch, opens the PR, runs the review. One group per call. |
| `/loop /specsta:implement --unattended` | Works through all groups without you. Open questions are answered provisionally and recorded in `decisions.md`. Leaves a stack of reviewed PRs. |
| `/specsta:review [PR]` | Runs reviewer → fixer → verifier → reporter on one PR and posts a summary. |

### What a good OpenSpec change looks like for specsta

- Every requirement in the spec deltas has `#### Scenario:` blocks. A group
  that no scenario covers is not implemented.
- `tasks.md` is cut into `## <n>. <title>` groups that can each ship alone:
  the build stays green and something observable changes.

### Your part

1. Read the summary comment on each PR. It lists the scenarios and their
   results, what the verifier found, and what is left for you.
2. Confirm or reverse the **open** entries in `decisions.md`, on the PR.
3. Decide disputed and escalated findings.
4. Merge, bottom of the stack first. No agent merges.
5. After the last group, let an agent close out the change and merge that PR.

## End to end

1. **Set up once.** `/specsta:init` writes `.specsta.yml` (what "checks are
   green" means, branch names, the docs folder) and the first version of the
   onboarding docs, on a branch with a pull request.
2. **Plan with OpenSpec** as usual: a change in `openspec/changes/<id>/` with a
   proposal, spec deltas with scenarios, and `tasks.md` cut into `##` groups
   that can each ship alone.
3. **Implement a group.** `/specsta:implement` takes the next open group:
   - maps it to its scenarios and runs the decision gate, asking you, or
     recording provisional answers in `decisions.md` when nobody is there;
   - stops if the group has no scenarios or cannot ship alone;
   - implements it on its own branch, stacked on the previous group's branch;
   - runs `check`, opens the pull request, and runs the review.
4. **Review.** The reviewer posts numbered findings. The fixer answers each one:
   fixed, disputed or escalated. The verifier checks that every "fixed" is real,
   the checks are green, and nothing else changed. The reporter updates the
   onboarding docs if the big picture changed. One summary comment says what is
   left for you. `/specsta:review` runs this alone on any pull request.
5. **Repeat or loop.** Each call does one group. `/loop /specsta:implement`
   works through the change unattended and leaves a stack of reviewed pull
   requests.
6. **You merge**, from the bottom of the stack up, after answering open
   entries in `decisions.md` on the pull request. After a merge, the next
   `/specsta:implement` merges the new base into the branches above it. With
   squash merges this resolves the repeated commits of the merged group; a
   merge commit avoids those conflicts altogether.
7. **Close out.** After the last merge, an agent may validate and archive the
   change (`openspec validate --strict`, `openspec archive`) on its own branch,
   through a pull request you merge.

## Configuration

```yaml
# .specsta.yml
version: 1
adapter: openspec
check: "npm test && npm run lint"
branch: "{change}/{group}"
docs: docs/onboarding
review:
  verify: true    # default on
  rounds: 1       # fixed in v0.1
```

The invariants in `SCOPE.md` are not configurable.

## Layout

| Path | Holds |
| --- | --- |
| `skills/specsta/references/` | The procedures, as plain prose |
| `skills/specsta/adapters/` | Where each term lives in a spec tool |
| `agents/` | Reviewer, fixer, verifier, reporter: thin wrappers with their tools |
| `commands/` | `init`, `implement`, `review` |

## Known limits

- **Roles are enforced by tools, with one gap.** The reviewer and verifier have
  no edit tools, but they need `Bash` for `git`, `gh` and the checks, and Claude
  Code cannot restrict a plugin agent's `Bash` to certain commands. That they do
  not write through the shell rests on their instructions.
- Branches above a merged pull request are brought up to date only by the
  next `/specsta:implement`. If the last group's pull request is already open,
  merge the default branch into it by hand.
- v0.1 supports OpenSpec, GitHub and Claude Code only.
