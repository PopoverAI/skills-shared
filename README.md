# skills-shared

A small collection of [Claude Agent Skills](https://www.anthropic.com/news/skills) that
[Popover](https://popover.ai) / [dot•requirements](https://dotrequirements.io) share
publicly. Grab any of them and drop it into your own Claude.

## Skills

| Skill | What it does |
| --- | --- |
| [`created-score`](./created-score) | Prioritize a feature — or rank a list — with the **CR/EATED** framework (value against cost). |

## Installing a skill

Skills install **per surface** — there's no sync between them, so install wherever you'll
actually use it. Each skill is the folder named after it (e.g. `created-score/`), containing
a `SKILL.md`.

### claude.ai (web or desktop app)

> Requires a **Pro, Max, Team, or Enterprise** plan with **code execution enabled**. Free
> plans can't upload custom skills — use Claude Code below.

1. Download the skill's zip from the [Releases page](https://github.com/PopoverAI/skills-shared/releases)
   (e.g. `created-score.zip`).
2. In Claude, go to **Settings → Features** and upload the zip.
3. Start using it — see the skill's own README for what to say.

### Claude Code (CLI) and Claude Desktop

Clone or download this repo and copy the skill folder into your skills directory:

```
cp -r created-score ~/.claude/skills/
```

It's picked up automatically next session. (The Claude Desktop app runs Claude Code under
the hood — same steps, no upload button.)

> A one-command plugin-marketplace install (`/plugin marketplace add …`) is on the roadmap;
> for now the folder copy above is the path.

---

Each skill's folder has its own README with details and usage.
