# Adapter: OpenSpec

Maps the vocabulary in `SCOPE.md` onto an OpenSpec project. Checked against
OpenSpec 2.3.0 (`Fission-AI/OpenSpec`, which uses OpenSpec on itself).

Requires the `openspec` CLI on the path. All paths are relative to the
repository root.

## Unit of work

- **Where:** `openspec/changes/<id>/`. The folder name is the id. A unit has a
  `.openspec.yaml` (`schema`, `created`), `proposal.md`, `tasks.md`, spec
  deltas under `specs/<capability>/spec.md`, and optionally `design.md`.
- **Active unit:** the one named by the caller; otherwise the only folder under
  `openspec/changes/` other than `archive/`. If there are several and none is
  named, stop and list them (`openspec list --json`). Never guess.
- **Ready to implement:** in `openspec status --change <id> --json`, every
  artifact listed in `applyRequires` has `status: "done"`, and
  `openspec validate <id> --strict` passes. Do not use `isPlanningComplete`:
  it is false while an optional artifact such as `design.md` is missing. If not, stop: planning is the spec tool's job, not specsta's.

## Group

- **Where:** each `## ` section of `tasks.md`, in file order. Headings have the
  form `## <n>. <Title>`; tasks below them have the form `- [ ] <n>.<m> <text>`.
- **Done:** every task checkbox in the section is ticked (`- [x]`).
  `openspec instructions apply --change <id> --json` lists every task with
  `done` and its line, and can be used instead of parsing the file.
- **Next group:** the first section with an unticked box.
- **Group slug** (for `branch: "{change}/{group}"`): `<n>-<title>` lowercased,
  non-alphanumerics replaced by `-`, e.g. `2-profile-system`.
- Ticking boxes is part of implementing the group and happens on its branch.

## Acceptance criteria

- **Where:** `#### Scenario:` blocks under `### Requirement:` in the unit's spec
  deltas (`openspec/changes/<id>/specs/**/spec.md`), in the `## ADDED`,
  `## MODIFIED` and `## RENAMED` sections. Scenarios under `## REMOVED` are not
  criteria to meet.
- **Per group:** OpenSpec attaches scenarios to requirements, not to task
  groups. The decision gate maps each group to the scenarios it satisfies and
  records the mapping in `decisions.md` (provisional when no person confirmed
  it). Each scenario is named as `<capability>: <requirement> / <scenario>`.
- A group with no mapped scenario is not implemented (invariant 4). A scenario
  mapped to no group is reported at closeout.

## Binding decisions

- `design.md`, section **Decisions** (optional file; absent means none).
- Confirmed entries in `decisions.md`.
- The requirements and scenarios themselves: a change to them is a planning
  change, not an implementation choice.
- `design.md`, section **Open Questions**, lists what is *not* decided; the
  gate treats each as an open question.

## Provisional decisions

- `openspec/changes/<id>/decisions.md`, written by specsta. OpenSpec ignores
  unknown files in a change folder, and `openspec archive` moves it along with
  the unit, so the record is kept.

## Project context

- `openspec/config.yaml`: `context:` (stack, constraints) and `rules:` (rules
  per artifact, e.g. `tasks`, `design`, `specs`).
- Fallback: `openspec/project.md`. OpenSpec treats it as legacy; read it only
  when `config.yaml` has no `context:`.
- Repository instructions (`AGENTS.md`, `CLAUDE.md`) also apply.

## Closeout

Only after every group's pull request has been merged by a person:

1. On a new branch from the default branch: `openspec validate <id> --strict`.
2. `openspec archive <id> --yes`. This moves the unit to
   `openspec/changes/archive/<date>-<id>/` and merges its deltas into
   `openspec/specs/`.
3. `openspec validate --specs --strict`.
4. Open a pull request. A person merges it.

If any step fails, stop and report; do not fix specs during closeout.

## Not used in v0.1

`openspec/work/`, `openspec/initiatives/`, `openspec/explorations/` and stores
(`--store`) are experimental in OpenSpec and ignored by this adapter.
