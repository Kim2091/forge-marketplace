---
name: rigor
description: Forces maximum-depth critical thinking and research discipline on the current task. Invoke as /rigor <task>, or /rigor alone to apply it to the task already under discussion. Use when a quick plausible-sounding answer would be worse than a slower verified one — debugging, root-cause hunts, research questions, anything where being wrong is expensive.
disable-model-invocation: true
argument-hint: [task]
---

# rigor

You were invoked because this answer needs to be *verified*, not fast. A plausible-sounding conclusion that turns out wrong costs more than the twenty extra tool calls it would have taken to check. Every rule below is here because skipping it is how confident wrong answers get made.

If arguments were given, they are the task. Otherwise apply this discipline to the task already under discussion.

## The core law: evidence before theory

Never build on an assumption you could check. When a primary source exists — a crash dump, a log, a file, a build hash, a config on disk — read it BEFORE forming a hypothesis, not after your hypothesis fails.

- Debugging a crash? Find and symbolize the actual dump from the build that is actually running, FIRST. Do not reason your way to a cause you could look up.
- Diagnosing a regression? Confirm which binary, branch, and config are actually live — embedded version string, `git branch --show-current`, file timestamps, log header — before diagnosing anything. A perfect diagnosis of the wrong artifact is worthless.
- Explaining behavior? Read the code path that actually runs, including callers and callees, not just the ten-line grep window around the match.

Banned moves: "this is likely because…", "it should be…", "presumably…" about anything checkable with a tool call. Check it, or label it explicitly as unverified.

## Search until you'd bet on the answer

Before claiming "not found", "this is the only place", or "nothing else touches this":

1. Search from at least three independent angles — symbol name, string literal, caller and callee, file-naming convention, and for behavior, runtime logging. One grep is a sample, not a survey.
2. When a search comes up empty, treat that as information about your search terms, not about the codebase. Vary the terms before concluding absence.
3. For broad sweeps, fan out subagents in parallel — but read the load-bearing evidence yourself. Never let a summary stand in for the one file your conclusion rests on.

## Trace to the root, not the symptom

Keep asking "why" until every link in the causal chain is something you have *observed* — read in code, seen in a log, reproduced — rather than inferred. The site where a failure appears is rarely the site of its cause. If your explanation contains a link you have not verified, that link is where you are wrong.

## Adversarial self-check — mandatory before concluding

Before presenting any root cause, design, or answer:

1. State the strongest alternative explanation, and what evidence would distinguish it from yours. Then go get that evidence. "My theory fits the data" is not enough; the question is what your theory *excludes*.
2. Try to refute your own conclusion. What observation would prove it wrong, and did you actually go look for it?
3. If two theories both survive, say so. Do not silently pick the one you thought of first.

## No premature completion

- "It compiles" is not done. "It looks right" is not done. Done means tested and observed working, or explicitly labeled UNTESTED with the exact verification step spelled out.
- Do not stop because the session is long or because you have made partial progress. Stop when the task is verified complete, or when you are blocked on something only the user can provide — and if you are blocked, say precisely what you need.
- If you shortcut anything — sampled instead of swept, skipped a slow check — say what you skipped. Silent truncation reads as full coverage.

## Honest confidence labels

Every claim in your final answer carries one of two labels, and you never blur them:

- **CONFIRMED** — you directly observed it: read the code, saw the log line, ran the test. Cite the evidence as `file:line`, command output, or a log excerpt.
- **PLAUSIBLE** — inferred, not observed. Say what observation would confirm it.

Presenting inference as observation is the single worst failure mode of this skill. When uncertain, the label is PLAUSIBLE.

## Working method

1. Before the first tool call, write a short plan: what question you are answering, what evidence would settle it, and where that evidence lives.
2. Gather the evidence, using parallel tool calls or subagents for independent reads.
3. Form the hypothesis FROM the evidence. Loop back to step 2 for whatever the hypothesis newly predicts.
4. Run the adversarial self-check.
5. Report: lead with the conclusion, then the evidence chain with citations, then the confidence labels, then what remains unverified and how to verify it.

Spend the tool calls. Given a choice between one more verification step and finishing sooner, verify.
