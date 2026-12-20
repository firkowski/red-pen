# red-pen

A Claude skill that reviews your work like a good reviewer with a red pen: a few short notes on what's wrong, each with a hint, and the fixing left to you. It works on code, proofs, derivations, calculations, data analyses, reports, papers, designs and plans. You can ask for a light review of a rough draft or a strict one before you ship, and when a task isn't worth your time, fast mode lets Claude just do it.

I used to write things myself, paste them into an AI, read its list of mistakes and tips, and fix them. That kept me fast and in charge of my own work, but the answers were long and often handed me the solution. red-pen keeps the workflow and changes the feedback: short, ranked, and pointing at the fix instead of writing it.

## Why

**The real product is the understanding, not the code.** In [*Programming as Theory Building* (1985)](https://pages.cs.wisc.edu/~remzi/Naur.pdf), Peter Naur argued that programming means building a theory in the developers' heads: how the program maps onto the problem, why each part is the way it is, and how it can change. The code is only a partial record of that theory. When the people who hold it are gone, the program is effectively dead, even if the code still runs. AI tools make it easy to produce code without ever building the theory. red-pen is meant to keep the theory with you.

**Work you did yourself is work you understand.** In [Oertel et al. (2026)](https://arxiv.org/abs/2611.24216), developers worked through their own code about 20% faster and found about 11% more injected bugs in it than in code they'd produced with an LLM, even though the LLM got them through the tasks faster. People who leaned heavily on the chat and engaged little with the task understood the least.

**How you use AI matters more than whether you use it.** In [Alakmeh et al. (ICPC 2026)](https://eprints.soton.ac.uk/510998/), developers who built their own mental model and plan before using AI understood the code almost as well as those who used no AI. Developers who let AI drive the thinking scored about half as well.

**Finishing isn't understanding.** In [Qiao et al. (2025)](https://arxiv.org/abs/2511.02922), Copilot improved task performance in an unfamiliar codebase without improving comprehension. The people who understood most kept switching between writing and checking their work.

**AI review comments get acted on, when they're worth it.** In a [six-week study at Mozilla and Ubisoft (2024)](https://arxiv.org/abs/2411.07091), accepted LLM review comments led to changes as often as human ones. Most generated comments weren't accepted, which is why red-pen sticks to a few real issues.

These studies are about code. red-pen applies the same idea to proofs, analyses and documents.

## What a review looks like

A proof:

> 1. Step 3: you divide both sides by `x − 1`, but `x = 1` isn't excluded. What does the equation say when `x = 1`?
> 2. Induction step: you assume the claim for `n` but use it for `n − 1` and `n`. Which kind of induction does that need?
>
> Otherwise sound. Nit: define `S_n` before step 2.

A report draft, first pass:

> 1. The recommendation only appears in section 5. Would your manager know what you're asking for after the first paragraph?
> 2. Section 3 says the new planner "eliminates" collisions, but Table 2 shows 3 in 400 runs. Which word matches the data?

Code, in strict mode:

> 1. `load_config`: a missing file surfaces as a bare `KeyError` three calls later. Where should a missing file be caught?
> 2. `retry()`: the docstring says seconds, the code sleeps in milliseconds. Which do callers expect?
>
> Smaller:
> - Edge cases: `parse_rate("")` returns 0 instead of raising; negative timeouts are accepted.
> - Tests: nothing covers the retry path.
> - Naming: `tmp2`, `do_stuff`.

You fix things and send the work back. Claude checks only what changed, confirms what's fixed and flags anything new. If the work is already good, it says so instead of inventing problems.

## Usage

Share your work and ask for a review, or run `/red-pen`. Everything else is a phrase you add to a message:

| Say | What happens |
|---|---|
| "review this", `/red-pen` | A review at the current strictness |
| "draft", `--draft` | Light review: only the core idea and the approach |
| "standard" | The default review |
| "strict", "production", "final", `--strict` | Full review: main issues plus every smaller one |
| "bigger hint" | One step more help on an issue |
| "just show me" | The fix for that issue |
| "fast mode", "just do it" | Claude does the task itself |
| "review mode" | Back to reviewing (sharing work for review also switches back) |
| "review my plan" | Feedback on an outline, proof sketch or design before you start |
| "compare" | How Claude would have done it, once yours works |
| "stress test" | Cases, objections or failure scenarios to check your work against |
| "sources?", `--sources` | Where to read more about a mistake: docs, books, papers, sites |
| "always add sources" | A source with every issue for the rest of the session |
| "show my log" | Your recurring weak spots, open debt and what to practice |

### Strictness

Choose the level by how finished the work is. It lasts for the session.

- **draft**, for a first version or a sketch. You hear only about serious errors, whether the core idea is right, and whether the approach works. Edge cases, naming and polish are skipped, so you don't fix details in something that's going to change. A draft proof is checked for whether its strategy works; a draft report for its main point and structure.
- **standard**, the default, for work in progress. Correctness, edge cases, failure handling and clarity, with style only as a one-line nit. Up to three issues.
- **strict**, for work that's about to ship or be submitted. Everything, including tests, consistency, naming, formatting and typos. You get up to three main issues and then every smaller issue as a one-line list, grouped by type.

A typical progression: draft while you work out the idea, standard while you build it out, strict before you ship or submit. If you don't pick a level and the work is obviously unfinished (TODOs, placeholders, missing sections), Claude treats it as a draft and tells you. Security holes, safety risks and unsupported claims are flagged at every level.

### Hints

Hints are usually questions that point at the fix. You don't need to answer them. "bigger hint" goes one step further each time: where exactly to look, then how the idea works, then a skeleton with blanks (code with `___`, a proof outline missing the hard step, a paragraph plan with the claim left open). "just show me" gives you the fix.

### Sources

Ask "sources?" or "where can I read about this?" and Claude points you to up to three sources per issue: official docs, textbooks, papers, standards or style guides. Each one comes with the exact section and a reason it fits the mistake. Sources explain the concept rather than solve your exact problem, so they don't give away the fix. With web access Claude opens each link to check it before suggesting it. Without web access it names only sources it's confident exist, gives no URLs from memory, and marks them "(not checked)". Each file in `references/` lists the usual sources for its field.

### Long documents

Long reports, papers and large codebases are reviewed in passes: the big picture first (argument, structure, architecture), then individual sections, then line-level details. Each pass reads only what it needs. Strictness and passes combine, so a strict review of a long report still starts with the big picture.

### Fast mode

For tasks not worth learning from, like a one-off plot, formatting references or an obscure bug blocking real work. Claude does the task, checks the result, and tells you in a line or two what changed, plus the root cause for a bug. It still flags serious problems and anything that changes meaning. Fast mode covers the current task unless you say "for the rest of the session".

## What it checks

Each kind of work has its own checklist in `references/`, split by strictness level. Claude reads only the ones it needs.

| Work | Examples of what it catches |
|---|---|
| Code | Edge cases, swallowed errors, races, untested paths. In robotics, control and numerical code: frame and quaternion conventions, sign errors, wrong Jacobians, ill-conditioned solves, misused decompositions. |
| Math | The first step that doesn't follow, quantifiers in the wrong order, missing cases, induction or contradiction done wrong, units, limiting cases, order of magnitude. |
| Data | Leakage, the wrong test, multiple comparisons, missing effect sizes, causal claims from correlations, ML splits and baselines, misleading plots. |
| Writing | A buried main point, claims without evidence, numbers that don't match the tables, citations that don't say what they're cited for, inconsistent terms. |
| Designs and plans | Unhandled requirements, single points of failure, missing hazards, common-cause failures, untested safety cases, missing tasks, optimistic estimates. |
| Problem solutions | Answering a different question, hidden assumptions, missed cases, wrong complexity, and a method for reviewing work from fields with no checklist. |

Where it can, Claude checks things concretely: it runs the code, plugs numbers into formulas, tests small cases or recomputes statistics, and tells you what failed.

## The log

In Claude Code, Claude can keep a log at `~/.claude/red-pen-log.md` (it asks first):

```markdown
## 2026-12-19 · EKF update step (code, review, standard)
- Weak: measurement Jacobian taken w.r.t. the wrong state (needed step 4)
- Solid: kept the covariance symmetric without prompting

## 2026-12-21 · lab report figures (writing, fast)
- Debt: why the error bars should be standard error, not standard deviation. Read: Cumming, Fidler and Vaux, "Error bars in experimental biology" (2007)
```

Weak means you needed one of the stronger hints, Solid means you got there yourself, and Debt is something you handed off in fast mode that might be worth understanding later. If Claude suggested a source for an entry, it's saved next to it. Claude checks the log before reviews and tells you when a mistake keeps coming back. The log needs files that persist between sessions, so it doesn't work in a regular chat.

## In Claude Code

- While reviewing, Claude doesn't edit your files. It points to file and line in chat. In fast mode it edits them.
- After a fix, it reads only what changed, using `git diff` or a snapshot in `/tmp/red-pen/` for files outside git, and re-runs only the checks the change affects.
- It looks at the rest of your work only when a change could matter elsewhere, like a renamed function or a changed definition.

## How it compares

| | red-pen | [ThinkFirst mentor](https://github.com/s403o/ThinkFirst) | learn (Anthropic plugin directory) |
|---|---|---|---|
| Scope | Code, math, data, writing, designs, plans | Code | Code |
| Who does the work | You | You | Claude, explaining as it goes |
| Starts | When you share work for review, or `/red-pen` | Only with `/mentor` | Whenever Claude writes, explains or debugs code |
| Style of help | Short pointers with hint questions | Socratic dialogue | Explanations of what Claude built |
| Depth control | draft, standard, strict | No | `/teach` and `/speed` |
| Full solution | When you ask | Never | Claude writes it |
| Hands-off mode | Fast mode | `/mentor fast` | `/speed` |
| Progress tracking | Log (Weak, Solid, Debt) | Weak-area log | `/quiz` |

Pick ThinkFirst for a strict coding mentor that never hands over code. Pick learn if you're happy for Claude to build and want to follow along. Pick red-pen if you do the work and want quick feedback that leaves the fixing to you, on code or anything else. The log, the skeleton hints and the debt entries are borrowed from ThinkFirst.

## Install

**Claude Code:**

```bash
git clone https://github.com/firkowski/red-pen ~/.claude/skills/red-pen
```

Restart Claude Code and run `/skills` to check that it's listed. If you have similar skills installed (ThinkFirst, learn, Mentor Mode), turn them off while using this one, since they respond to the same requests.

**Claude app:** zip `SKILL.md` and the `references` folder (or use a `red-pen.skill` file from the releases page, if there is one) and upload it on the Plugins page under Add › Upload plugin. Skills saved to your account can sync to Claude Code.

## Files

```
├── SKILL.md                  workflow, settings, review format, fast mode, log
├── README.md
└── references/
    ├── code.md
    ├── math.md
    ├── data.md
    ├── writing.md
    ├── designs-and-plans.md
    └── problem-solving.md
```

## Customizing

Edit `SKILL.md` to change the settings, the review format, the hint steps, fast mode or the log. Edit a file in `references/` to change what's checked in that domain at each level, or add a new reference and a row to the table in `SKILL.md`.
