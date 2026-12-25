# bram-skills

Agent skills written by Bram Cohen. Each skill is a directory under `skills/`
holding one `SKILL.md`.

| Skill | Use it for |
| --- | --- |
| [project-manager](skills/project-manager/SKILL.md) | Running a long project as its manager: coordinating several agents or people instead of doing the work yourself. |
| [debugging](skills/debugging/SKILL.md) | Diagnosing bugs, failing tests, stalls and hangs from evidence, tracing to the root cause, and verifying the fix. |
| [debugging-delegation](skills/debugging-delegation/SKILL.md) | Both sides of a debugging handoff. For the parent: when to hand debugging to a sub-agent, what to give it, and how to judge what comes back. For the sub-agent: how to work the bug and which outcome to report. Give it to both, alongside `debugging`. |
| [modularization](skills/modularization/SKILL.md) | Designing, reviewing and refactoring architecture, module boundaries, ownership and API contracts. |

## Installing

Copy the skill directories you want to wherever your agent looks for skills:

- one project: `.agents/skills/` or `.claude/skills/` in the repository;
- every project on a machine: `~/.claude/skills/`.

`debugging-delegation` refers to the debugging skill by the path
`.agents/skills/debugging/SKILL.md`, so install the two together, and adjust
that path if you put them somewhere else.

## Sources

`debugging`, `debugging-delegation` and `modularization` are unmodified copies
from [Chia-Network/chia-gaming](https://github.com/Chia-Network/chia-gaming/tree/main/.agents/skills)
(commit `0817a25`), which is licensed under Apache-2.0. `project-manager` is
new here.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
