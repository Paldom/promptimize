# Prompt Evaluation Protocol

Verification protocol for prompt changes. Run this before believing — or shipping —
any "improved" prompt. Study figures carry a source, re-checked 2026-12-23; numbers
marked "default" are practice, not measurement.

## Contents

1. [Minimal before/after protocol](#1-minimal-beforeafter-protocol)
2. [Deterministic checks first](#2-deterministic-checks-first)
3. [Scoring discipline](#3-scoring-discipline)
4. [LLM-judge pitfalls](#4-llm-judge-pitfalls)
5. [Statistics when it matters](#5-statistics-when-it-matters)
6. [Regression discipline](#6-regression-discipline)

---

## Minimum bar (quick checklist)

- [ ] Eval set built from 30–100 real cases, not synthetic; verdict set untouched by the rewrite
- [ ] Deterministic scorers wherever possible; judge only where unavoidable
- [ ] Paired runs on identical inputs; positions swapped for pairwise
- [ ] Boolean per-criterion scoring with evidence quotes, no Likert
- [ ] Judge calibrated against human labels (≥80% agreement, kappa reported)
- [ ] Verdict changes counted across 3 or 5 wordings of the judge's question, next to plain reruns
- [ ] "Broken" cases confirmed by repeated runs; unflipped cases not called safe
- [ ] N pre-committed; bootstrap CI on the diff excludes zero
- [ ] Failures frozen into the regression set; variant ID hashes prompt+model+config

## 1. Minimal before/after protocol

- Build the eval set from 30–100 real production failures/traces. Never
  LLM-synthesize cases for the verdict — synthetic sets skew happy-path
  (clearly labeled synthetic challenge cases are fine as a separate slice).
- Mix ~80% real cases, ~20% adversarial.
- Split roles to avoid leakage: development/error-analysis cases (from
  failures; the rewrite may see them) vs a locked, representative holdout
  (untouched by prompt development or optimizer selection — the only basis
  for a shipping verdict) vs the frozen regression suite. A failure-derived
  set alone estimates "old bugs fixed", not production lift.
- Before touching any harness, hand-grade ~30 real outputs and cluster failures
  by type (Hamel Husain's error-analysis-first method). Frameworks operationalize
  what manual analysis found; they don't replace it.
- Compare paired, always: same inputs, same scorer, both variants, with per-case
  diffs. Never Monday-baseline vs Tuesday-candidate.
- Fast directional check: 50 blind pairwise samples. Rewrite wins 38/50 (76%) =
  strong signal; 27/50 = noise — stop and rethink. A coin-flip triage
  heuristic only; decisions use the power-calculated N below.
- Prefer downstream behavioral metrics when they exist: reply rate, resolution
  rate, user-edit rate, code-accepted-unmodified.
- Fix one primary metric plus non-regressable guardrails (latency, cost, refusal
  rate, safety subset) before running anything.

## 2. Deterministic checks first

- Score with deterministic checks wherever the criterion allows: exact match,
  regex, JSON schema validation, label match.
- "LLM-as-judge is an escape hatch, not a default." Reach for a judge only when
  no deterministic check can express the criterion.
- Score format and content separately. In one GPT-5.5 → 5.6 comparison, the new
  model lost 3.9 points on an instruction-following set under strict checks and
  0.04 when formatting was tolerated ([arXiv 2608.17719](https://arxiv.org/abs/2608.17719)).
  If a parser needs the exact format, a formatting loss is a real regression, but it
  has other fixes: the prompt, a schema, or the parser.
- For agent prompts, score trajectories — tool choice, arguments, ordering,
  fabricated execution — not just final answers.

## 3. Scoring discipline

- Kill 1–10 / Likert scales: judges mean-revert to 7–8.
- Use per-criterion boolean pass/fail for rubric judgments, each verdict
  justified with an evidence quote from the output. Decomposed atomic yes/no
  questions correlate better with human judgment — the strongest-consensus
  finding across sources. (Inherently comparative or continuous criteria
  still warrant pairwise, ordinal, or direct task metrics.)
- Rubric quality beats judge model: "weak judge + great rubric beats great judge
  + weak rubric."
- Rubric mechanics: per-level anchors, one prompt per criterion, 3–5 dimensions
  max. Tightening the spec cut judge variance 30–50% (single-source figure).

## 4. LLM-judge pitfalls

- Raw agreement includes agreement by chance. Cohen's kappa removes it:
  κ = (p_o − p_e) / (1 − p_e). Example: 90% of items are good and the judge always
  says "pass" → 90% agreement, κ = 0, TNR = 0. Report TPR/TNR + kappa, never raw
  agreement alone. (A widely quoted figure of 33–41 points of "kappa deflation"
  comes from arXiv 2606.19544, which arXiv withdrew in November 2026 for not meeting
  its content standards. Do not cite it.)
- Consistency is not correctness: a judge that always picks the first answer
  repeats itself perfectly. Measure test-retest, position bias and wording
  separately.
- Wording: rewording a judge's prompt without changing its meaning cut agreement
  from κ 0.89 (same prompt, five runs) to about 0.40 on average over five judge
  models, pass/fail questions included; combining several wordings helped
  ([arXiv 2610.38076](https://arxiv.org/abs/2610.38076), Table 2; GPT-4o,
  Llama 3.3 and other models of that age, so measure your own judge). Score the
  calibration set with 3 or 5 wordings and report how many verdicts change, next to
  the changes on a plain rerun. Clearly more changes than reruns produce suggest that
  the criterion is open to interpretation: name what counts as a pass. A majority over
  an odd number of wordings also helps, but calibrate that majority, not the single
  prompt.
- The best judges in one 2025 study (Gemini-2.5-Pro, GPT-5) failed to keep
  consistent preferences in nearly a quarter of difficult cases — "Are We on the Right Way to
  Assessing LLM-as-a-Judge?" (Sage suite,
  [arXiv 2512.16041](https://arxiv.org/pdf/2512.16041)). Self-generated rubrics
  cut inconsistency by 16.1% / 11.0%.
- Human raters disagree too, and the number depends on how ties count. MT-Bench:
  human–human 63% with ties, 81% without; GPT-4 against humans 66% with ties, 85%
  without ([arXiv 2306.05685](https://arxiv.org/abs/2306.05685), Table 5). State the
  convention, measure your own raters' agreement first, and use it as the ceiling
  for the judge.
- Position bias: always run both orderings (swap A/B positions); require ≥80%
  swap-consistency, otherwise move to a stronger judge. The bias is driven by
  quality gap, not response length
  ([IJCNLP 2025](https://aclanthology.org/2025.ijcnlp-long.18/)).
- Calibrate the judge against 100–250 human-labeled examples (minimum 30 for a
  sanity check); gate at ≥80% agreement AND report the chance-corrected
  kappa / TPR-TNR alongside it — the agreement gate is a screen, never the
  reliability claim (see chance agreement above). Thresholds are defaults to
  tune.
- Judge hygiene: different — ideally stronger — model family than the
  generator; blind to variant identity; pin the exact model ID, not a moving
  alias; re-calibrate on any change; spot-check 5–10% of production scores.
- No temperature knob: Claude 4.7 and later and GPT-6 with reasoning reject
  `temperature`. Estimate judge noise by scoring a sample twice at a fixed effort
  level, and record that level.
- Ask the judge for a short quote as evidence and then the verdict, in that order:
  the fields are written one after the other, so a verdict that comes first is not
  based on the quote that follows ([arXiv 2610.12056](https://arxiv.org/abs/2610.12056): answer-first
  schemas lost accuracy, most in small models). Do not ask for its reasoning: a `reasoning` field can get the request refused on current Claude
  models
  ([refusal categories](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories)).
- Judge cost control: cascade — a cheap judge scores the bulk, a frontier judge
  re-scores only the disagreements.
- Benchmarks fail too: OpenAI's audit found ~30% of SWE-Bench Pro's 731 public
  tasks broken
  ([openai.com](https://openai.com/index/separating-signal-from-noise-coding-evaluations/)).
  Audit any external benchmark before trusting deltas on it.

## 5. Statistics when it matters

- Sample-size planning (binary metric, 60% baseline, two-sided α 0.05, 80%
  power). "Discordance" is the share of cases where the two prompts get a
  different result; estimate it on the first 30–50 cases.

  | Lift to detect | Independent arms, cases per arm | Paired, 20% discordance, cases in total | Paired, 10% discordance |
  |---|---|---|---|
  | 10 points | 354 | 155 | — |
  | 5 points | 1,468 | 626 | 312 |
  | 2 points | 9,333 | 3,923 | 1,960 |

  Rules of thumb of ~200, ~800 and ~5,000 per variant circulate; they are about
  half of what the independent design needs.
- What a small set can see at 80% power: 50 cases ≈ 27 points unpaired, 18 points
  paired at 20% discordance; 20 cases ≈ 43 and 28 points. Below that, "no
  difference found" means "could not have found one".
- Compute it for your own numbers (Python standard library):

  ```python
  from math import ceil, sqrt
  from statistics import NormalDist
  z = NormalDist().inv_cdf

  def n_independent(p1, p2, alpha=0.05, power=0.8):  # per arm
      spread = p1 * (1 - p1) + p2 * (1 - p2)
      return ceil((z(1 - alpha / 2) + z(power)) ** 2 * spread / (p1 - p2) ** 2)

  def n_paired(lift, discordance, alpha=0.05, power=0.8):  # total cases, McNemar
      a, b = z(1 - alpha / 2) * sqrt(discordance), z(power) * sqrt(discordance - lift**2)
      return ceil((a + b) ** 2 / lift**2)

  print(n_independent(0.60, 0.70), n_paired(0.10, 0.20))  # 354 155
  ```
- No peeking: checking p<0.05 every 10 samples and stopping early inflates the
  false-positive rate to ~30% (reported). Pre-commit N before the run.
- One run per case does not show which cases changed. In a study with 50 runs per
  item on three GPT-5.4 → 5.6 upgrades, 202 item-level regressions were confirmed and
  single runs showed 87 of them. Of the 175 pass-to-fail flips in single runs, 87 were
  confirmed regressions, 54 stayed inconclusive and 34 were not regressions
  ([arXiv 2608.17719](https://arxiv.org/abs/2608.17719), Table 4; benchmark items, not
  production traffic). Rising averages hid regressions on up to 8.3% of the items.
  - Call a flip a suspect. Do not call the other cases safe.
  - Rerun suspects and must-not-break cases on both versions, and leave out the run
    that raised the suspicion. For one case at a time the repeats can be tested; never
    pool them across cases.
  - Ten runs are a screen, not proof. Three runs each can never reach p < 0.05; from a
    perfect score a case has to fall to 1/5 or 5/10 (two-sided Fisher's exact test,
    before correcting for many cases). A true drop from 100% to 50% shows up in about
    6 of 10 such tests, a drop to 80% almost never.
  - So must-not-break cases get a stricter rule: any failure of the new version blocks
    until someone has read it.
  - Report three counts, improved, regressed and undecided, and the must-not-break
    failures on their own.
- Unit of analysis is the case: repeated generations per case are clustered,
  not independent samples; record decoding configuration; randomize run
  order.
- Bootstrap a 95% CI on the score difference (500–1,000 resamples). CI
  containing zero = don't ship.
- Test choice: Wilcoxon signed-rank (paired, non-normal scores), McNemar
  (paired binary), paired t-test (latency/cost).
- Effect-size bands (continuous scores only — not binary metrics; rules of
  thumb, not decision laws): d < 0.2 ignore; 0.5–0.8 meaningful; ≥ 0.8
  large. Ship decisions rest on the predeclared minimum worthwhile effect
  plus guardrail non-inferiority margins, not on d alone.

## 6. Regression discipline

- Fold every new production failure into a frozen regression set; refresh
  roughly monthly.
- Version everything: hash prompt + model + decoding config + dataset
  version + scorer/judge versions into the variant ID; keep frozen replay
  sets so old runs stay reproducible.
- A regression set you repeatedly tune against will be overfit (winner's
  curse): keep a rotating, untouched holdout beside the frozen suite for
  verdicts.
- Change one thing at a time — a variant that bundles prompt, model, and config
  changes cannot tell you which change moved the metric.
- Pre-write rollout and rollback criteria; wire evals in as CI gates.
- Ship pipeline: offline gate → judge calibration → paired A/B → canary/shadow
  → production monitoring.
