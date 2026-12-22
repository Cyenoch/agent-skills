# Agent Skills Archive

This repository stores complete Skill snapshots. Magpie on the local computer is the only system that manages, enables, edits, and runs these Skills.

This repository does not install, synchronize, generate, or patch Skills. Git history records changes between snapshots.

The [general instructions](instructions/general.md) and [code quality rules](instructions/code-quality.md) back up Magpie's two shared instruction sets without generated memory. The [selection replay](evals/selection.md) provides offline scenarios for comparing revisions.

## Stored Skills

| Skill | Ownership | Source | Local changes |
|---|---|---|---|
| `project-bootstrap` | First-party | Local Magpie Skill collection | Added capability discovery, capability-first rules, first vertical slice, dependency utilization audit, and bootstrap failure conditions |
| `solution-selection` | First-party | Local Magpie Skill collection | Checks capability ownership, reuse and evidence for custom implementations |
| `sota` | First-party | Local Magpie Skill collection | Covers candidate discovery, capability handoff and removal of redundant implementations |
| `ponytail` | Third-party | `dietrichgebert/ponytail` | Local snapshot with dependency reuse and public-path verification rules |
| `tdd` | Third-party | `mattpocock/skills` | Local snapshot with public behavior testing and production-path rules |
| `independent-commit-review` | First-party | Local Magpie Skill collection | Defines proof requirements for behavioral and structural blockers |
| `codebase-design` | Third-party | `mattpocock/skills` | Local snapshot |
| `codebase-audit` | First-party | Local Magpie Skill collection | Traces duplicated responsibilities and partial migrations |
| `e2e-verification` | First-party | Local Magpie Skill collection | Snapshot only |
| `feasibility-check` | First-party | Local Magpie Skill collection | Snapshot only |
| `system-migration` | First-party | Local Magpie Skill collection | Snapshot only |

## Snapshot rule

Write first-party Skills in English, including examples, prompts and supporting references.

Each Skill appears once under `skills/<name>/` as a complete directory. Supporting files are retained with the Skill, including references, examples, test guidance, and agent metadata.

For `tdd`, the snapshot includes `SKILL.md`, `tests.md`, `mocking.md`, and `agents/openai.yaml`.

Third-party license texts are preserved in `THIRD_PARTY_LICENSES.md` and apply only to the listed Skill directories. The root `LICENSE` applies to first-party content only.

## Ownership boundary

Third-party directories retain their current local snapshot for archival purposes. They are not treated as untouched upstream copies. Local modifications are listed above, and Git history is the record of later changes.

## Magpie import

Magpie 0.1.6649 can add Skills from GitHub, another Git repository, or a local folder. This repository is public and needs no token. For a private Skill repository, configure a GitHub token with read access under `Settings › Network and sharing`.

In Library › Skills, add this repository and select the required directories under `skills/`. Magpie can install multiple selected Skill paths in one operation. Each selected Skill is a complete folder, so supporting files such as `tdd/tests.md`, `tdd/mocking.md`, and `tdd/agents/openai.yaml` stay with it.

Prefer the GitHub source for this archive. A local-folder import is linked into Magpie's Library when possible, so removing or moving the source checkout can break that link. The GitHub source lets Magpie keep its own Library copy.

The repository is an archive only. Magpie remains responsible for enabling, editing, and distributing Skills on this computer.
