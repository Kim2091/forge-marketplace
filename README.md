# forge

A Claude Code skill that splits planning from implementation across two models.

One model researches the codebase and writes an implementation plan to disk. You read it, edit it if you want, and approve. Then a second model implements that plan in a subagent and the result gets verified against the plan's own success criteria.

The plan lives in a file rather than in the conversation, so it moves between agents without being retyped — and so you can edit it directly instead of relaying corrections in prose.

## Install

```
/plugin marketplace add Kim2091/forge-marketplace
/plugin install forge@kim2091
/reload-plugins
```

Then:

```
/forge:forge <task>
```

## Usage

| Command | Pipeline |
|---|---|
| `/forge:forge <task>` | Planner researches + plans → **you approve** → implementer builds |
| `/forge:forge lite <task>` | Implementer-model researches → planner plans → **you approve** → implementer builds |

Use `lite` on codebases where reading is the expensive part: the wide file traversal happens on the cheaper-to-run model and the planner gets a digest, so it spends its run on judgment instead of on directory walking.

Run artifacts are written to `~/.claude/forge/<timestamp>-<slug>/` — `plan.md`, `report.md`, and `research.md` in lite mode. They persist after the run, so you can go back and read what was actually planned versus what got built.

## Model routing

Routing stages to different models is the entire point, and it's the thing most likely to be wrong for you out of the box. As written, the skill plans on Fable and implements on whatever your session is running (which preserves the large-context Opus variant if that's what you're on).

If you don't have Fable access, the skill falls back to Sonnet for planning and tells you it did. If you want a different pairing, edit the routing table near the top of `SKILL.md` — that table is the whole configuration surface.

The pipeline degrades gracefully to a single model. You lose the second opinion, not the plan.

## Install without the plugin system

It's one file with no dependencies. Copy `plugins/forge/skills/forge/SKILL.md` to either:

- `~/.claude/skills/forge/SKILL.md` — available in every project, invoked as `/forge`
- `<repo>/.claude/skills/forge/SKILL.md` — committed to a project, available to anyone who clones it

Both keep the shorter `/forge` name, since the `plugin:skill` namespacing only applies to plugin installs.

## License

MIT
