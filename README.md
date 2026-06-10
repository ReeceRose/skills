# Skills

Personal [Cursor Agent Skills](https://cursor.com/docs/agent/skills) shared across all projects.

## Install

Clone this repo and symlink it into Cursor's global skills directory:

```bash
git clone git@github.com:ReeceRose/skills.git ~/code/skills
mkdir -p ~/.agents
ln -sfn ~/code/skills/.agents/skills ~/.agents/skills
```

Cursor discovers skills from `~/.agents/skills/` automatically across all projects.

## Skills

| Skill | Description |
|-------|-------------|
| [update-deps](.agents/skills/update-deps/SKILL.md) | Update all dependencies to latest releases; verify lint and tests pass |

## Adding skills

Each skill is a directory with a `SKILL.md` file:

```
skills/
└── .agents/
    └── skills/
        └── my-skill/
            └── SKILL.md
```

See Cursor's skill docs or the built-in `create-skill` skill for authoring guidance.
