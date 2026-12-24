# Changelog

All notable changes to this repository's skills are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning: [SemVer](https://semver.org) on the plugin manifest
(breaking skill-interface change → major, new skill → minor, fix → patch).

## [Unreleased]

## [0.1.2] - 2026-12-24

### Added
- `optimize-prompt`: checks first whether the target model is about to be shut down, with the
  dates (GPT-4o and GPT-4.1 stop on 14 January 2027) and the pages to look them up.
- `optimize-prompt`: prompt caching. Where the breakpoint goes when only the end of the request
  changes, the minimum length per model, and why a shorter prompt can cost more.
- `optimize-prompt`: treats schema and tool descriptions as part of the prompt, puts evidence
  before the answer, expects up to a third more tokens on newer Claude models, and keeps one
  "work it out" line for number-only answers on Opus 5.6.
- `evaluate-prompts`: "which cases did the upgrade break?" One run per case cannot say. The skill
  now calls flips suspects, does not clear the other cases, and asks for repeated runs.
- `evaluate-prompts`: tests whether a judge changes its verdict when its question is reworded.

### Changed
- `optimize-prompt` also loads for prompt reviews and short questions about prompting. It missed
  1 of 12 listed requests, the old description 4. On 8 unseen requests nothing changed: both
  missed 5, often because the agent's built-in `claude-api` skill loaded instead.
- `evaluate-prompts` also loads for "is this gain real?" and "can I trust this judge?". It missed
  0 of 13 listed requests, the old description 2; on 8 unseen ones 1 against 2.
- README: new results with and without each skill, and how often each one loads.

### Fixed
- `optimize-prompt`: a cache write with the long lifetime costs 2× plain input on Claude (1 hour)
  and 2.5× on OpenAI (12 hours). The notes said 1.25× for every lifetime.
- `optimize-prompt`: removed a cutoff for the number of examples that had no source.

Each new behavior was tested on a case the previous version failed in 5 of 5 runs; the new one
passed 5 of 5 (Claude Sonnet 5.6). `write-agent-goal` and `engineer-agent-loop` did not change:
no tested request showed a gap to fix.

## [0.1.1] - 2026-12-23

### Added
- README: results with and without each skill, the ones without a difference included.

### Changed
- `engineer-agent-loop` now also loads for short questions, such as how many steps or subagents
  to allow. Measured live against the previous description (Claude Sonnet 5.6): it missed 2 of 14
  listed requests, the old one 7 of 14. On 8 unseen requests both missed 2, and neither loaded
  when it should not.

## [0.1.0] - 2026-12-23

### Added
- `optimize-prompt` — rewrites and tunes existing prompts for current frontier
  models (regime rules, contradiction removal, few-shot dosage, structured
  output, checked rewrites), with references on techniques, model-specific
  notes (Claude Fable 5, GPT-5.6), and automated-optimization escalation.
- `write-agent-goal` — drafts goal text for autonomous agent runs with
  machine-checkable success conditions, evidence requirements, scope and
  permission limits, and retry/budget exits; verified `/goal` + Stop-hook
  mechanics in references.
- `engineer-agent-loop` — designs and diagnoses agentic loops: supervisor-owned
  termination, effective bounds, no-progress detection, external verifier
  gates, context/compaction budgeting, crash recovery.
- `evaluate-prompts` — standalone prompt evaluation: failure-derived test sets,
  paired A/B with sample-size math, deterministic checks before calibrated
  LLM judges.
- `docs/setup-prompt.md` — paste-ready `/goal` composing the four skills into
  a repo-wide improvement workflow.
- Repository scaffolded from the skills template.
- skillskit 0.4 tooling: trigger scoring, lint, security scan and live evals against a real agent.
- Two graded quality cases per skill, so each can be measured with and without it.
- `optimize-prompt`: where to fetch each vendor's current model list and prompting
  guide, a table of request parameters that current models reject, and per-model
  behavior notes for Claude Fable 5.2, Opus 5.6, Sonnet 5.6, Haiku 5.5 and GPT-6.x.
- `write-agent-goal`: `/goal` in Codex beside Claude Code, and how to start an
  unattended run with enforced caps.
- `engineer-agent-loop`: a bounded, tested version of the Ralph loop, and guidance on
  how many subagents to start and when they stop.
- `evaluate-prompts`: sample-size table and a small standard-library script for
  independent and paired comparisons.
- `optimize-prompt`: a warning that OpenAI's dashboard Prompt Optimizer and Evals
  platform shut down on 2026-11-30.

### Changed
- Model, API and tool facts re-checked against the vendors' pages on 2026-12-23. The
  notes no longer assume Claude Fable 5 and GPT-5.6 are the newest models.
- `optimize-prompt`: few-shot advice follows the target vendor (Anthropic 3–5 examples,
  OpenAI zero-shot first, Google always some) instead of "0–1 on reasoning models".
- `optimize-prompt`: GEPA no longer waits for MIPROv2 to plateau; the choice depends on
  whether your metric can return written feedback.
- `engineer-agent-loop`: compaction thresholds are given in tokens for 1M windows, and
  old tool results are kept out of the history instead of being edited out of it.
- README rewritten: who it is for, what each skill returns, what changed in 2026, limits.
- `optimize-prompt`: its description no longer promises guidance for two outdated models.
- `engineer-agent-loop`: its description names subagents and context compaction, which the
  trigger scoring needs. Both new descriptions were compared live with the old ones: no
  worse, and not better by enough to call it a gain. The records are in `evals/evidence.jsonl`.

### Fixed
- JSON output on Claude: the advice to force a tool call fails with a 400 error on
  current models, and strict schemas are not a guarantee on Opus 5.6 and Sonnet 5.6.
- The DSPy `MIPROv2` example passed its datasets by position; they are keyword-only.
- `/goal`: the 4,000-character limit is official, not a rumor. In Codex the working
  model marks its own goal complete; the skills said a separate model did.
- `evaluate-prompts`: sample sizes of ~200, ~800 and ~5,000 per variant were about half
  of what two independent arms need. Human agreement on MT-Bench is 63% with ties and
  81% without; only the first number was given.
- Removed figures from a paper on LLM judges that arXiv has withdrawn
  (arXiv 2606.19544).
- Corrected sources for several quotes, replaced the evidence on personas with two
  studies that measure accuracy, and restored the full text of the progress-audit
  instruction.
- `engineer-agent-loop`: `PreToolUse` hooks deny a call with `permissionDecision`, not
  `decision`; Claude Code compacts at about 367K tokens on 1M models, not 967K.
