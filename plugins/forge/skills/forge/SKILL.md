---
name: forge
description: Two-stage build pipeline that splits planning from implementation across models. Fable researches the codebase and writes an implementation plan; after you approve it, Opus 5 1M executes that plan in a subagent and the result is verified. Use for any non-trivial feature, refactor, migration, or bug fix where a plan is worth writing before code is. Invoke as /forge <task>, or /forge lite <task> to have Opus do the research first and hand digested findings to Fable for planning.
---

# forge

One model researches and plans. Another implements. The plan lives on disk, so it moves between agents without being retyped through the main conversation.

## Modes

Parse the first word of the arguments:

| Args | Mode | Pipeline |
|---|---|---|
| `<task>` | **default** | Fable researches + plans → *you approve* → Opus 5 1M implements |
| `lite <task>` (also `--lite`) | **lite** | Opus 5 1M researches → Fable plans → *you approve* → Opus 5 1M implements |

Strip the mode token from the task text. If nothing remains, use the task under discussion in the conversation; if there is none, ask what to build and stop.

Lite mode exists for codebases where research is the expensive part: Opus does the wide reading and hands Fable a digest, so Fable spends its run on judgment rather than on file traversal.

## Model routing — get this exactly right

Routing stages to specific models is the entire point of this skill. A wrong `model` value defeats it silently.

| Stage | `Agent` call |
|---|---|
| Research (lite only) | `subagent_type: "general-purpose"` — **omit `model`** |
| Plan | `subagent_type: "general-purpose"`, `model: "fable"` |
| Implement | `subagent_type: "general-purpose"` — **omit `model`** |

**Never pass `model: "opus"`.** Omitting `model` makes the subagent inherit the session model, which is how the large-context variant (`opus[1m]`) is preserved. Passing `model: "opus"` overrides with the generic alias and is not guaranteed to carry `[1m]` — precisely what the implement stage needs.

If the session is not running an Opus model, say so in one line before starting; the pipeline still works, but the implement stage inherits whatever the session is on.

If `model: "fable"` is rejected because that model is not available to this account, fall back to the strongest planner you do have — `"sonnet"`, or omit `model` to plan on the session model — and say in one line which planner you used. The split is still worth running: you lose the second opinion, not the plan.

## Setup

Create a run directory before spawning anything:

```
~/.claude/forge/<YYYYMMDD-HHmm>-<slug>/
```

`<slug>` is kebab-case from the task, five words max. Get the timestamp with `Get-Date -Format "yyyyMMdd-HHmm"` (PowerShell) or `date +%Y%m%d-%H%M` (bash/zsh). Files written there: `research.md` (lite only), `plan.md`, `report.md`. Pass **absolute** paths to every agent — subagents do not share your working directory assumptions.

## Stage 1a — Research (lite mode only)

Spawn one agent, `run_in_background: false`, **no `model`**:

> Research this codebase to support planning the following task. Do not write or edit any source file.
>
> TASK: `<task>`
>
> Read widely enough to be confident, then write a digest to `<rundir>/research.md` covering:
> - **Entry points** — where this task's work would start, as `path:line`
> - **Relevant code** — the files and functions that matter, what each is responsible for
> - **Conventions** — how this codebase does things it will need to do here (error handling, naming, module layout, test style, config)
> - **Constraints** — existing behavior, callers, or tests that must not break
> - **Prior art** — the closest existing analogue in the repo, cited by path
> - **Unknowns** — what you could not determine and why
>
> Be concrete and cite `path:line` throughout. This digest replaces the codebase for the planner, so anything you omit is invisible to them. Do not propose a design. Return a 5-line summary; the file is the deliverable.

Then read `research.md` yourself — it is a digest, so it is cheap, and you need it to sanity-check the plan later.

## Stage 1b — Plan (both modes)

Spawn one agent, `run_in_background: false`, **`model: "fable"`**:

