# Cursor Skills

Personal [Cursor Agent Skills](https://cursor.com/docs/agent/skills) shared across all projects.

## Install

Clone this repo and symlink it into Cursor's personal skills directory:

```bash
git clone <your-remote-url> ~/code/cursor-skills
ln -sfn ~/code/cursor-skills ~/.cursor/skills
```

Cursor loads skills from `~/.cursor/skills/` automatically.

## Skills

| Skill | Description |
|-------|-------------|
| [update-deps](update-deps/SKILL.md) | Update all dependencies to latest releases; verify lint and tests pass |

## Adding skills

Each skill is a directory with a `SKILL.md` file:

```
cursor-skills/
└── my-skill/
    └── SKILL.md
```

See Cursor's skill docs or the built-in `create-skill` skill for authoring guidance.
