# WorkMagic Public Skills

Instructions for coding agents working in a clone of this repository.

- This repository is **generated** from WorkMagic's private source repository. Do not edit files here and do not open pull requests: every release replaces the whole tree. Report bugs or request changes by [opening an issue](https://github.com/workmagicio/skills/issues).
- Each directory under `skills/` is one self-contained [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview): `SKILL.md` (frontmatter `name` + `description`, then the playbook) plus optional `references/`, `templates/` and `scripts/` that it links to.
- To use a skill: pick the one whose `description` matches the task, read its `SKILL.md`, and follow it. Open a linked file only when the step that links to it needs it.
- Installation and update options for each tool are in [README.md](README.md); changes per release are in [CHANGELOG.md](CHANGELOG.md).
