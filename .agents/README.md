# Agent skills in this repository

## P-Stack

The repository installs the two P-Stack verification workflows as local agent skills so a fresh checkout does not depend on a global plugin:

- [Create Verification](skills/pstack-create-verification-skill/SKILL.md)
- [Maintain Verification](skills/pstack-maintain-verification-skill/SKILL.md)

The source is [P-Stack at b7b93c3](https://github.com/cursor/plugins/tree/b7b93c36be9bcc36a74db438e0fd385d660bc559/pstack), MIT licensed. The checked-in copies use Codex's project skill path and prefixed names. They do not set personal model preferences or install a machine-wide plugin. Use the running agent's existing model and permissions.

[Verify Memorial](skills/verify-memorial/SKILL.md) is the site-specific skill produced by Create Verification. It reuses the existing production-browser harness rather than maintaining a second test suite.

## Matt Pocock

The skills referenced in [project guidance](../docs/guidance.md) and their companion skills are checked in from [Matt Pocock's skills at abeeaf9](https://github.com/mattpocock/skills/tree/abeeaf95660ba9e8b7c753eb38f441ca707a8823). The upstream Markdown is unchanged. [MIT license](MATT-POCOCK-LICENSE).

- [Wayfinder](skills/wayfinder/SKILL.md) for large, ambiguous planning.
- [Codebase Design](skills/codebase-design/SKILL.md) and [Improve Codebase Architecture](skills/improve-codebase-architecture/SKILL.md) for work that changes or reviews the site's structure.
- Companions: [Domain Modeling](skills/domain-modeling/SKILL.md), [Grilling](skills/grilling/SKILL.md), [Research](skills/research/SKILL.md), and [Prototype](skills/prototype/SKILL.md).

Follow the triggers in [AGENTS.md](../AGENTS.md). Use local planning notes unless external tracker changes are authorized. Cursor-only workflows listed as historical references in the guidance document are not prerequisites for routine edits.
