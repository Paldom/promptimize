# Technique Rules for Prompt Rewriting

Evidence-based rules an agent applies when rewriting a prompt. Sources re-checked
2026-12-23; version-tied facts live in `model-notes.md` and win over this file.

## Contents

- [Instruction design](#instruction-design)
- [Few-shot examples](#few-shot-examples)
- [Chain-of-thought](#chain-of-thought)
- [Persona](#persona)
- [Structured output](#structured-output)
- [Decomposition](#decomposition)
- [Layered default stack](#layered-default-stack)

## Instruction design

- Put the task first: instruction at the top or in the system prompt, never buried
  under context (https://help.openai.com/en/articles/6654000-prompt-engineering).
- Exception — long-context prompts: context first, question LAST
  (https://ai.google.dev/gemini-api/docs/prompting-strategies). For prompt caching:
  static content first, variable user content last.
- Separate instructions from data with delimiters (`###` or triple quotes)
  (https://help.openai.com/en/articles/6654000-prompt-engineering).
- Specify role, audience, format, and constraints explicitly. Role + output contract
  + negative constraints outperform persona flourishes.
- Write negative constraints ("do NOT ...") with the same specificity as positive
  ones. Ban-lists are underused and effective against style/format drift.
- Precision over persona: spend words on the instruction, not on the role
  (evidence under [Persona](#persona)).
- Remove contradictions between instructions — modern models follow instructions
  with high precision, and contradictions waste reasoning tokens. Use Markdown
  structure only where semantically correct
  (https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide).
- Repetition is a regime call: state each rule once for reasoning models. For a
  model that does not reason, sending the whole prompt twice improved accuracy in
  one study (https://arxiv.org/abs/2512.14982); that is not evidence for repeating
  single rules.

## Few-shot examples

- Dosage: 2–5 diverse, high-quality examples for classification, extraction, style,
  and format tasks. Returns diminish quickly; there is no fixed number at which they
  turn negative, so test with and without the last few.
- Format consistency and label distribution matter more than label correctness
  (Min et al. 2022). Inconsistent example formatting actively hurts.
- Coverage: at least 1 example per class plus 1 near-boundary case; 3 diverse
  examples beat 10 similar ones. Cover edge cases (ambiguous input, empty input),
  not just the happy path.
- Include one deliberately plain-but-correct "sanity baseline" example to stop
  drift toward verbosity and inflated tone.
- When to skip: if zero-shot already works, add nothing — examples bias output
  toward their own distribution. Vendor defaults differ (Anthropic 3–5, OpenAI
  zero-shot first, Google always): table in `model-notes.md` §1.
- Selection trap: dynamic (retrieved, semantically similar) example selection is
  not reliably better than random selection (https://arxiv.org/abs/2512.22966,
  clinical-domain study). Dynamic few-shot is common for text-to-SQL/extraction —
  still A/B it against zero-shot and random selection before shipping.
- Few-shot collapse: too-similar examples teach the surface pattern, not the task.
- Handoff boundary: few-shot fails on genuine multi-step reasoning — that is where
  CoT (on non-reasoning models) takes over.

## Chain-of-thought

### Regime split — where CoT pays

- Meta-analysis of 100+ papers: CoT gains concentrate in math, symbolic, and logic
  tasks; much smaller elsewhere. On MMLU, no-CoT ≈ CoT unless the question or the
  response contains "=" (Sprague et al., "To CoT or not to CoT?", https://arxiv.org/abs/2409.12183).
- Wharton "Prompting Science Report 2: The Decreasing Value of Chain of Thought"
  (https://arxiv.org/abs/2506.07142), GPQA Diamond: non-reasoning model gains
  4.4% (GPT-4o-mini, not significant), 11.7% (Sonnet 3.5), 13.5% (Gemini Flash
  2.0). Reasoning models: 2.9% (o3-mini), 3.1% (o4-mini), −3.3% (Gemini Flash
  2.5). Time overhead: reasoning models 20–80% longer, non-reasoning models
  35–600% longer.
- Rule: prompt CoT only on non-reasoning models, and only for math/symbolic/
  multi-step tasks. Heuristic: if a human would write the steps down, CoT helps.
- CoT can hurt simple retrieval and classification (second-guessing a correct
  first impression — Gemini Flash 2.5 measured −3.3% with CoT) and
  perception-heavy multimodal tasks.
- Reasoning models: "think step by step" buys ≤~3% measured gain at 20–80%
  extra latency, and OpenAI advises against it. Control depth with the effort
  parameter instead (`model-notes.md` §1).
- Few-shot CoT exemplars add ~nothing over zero-shot CoT on strong models
  (https://arxiv.org/abs/2506.14641) — don't spend tokens on worked examples of
  reasoning.
- Long-context tasks are where CoT still earns its cost
  (https://arxiv.org/abs/2502.20790).

### Named-stages pattern (when CoT is warranted)

- Name 4–7 domain-specific reasoning stages instead of generic "think step by
  step".
- Wrap the trace in `<reasoning>`/`<answer>` tags; keep the trace out of
  user-facing output. Only for models that do not reason: current Claude models can
  refuse a prompt that asks for a reasoning section (`model-notes.md` §1).

### Reason-then-format (two-pass)

- Format tax: schema-constrained decoding degrades reasoning on hard tasks
  ("thinking in JSON").
- On a reasoning model the tax is mostly gone: the schema does not apply to
  thinking, so "Claude can think freely and still produce structured output"
  (https://platform.claude.com/docs/en/build-with-claude/structured-outputs).
- Otherwise: pass 1 reasons in free text; pass 2 is a cheap formatting call into
  the schema.

## Persona

- Persona is a tone/vocabulary/framing device, not an accuracy lever. 162 personas
  on 2,410 factual questions across 4 model families: no improvement over no
  persona (https://arxiv.org/abs/2311.10054, EMNLP 2024 Findings). Expert personas
  on GPQA Diamond and MMLU-Pro across 6 models: no consistent benefit, and a
  mismatched expert sometimes hurt (https://arxiv.org/abs/2512.05858).
- Anthropic still recommends a one-sentence role in the system prompt to focus
  "behavior and tone". That is the use it is good for.
- Still use persona for advisory, critique, and style tasks: concrete role +
  scenario + output constraints. Persona goes in the system prompt; the task goes
  in the user turn.

## Structured output

### Mode tiers

- Four rungs, in reliability order: prompt-and-pray (never in production) →
  provider JSON mode (valid syntax only) → validate-and-retry (e.g. Instructor:
  auto-retry feeding the validation error back; raises tail latency on failing
  calls) → constrained decoding / strict schema mode (schema-conformant by
  construction on most models, modest overhead). Retry composes with either mode — a retry
  loop on top of strict decoding covers residual semantic failures. Published
  percentages for these rungs trace only to secondary blogs — trust the
  ordering, not any specific numbers.
- JSON mode ≠ schema adherence. OpenAI verbatim: "While both ensure valid JSON is
  produced, only Structured Outputs ensure schema adherence."
  (https://developers.openai.com/api/docs/guides/structured-outputs).
- OpenAI strict mode requires: all properties required, `additionalProperties:
  false`, optionality expressed via null types (same page).
- **Strict is not a guarantee on the newest Claude models.** Up to Claude 5.5
  (and Fable 5.2) the schema is enforced. On Opus 5.6 and Sonnet 5.6 the output
  can fail to match: HTTP 200 with `stop_reason: "schema_enforcement_failed"`.
  Parse only on `end_turn`, retry once, then check that prompt and schema ask for
  the same keys
  (https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches).
- Everywhere: a refusal or the output limit can still end a response early. Keep
  that branch.
- Gemini supports a subset of JSON Schema; streamed chunks are valid partial JSON
  (https://ai.google.dev/gemini-api/docs/structured-output).

### Schema discipline

- Fabrication trap: a required field with absent source data invites a hallucinated
  plausible value, and retry loops convert uncertainty into confident wrong values.
- Nullable-fields discipline: make possibly-absent fields nullable or allow
  "unknown"; request evidence spans; keep schemas flat; handle refusals as a
  distinct branch; mind the output-token ceiling. Keep the property **required and
  allow `null`**: an optional property can be skipped even when the source has the
  value (Anthropic recommends it on every model; OpenAI strict mode requires it).
- Enum values can come back with different capitalization on Claude 5.5 and earlier and
  on Fable 5.2, without an error: compare them case-insensitively, and do not use values
  that differ only in case
  (https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models).
- **The schema is a second prompt.** In a labeling test, wrong definitions in the schema
  overrode a correct system prompt and cost 5–45 points, depending on the model
  (https://arxiv.org/abs/2608.08254; made-up labels, one task). Define each label once, by
  default in the system prompt, and leave the definition out of the schema. If both must
  carry it, change both in the same edit.
- Enum bias: constrained decoding forces SOME answer into a required enum —
  expect confident wrong values. Practitioner reports find model-emitted
  confidence scores uncorrelated with accuracy — do not rely on them to catch
  this.
- Validate values, not shape: schema-valid ≠ semantically correct. Always parse
  and validate with pydantic/zod-style checks on the values themselves.
- Field order matters: the fields are written one after the other, so the answer goes
  **after** what it depends on. Answer-first schemas caused steep drops, most in small
  models (https://arxiv.org/abs/2610.12056); a required reasoning field in front of the
  label added 15–24 points where the model had room to improve
  (https://arxiv.org/abs/2608.08254).
  - Current Claude models can refuse a `reasoning` field (`model-notes.md` §1). Put a
    quote or the rule that applies in front of the answer instead; its gain is untested.
  - Make these fields required. On Claude, optional fields can move, and strict tool inputs
    come in any order, so use `output_config.format`
    (https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules).
- Two old JSON tricks fail on current Claude models: prefilling the assistant turn
  with `{` is a 400 error from Claude 4.6 on, and forcing a tool call with
  `tool_choice` is a 400 error on Fable 5.1+, Opus 5.5+ and Sonnet 5.5+. Use
  `output_config.format`. Prefill plus a stop sequence remains an option only where
  no native mode exists.

## Decomposition

- Decompose only when a single prompt is unwieldy; keep cohesive tasks in one
  prompt. Cost of chaining: more calls, more latency.
- Two-step chains (diagnose → generate) often beat single mega-prompts.
- Standard shapes: plan → execute → verify, or draft → critique → revise.
  Validate intermediate outputs at each step.

## Layered default stack

Apply in order; stop at the first layer that meets the quality bar. Combinations
beat single techniques — CoT + few-shot gave the best precision/recall balance,
while self-reflection was unstable (https://arxiv.org/abs/2510.16091).

1. Baseline: role + task + explicit constraints + output format.
2. Few-shot: only for ambiguity zero-shot can't resolve (2–5 diverse examples).
3. CoT: only where the regime split says it pays (non-reasoning model,
   math/symbolic/multi-step) and proven by A/B.
4. Schema: strict structured output on machine-consumed output only, with
   nullable-fields discipline.
5. Decompose: last resort, when the single prompt stays unwieldy.
