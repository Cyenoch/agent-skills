# Agent Skills Archive

This repository stores complete Skill snapshots. Magpie on the local computer is the only system that manages, enables, edits, and runs these Skills.

This repository does not install, synchronize, generate, or patch Skills. Git history records changes between snapshots.

## Stored Skills

| Skill | Ownership | Source | Local changes |
|---|---|---|---|
| `project-bootstrap` | First-party | Local Magpie Skill collection | Added capability discovery, capability-first rules, first vertical slice, dependency utilization audit, and bootstrap failure conditions |
| `sota` | Third-party | Local Magpie Skill collection | Added dependency capability handoff and subtraction-audit requirements |
| `ponytail` | Third-party | Local Magpie Skill collection | Added reuse and deletion requirements for installed dependency capabilities, plus public-path verification |
| `tdd` | Third-party | Local Magpie Skill collection | Clarified that public behavior tests may cover selected dependency capabilities through the production path, while tests remain implementation-independent |
| `independent-commit-review` | Third-party | Local Magpie Skill collection | Separated production-path dependency bypass auditing from observable behavior testing |
| `codebase-design` | Third-party | Local Magpie Skill collection | Snapshot only |
| `codebase-audit` | Third-party | Local Magpie Skill collection | Snapshot only |
| `e2e-verification` | Third-party | Local Magpie Skill collection | Snapshot only |
| `feasibility-check` | Third-party | Local Magpie Skill collection | Snapshot only |
| `system-migration` | Third-party | Local Magpie Skill collection | Snapshot only |

## Snapshot rule

Each Skill appears once under `skills/<name>/` as a complete directory. Supporting files are retained with the Skill, including references, examples, test guidance, and agent metadata.

For `tdd`, the snapshot includes `SKILL.md`, `tests.md`, `mocking.md`, and `agents/openai.yaml`.

## Ownership boundary

Third-party directories retain their current local snapshot for archival purposes. They are not treated as untouched upstream copies. Local modifications are listed above, and Git history is the record of later changes.

## Magpie import

Magpie 0.1.6649 can add Skills from GitHub, another Git repository, or a local folder. Configure a GitHub token with read access under `Settings › Network and sharing` before adding this private repository.

In Library › Skills, add this repository and select the required directories under `skills/`. Magpie can install multiple selected Skill paths in one operation. Each selected Skill is a complete folder, so supporting files such as `tdd/tests.md`, `tdd/mocking.md`, and `tdd/agents/openai.yaml` stay with it.

Prefer the GitHub source for this archive. A local-folder import is linked into Magpie's Library when possible, so removing or moving the source checkout can break that link. The GitHub source lets Magpie keep its own Library copy.

The repository is an archive only. Magpie remains responsible for enabling, editing, and distributing Skills on this computer.
