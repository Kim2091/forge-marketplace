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

## How a run actually goes

**Start the chat on the model you want writing the code.** As shipped that's Opus 5 with the 1M context window. Your session model does two jobs: it orchestrates the pipeline, and the implementer inherits it. Start on Sonnet and Sonnet writes the code.

Then run `/forge:forge <task>`:

1. **A Fable subagent spawns right away** and does both the research and the planning — it reads the real code itself, then writes `plan.md`. Your main session doesn't read the codebase first.
2. **Your session reads the plan and stops.** It prints the goal, the numbered steps, the files that will be touched, the verification commands, and the planner's own confidence. This is a hard turn boundary — nothing gets built in the same turn the plan was written.
3. **You approve.** Or you edit `plan.md` on disk. The implementer reads the file fresh, so your edits take effect with no relaying through the conversation.
4. **An Opus subagent implements it** in fresh context. It gets the path to the plan and nothing else — none of the planning conversation. It writes `report.md`.
5. **Your session verifies.** It re-runs the plan's verification commands itself rather than taking the report's word, and tells you what actually passed.

So: Opus orchestrates → Fable plans → *you approve* → Opus builds → Opus verifies.

### lite mode

`/forge:forge lite <task>` changes step 1 only, splitting it in two:

- An Opus subagent researches first and writes `research.md` — entry points, conventions, constraints, prior art, all cited `path:line`. It's forbidden from proposing a design.
- The Fable subagent then plans from that digest instead of from a cold codebase.

Steps 2–5 are identical. Use `lite` where traversal is the expensive part — a large or unfamiliar tree — so the planner spends its run on judgment rather than on directory walking.

### Run artifacts

Everything lands in `~/.claude/forge/<timestamp>-<slug>/`: `plan.md`, `report.md`, and `research.md` in lite mode. They persist after the run, so you can go back and compare what was planned against what got built.

## Model routing

Routing stages to different models is the entire point, and it's the thing most likely to be wrong for you out of the box. As written, the skill plans on Fable and implements on whatever your session is running (which preserves the large-context Opus variant if that's what you're on).

If you don't have Fable access, the skill falls back to Sonnet for planning and tells you it did. If you want a different pairing, edit the routing table near the top of `SKILL.md` — that table is the whole configuration surface.

One gotcha if you do edit it: the research and implement stages deliberately **omit** the model parameter instead of passing `model: "opus"`. Omitting it makes the subagent inherit your session model, which is the only way a large-context variant like `opus[1m]` survives into the stage that needs the context room. Naming the generic alias silently costs you that.

The pipeline degrades gracefully to a single model. You lose the second opinion, not the plan.

## Install without the plugin system

It's one file with no dependencies. Copy `plugins/forge/skills/forge/SKILL.md` to either:

- `~/.claude/skills/forge/SKILL.md` — available in every project, invoked as `/forge`
- `<repo>/.claude/skills/forge/SKILL.md` — committed to a project, available to anyone who clones it

Both keep the shorter `/forge` name, since the `plugin:skill` namespacing only applies to plugin installs.

## License

MIT