> Write an implementation plan. You are the planner: you do not write code, and you do not edit any source file. The only file you write is `<rundir>/plan.md`.
>
> TASK: `<task>`
>
> *(default mode)* Research the codebase yourself first — read the real code, do not assume. Cite `path:line`.
> *(lite mode)* Start from the research digest at `<rundir>/research.md`. It is a summary, not gospel: open the files that matter to you, and do whatever additional research the plan needs.
>
> Write `<rundir>/plan.md` with exactly these sections:
> - **Goal** — one or two sentences, what is true when this is done
> - **Approach** — the design in a short paragraph, and why this one over the obvious alternative
> - **Key files** — every file to be touched or read, as `path:line`, one line of purpose each
> - **Conventions to match** — the specific local patterns the implementation must follow, cited
> - **Steps** — ordered and numbered. Each: files touched, the change, and why. Concrete enough to execute without re-deriving your reasoning; not so prescriptive that you are writing the diff in prose.
> - **Out of scope** — what is deliberately not being done, so the implementer does not drift into it
> - **Verification** — exact commands to run and what output means success. If the repo has no test/build command that covers this, say so and give the best manual check instead.
> - **Risks** — what could go wrong, and the tell for each
> - **Open questions** — anything you could not resolve. Empty is a valid answer; inventing certainty is not.
> - **Confidence** — high / medium / low, with one line of reasoning
>
> Return a summary: the goal, the numbered steps as one line each, files touched, verification commands, open questions, confidence.

## Stage 2 — Approval gate

**Stop here. Do not spawn the implementer in this turn.**

Print for the user:
- The goal
- The numbered steps, one line each
- Files that will be touched
- Verification commands
- Open questions and confidence, if either is non-trivial
- The absolute path to `plan.md`

Then say the plan is ready and you are waiting for the go-ahead. If you spotted something wrong with the plan while reading it, say that too — you are the last reader before code gets written.

The user may edit `plan.md` directly instead of replying in prose. The implementer reads the file fresh, so their edits take effect with no further relay from you.

## Stage 3 — Implement

Only after the user approves. Spawn one agent, `run_in_background: false`, **no `model`**:

> Implement the plan at `<rundir>/plan.md`. Read it first, in full.
>
> - Execute the steps in order. The plan is the spec — do not redesign it.
> - Match the conventions the plan cites. Read the surrounding code before writing into a file.
> - Small local corrections are expected and fine. Record every one.
> - If a step is fundamentally wrong — it contradicts the actual code, or would break something the plan says must not break — **stop and report**. Do not improvise a different design.
> - Stay inside scope. The plan's "Out of scope" section is binding.
> - Run the plan's verification commands when you are done and paste the real output.
>
> Write `<rundir>/report.md`: what you changed (per file), deviations from the plan and why, verification commands with their actual output, and anything left undone. Report failures as failures — a verification command that fails goes in the report as a failure, with its output.
>
> Return a short summary; the report file is the deliverable.

**Use one implementer.** Split into more only when the plan explicitly marks step groups as independent *and* their file sets are disjoint — cap at three, launched in a single message so they run concurrently. If the parts are not file-disjoint, use one. No worktrees: sequential work in one agent is cheaper than reconciling parallel branches.

## Stage 4 — Verify and report

Do not take the implementer's word for it. Re-run the plan's verification commands yourself and report the actual output. Then give the user:

- What changed, by file
- Verification results — real output, and plainly whether it passed
- Deviations from the plan
- Anything left undone, stated explicitly

If verification fails, say so with the output. Fix it if the fix is small and obvious; otherwise report and let the user decide.

## Failure modes to avoid

- Passing `model: "opus"` anywhere. Omit it.
- Forgetting `model: "fable"` on the planner — then it is just Opus talking to itself.
- Relaying the plan through your own text instead of a file path. The file is the interface.
- Spawning the implementer in the same turn as the plan. The gate is the point.
- Letting the planner write code, or the implementer redesign.
- Reporting success without running the verification commands.
