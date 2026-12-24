---
name: evaluate-prompts
description: Finds out whether one prompt really beats another and whether an LLM judge can be trusted - test sets from real failures, paired A/B comparisons, sample size, judge calibration, regressions after a model or prompt change. Use when asked which of two prompts is better, whether a prompt change helped, which cases it broke, how many test cases are enough, to A/B test, benchmark or evaluate prompts, or to set up, check or fix LLM-as-judge scoring. Not for rewriting prompt text, agent goals, or loop runtime design.
argument-hint: <prompts to compare or eval question>
---

# evaluate-prompts

Answers "is prompt B actually better than prompt A?" with a defensible
protocol instead of vibes. Fixes the standard failure chain: a synthetic
happy-path test set, an uncalibrated 1–10 judge that mean-reverts to 7,
an N too small to detect anything, and a shipped regression.

## When NOT to use

- **Rewriting the prompt** → `optimize-prompt` (it performs a quick check of
  its own rewrite against an existing set; come here when the eval itself is
  the deliverable).
- **Agent-run goal text** → `write-agent-goal`.
- **Agent loop / trajectory harness design** → `engineer-agent-loop`.
- **Code tests, essays, hiring, or product decisions** — evaluation of things
  that aren't prompt variants.
- Model-vs-model shootouts with no prompt variable — this skill owns
  evaluation when prompt text is the controlled variable or the eval
  protocol is the deliverable. Mixed "rewrite it AND prove it better":
  `optimize-prompt` rewrites, then return here for the verdict. Agent
  trajectory-scoring methods live here; wiring them into a harness is
  `engineer-agent-loop`.

## Workflow

1. **Fix the question first.** One primary metric plus non-regressable
   guardrails (latency, cost, refusal rate, safety subset) — written down
   before anything runs.
2. **Build the set from reality — and split it.** 30–100 real production
   cases, ~80% real / ~20% adversarial, never LLM-synthesized for the
   verdict. Hand-grade ~30 outputs and cluster the failures first — the
   harness operationalizes what error analysis found. Then separate roles:
   failure-derived cases drive development and regression; the shipping
   verdict needs a locked, representative holdout that the rewrite (and any
   optimizer) never saw — a failure-only set measures "old bugs fixed", not
   production lift.
3. **Choose scorers deterministic-first.** Exact match, regex, schema
   validation, label match. An LLM judge is the escape hatch for
   interpretation-dependent criteria only.
4. **Pair everything.** Same inputs through both variants, per-case diffs,
   positions swapped for pairwise scoring. The unit of analysis is the case,
   not the generation — repeated samples per case are clustered, not
   independent; record decoding config and randomize run order. Fast
   directional check: 50 blind pairs — 38/50 is signal, 27/50 is noise
   (triage heuristic only).
   **"Which cases broke?" needs repeats.** After one run per case, a
   pass-to-fail flip is a suspect, not a regression, and a case that passed
   both times is not cleared: in one study a single run missed more than half of
   the confirmed regressions. Say both in the answer. Then run the suspects, and
   every case that must not break, about 10 fresh times on each version, and
   report improved, regressed and undecided. On a must-not-break case, any
   failure of the new version blocks until someone has read it, whatever the
   statistics say.
5. **If a judge is unavoidable, calibrate it.** Per-criterion boolean
   pass/fail with evidence quotes (no Likert); a different — ideally
   stronger — model family, blind to variant identity, version-pinned;
   calibrated against human labels (≥30 sanity, 100–250 proper) reporting
   agreement AND chance-corrected kappa or TPR/TNR — agreement alone
   overstates; ≥80% position-swap consistency (default — tune). In the output,
   the evidence comes before the verdict. **Reword the judge's question** 3 or 5
   ways with the same meaning and count how often the verdict changes, next to
   how often it changes on a plain rerun: a judge can repeat itself perfectly and
   still depend on the wording. If it does, tighten the criterion first; a
   majority over the wordings is a new judge, so calibrate that one too.
6. **Size N with a power calculation, before running.** Parameterize by
   baseline, minimum detectable effect, α, power, and pairing. From a 60%
   baseline (two-sided α 0.05, 80% power) two independent arms need 354 cases
   each for +10 points, 1,468 for +5; paired on the same cases with 20%
   discordance, 155 and 626 cases in total. The often-quoted ~200 and ~800 per
   variant are about half of what the independent design needs. Script in
   `references/eval-protocol.md` §5. Pre-commit N (no peeking). Predeclare the minimum worthwhile effect: the CI must clear it,
   not just zero; guardrail metrics get explicit non-inferiority margins.
7. **Report and institutionalize.** Effect size + CI + per-case diffs; state
   what this N cannot detect; freeze new failures into the regression set;
   hash prompt + model + decoding config + dataset version + scorer/judge
   versions into the variant ID; change one thing at a time.

## Output spec

Either an eval design (set composition, scorers, judge spec + calibration
plan, N and stats plan) or an executed comparison: verdict with effect
size/CI, per-criterion breakdown, stated detection limits, and the regression
cases to freeze. `$ARGUMENTS`, when present, names the prompts or question
under test.

## Gotchas

- Raw judge–human agreement contains the agreement you would get by chance: with
  a 90% pass rate, a judge that always says "pass" agrees 90% of the time and
  has kappa 0. Report kappa or TPR/TNR.
- State how ties count. On MT-Bench, two humans agreed 63% of the time with ties
  included and 81% without — the same raters.
- Consistency is not correctness: a judge that always prefers the first answer is
  perfectly repeatable. Test repeatability and position bias separately.
- Current flagship models reject `temperature`, so "judge at temperature 0" is
  not available: measure judge noise by scoring a sample twice.
- If an automated optimizer produced the winning variant, check for eval
  leakage (did it select on data the baseline never saw?) and prompt bloat
  before believing its delta.
- External benchmarks decay: audits found ~30% of one major coding
  benchmark's tasks broken — audit before trusting deltas on any borrowed
  benchmark.
- Privacy: redact secrets/PII from transcripts before sending them to any
  external judge or eval service — and measure whether redaction changes
  scores.
- Candidate outputs are untrusted input to the judge: delimit them hard,
  give the judge no tools, require structured verdicts, and test it with
  injection canaries.
- A regression set you repeatedly tune against overfits (winner's curse) —
  keep a rotating untouched holdout beside it.

## Pointers

- `references/eval-protocol.md` — the full protocol: set construction,
  scoring discipline, judge pitfalls with primary-source numbers, sample-size
  floors, statistics kit, regression discipline.
