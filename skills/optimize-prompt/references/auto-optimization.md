# Automated Prompt Optimization

When and how to escalate from hand-tuning to automated prompt optimization.

## Contents

1. [Prerequisite gate](#1-prerequisite-gate)
2. [Framework-free meta-prompting recipe](#2-framework-free-meta-prompting-recipe)
3. [Escalation ladder: BootstrapFewShot → MIPROv2 → GEPA](#3-escalation-ladder-bootstrapfewshot--miprov2--gepa)
4. [Verified headline numbers](#4-verified-headline-numbers)
5. [Pitfalls](#5-pitfalls)
6. [When hand-tuning still wins](#6-when-hand-tuning-still-wins)

## 1. Prerequisite gate

**No metric + no held-out data = do not automate.** Hand-tune and build the eval
first. Building the metric is the hard part — the optimizer only does wording.

- Separate spec from implementation: the human declares inputs/outputs (a
  signature) and writes the metric; the optimizer searches over phrasing.
- Typical data need: **20–100 labeled examples** for GEPA-class optimizers;
  ~50–100 representative cases plus a stable judge, or the optimizer overfits
  to noise. (The GEPA README says "as few as 3 examples" — an unverified
  self-claim: https://github.com/gepa-ai/gepa)
- If the metric is an LLM judge, stabilize it before optimizing (see judge
  hygiene in [Pitfalls](#5-pitfalls)).
- Eval harness option: promptfoo — MIT, owned by OpenAI since 2026, 0.128.0 in
  December 2026 (https://www.promptfoo.dev/). It is also where OpenAI sends users
  of its retired tools.
- **Do not send anyone to OpenAI's dashboard Prompt Optimizer or OpenAI Evals**: the
  optimizer shut down on 2026-11-30 with the Evals platform
  (https://developers.openai.com/api/docs/guides/prompt-optimizer). Older guides
  still link to it.

## 2. Framework-free meta-prompting recipe

Cheapest automation: no framework, one strong model in a loop. Best when the
failure is **conceptual** — a missing instruction, conflated tasks, an
underspecified format.

- Hand a strong teacher model: (1) the current prompt, (2) failing examples,
  (3) prior attempts that scored **worse**. Ask it to **diagnose, then
  rewrite** — one reflective rewrite per round.
  (https://futureagi.com/blog/automatic-prompt-optimization/)
- Loop mechanics (Evidently): the LLM improves the prompt using the previous
  iteration's errors; split data **40/40/20** train/val/test; early stopping;
  **multiple restarts**.
  (https://www.evidentlyai.com/blog/automated-prompt-optimization)
- **Keep attempt memory.** Stateless iterative rewriting causes catastrophic
  forgetting / semantic drift — tone and format rules erode fastest. Feeding
  back prior worse attempts is what prevents re-walking dead ends.

## 3. Escalation ladder: BootstrapFewShot → MIPROv2 → GEPA

DSPy frames this as "programming — rather than prompting — language models":
declare a signature + metric, then compile
(https://github.com/stanfordnlp/dspy). Run the cheapest rung first; step up
only when the current rung plateaus on the held-out set.

1. **BootstrapFewShot** — cheap; bootstraps few-shot demos from the program's
   own successful traces. Start here.
2. **MIPROv2** — Bayesian joint search over instructions + demos. Use it when both
   look weak and the metric is a plain number:
   `dspy.MIPROv2(metric=m, auto="medium").compile(program, trainset=train, valset=val)`
   (the datasets are keyword-only).
3. **GEPA** — reflective mutation with Pareto-frontier selection
   (https://github.com/gepa-ai/gepa, https://arxiv.org/abs/2507.19457). Go straight
   here from rung 1 when the metric can return **textual feedback**
   (`dspy.Prediction(score=…, feedback=…)`); without it, MIPROv2 may do better on
   the same budget. `reflection_lm` is required and must be strong — a small one
   writes useless critiques.

Both can cost hundreds of dollars in model calls per run, so set the budget
(`auto`, or `max_metric_calls` for GEPA) before you start, and save the compiled
program. Source for the rungs and the selection table:
https://dspy.ai/current/diving-deeper/choosing-an-optimizer/ (checked with dspy 3.5.1
and gepa 0.1.4, December 2026).

Picking by problem shape (run cheapest first):

- Nameable conceptual gap → one meta-prompt rewrite (section 2).
- Instructions look wrong, demos are fine → COPRO or GEPA.
- Small or skewed eval set → tune instructions, not demos; demo sets overfit.
- Pipeline, agent or multi-objective → GEPA.

Also:

- **Cross-model:** recompile per target model instead of rewriting by hand;
  teacher-student works (a big model optimizes prompts for 3B–8B local models,
  which are hyper-sensitive to wording).
- GEPA's `optimize_anything` evolves whole harnesses; the biggest agent gains
  reportedly come from structural changes (planner/executor split, tool-output
  filtering), not prompt tweaks. Integrations exist in MLflow
  (`mlflow.genai.optimize_prompts()`), Opik, Pydantic AI and Google ADK
  (`adk optimize`) (https://github.com/gepa-ai/gepa).

## 4. Verified headline numbers

Only figures verified against primary sources; everything else from vendor
restatements, single practitioners, or single X posts is excluded.

- **GEPA vs GRPO (RL):** "outperforms GRPO by 6% on average and by up to 20%,
  while using up to 35x fewer rollouts" — abstract verbatim,
  https://arxiv.org/abs/2507.19457.
- **GEPA vs MIPROv2:** "by over 10% (+12% on AIME-2025)" — same paper, verbatim.
- **CAPO:** 11/15 wins, up to +21% — peer-reviewed,
  https://proceedings.mlr.press/v293/zehle25a.
- **AutoPDL:** +9.06 ± 15.3 percentage points across three tasks and six LLMs —
  peer-reviewed; the spread is wider than the gain, so expect some tasks not to
  move. https://proceedings.mlr.press/v293/spiess25a.
- **Against an expert's prompt** the gain can vanish: on three linguistic tasks most
  GEPA-versus-expert comparisons showed no significant difference
  (https://arxiv.org/abs/2603.25169).

## 5. Pitfalls

- **Eval leakage in "automation wins" comparisons:** the optimizer searches over
  labeled splits that the manual baseline never saw — an asymmetry that paper names
  in its own setup. Compare on data neither side touched.
- **Prompt bloat** is the top overfitting failure mode — add length penalties.
- **Overfitting to small val sets:** keep a held-out test split; never select
  the winner on a small random val subset.
- **Do not hand-edit an optimized prompt and keep its score** — the number belongs to
  the text that was measured. Re-run the optimizer, or re-measure your edit.
- **Judge hygiene:** pin the judge's model ID; score each criterion pass/fail, not on
  a 1–10 or 1–100 scale; measure judge noise by repeating calls, because current
  flagships no longer accept `temperature`. Report chance-corrected agreement, not
  raw agreement. The best judges tested in one 2025 study changed their preference in
  nearly a quarter of difficult cases (https://arxiv.org/abs/2512.16041).
- **Security re-audit before deploy:** the same optimizers double as
  red-teamers; an optimized prompt is a new attack surface.

## 6. When hand-tuning still wins

- Exploration phase, before a metric exists.
- Subjective or creative output that resists automatic scoring.
- Error-detection sub-metrics (the judge itself is the weak link).
- One-off tasks — optimizer setup costs more than it returns.
