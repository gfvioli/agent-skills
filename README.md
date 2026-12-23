# agent-skills

My personal [Agent Skills](https://agentskills.io/specification): one directory per skill under `skills/`, each with a `SKILL.md` plus optional `scripts/`, `references/` and `assets/`.

| Skill | What it does |
| --- | --- |
| [`second-brain-notes`](skills/second-brain-notes/SKILL.md) | Create, verify, search and sync my Obsidian second-brain vault (`$OBSIDIAN_VAULT_PATH`, default `~/obsidian_vault`) |

## Install in pi

The repo is a [pi package](https://pi.dev) (`package.json` → `pi.skills`).

```sh
# this machine: load in place, edits are live after /reload
pi install ~/code/mine/agent-skills
# another machine
pi install git:github.com/gfvioli/agent-skills
```

Pi only puts each skill's name and description in the system prompt; the full `SKILL.md` is read when a task needs it (or with `/skill:<name>`).

## Other harnesses

Any tool that reads the standard Agent Skills location can use the same directories, e.g. `ln -s ~/code/mine/agent-skills/skills/<name> ~/.agents/skills/<name>`.

## Third-party skills

Not vendored here. Install them as separate, pinned packages in pi settings (review them first: skills can tell the agent to run scripts), e.g.

```json
{ "source": "git:github.com/<owner>/<repo>@<commit>", "skills": ["skills/<name>"] }
```

## Adding a skill

1. `mkdir skills/<name>` with a `SKILL.md` (`name` = directory name, a description saying what it does **and when to use it**).
2. `/reload` in pi and check the startup diagnostics.

## License

[MIT](LICENSE), unless a skill directory says otherwise.
