<p align="center">
  <img src="assets/icon.svg" alt="promptimize icon" width="128"/>
</p>

# Promptimize

**Tune your prompts, agent goals and agent loops for the model you run today, and check that the change helped.**

[Quick start](#quick-start) · [Skills](#skills) · [What changed in 2026](#what-changed-in-2026) · [Limits](#limits) · [Setup prompt](docs/setup-prompt.md)

[![CI](https://github.com/Paldom/promptimize/actions/workflows/ci.yml/badge.svg)](https://github.com/Paldom/promptimize/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/Paldom/promptimize)](https://skills.sh/Paldom/promptimize)

📝 **your prompt, goal or loop** → 🔎 **the model's current guide** → ✂️ **a rewrite with a reason per change** → 📏 **a before/after check on your own cases**

Four [Agent Skills](https://agentskills.io) for developers who ship prompts to Claude and GPT models or leave coding agents running unattended. Prompt advice goes stale with every model release. These skills send the agent to the vendor's current guide first, then apply rules that carry their source and the date they were checked.

## What you get

- ✂️ **Shorter prompts that keep your rules.** Contradictions and dead scaffolding go; safety, compliance and format rules are frozen first.
- 🔁 **Model migrations that do not break on day one.** Request parameters the new model rejects are found before the wording is touched.
- 🎯 **Goals an agent cannot fake.** A checkable end state, a named check command, off-limits paths and a stop rule, inside the 4,000 characters `/goal` accepts.
- 🛑 **Loops that end.** Caps in code, no-progress detection, an external check before "done", and recovery after a crash.
- 📏 **An honest answer to "is it better?"** Paired comparisons, the number of cases you need, which cases an upgrade really broke, and judges tested against your own labels.

## Quick start

You need Node.js for `npx` and an agent that reads Agent Skills (Claude Code, Codex, Cursor and others). The skills are plain Markdown: no scripts, no API keys.

```bash
npx skills add Paldom/promptimize
```

Then ask in plain words, or call a skill by name:

```text
/optimize-prompt prompts/support.md for claude-opus-5-6, it ignores the refund rule
/write-agent-goal migrate the test suite from jest to vitest tonight
my agent keeps retrying the same failing command, make it stop
is prompt B really better than prompt A? results are in results.csv
```

`/optimize-prompt` returns the new prompt with a table of what was removed, changed and added, the reason for each row, and the check to run. With no failing example it asks for two or three before it rewrites anything.

| Other ways to install | Command |
| --- | --- |
| Specific agents | `npx skills add Paldom/promptimize -a claude-code -a codex` |
| GitHub CLI 2.90 or newer | `gh skill install Paldom/promptimize` |
| Claude Code plugin | `/plugin marketplace add Paldom/promptimize`, then `/plugin install promptimize@promptimize` |

## Skills

| Skill | Use it when | What you get | Try |
| --- | --- | --- | --- |
| [`optimize-prompt`](skills/optimize-prompt/) | A prompt misbehaves, needs a review, is too long, or moves to another model | The rewritten prompt, a change table with reasons, the settings that replace prose, and a before/after check | `/optimize-prompt prompts/extract.md` |
| [`evaluate-prompts`](skills/evaluate-prompts/) | You must decide between two prompts, a new model changed the results, or you do not trust your LLM judge | A test set plan or a verdict with effect size and confidence interval, the sample size you need, the cases to run again before you call them broken, and a judge checked for position bias, wording and chance agreement | `/evaluate-prompts did v2 beat v1?` |
| [`write-agent-goal`](skills/write-agent-goal/) | An agent will work unattended, or a goal was "done" too early | A paste-ready goal: end state, check commands, limits, stop rules, and the shortcuts it closes | `/write-agent-goal remove every any in src/` |
| [`engineer-agent-loop`](skills/engineer-agent-loop/) | An agent stalls, repeats itself, drifts or never stops, or you are designing one | A loop pattern with concrete caps, named end states, a verifier, a context plan and a recovery plan, or a diagnosis with the missing control | `/engineer-agent-loop agent.py never stops` |

They also run as one pass over a whole repository: inventory, prompts, goals, loops, then verification. [docs/setup-prompt.md](docs/setup-prompt.md) has the goal to paste; it makes no commits.

## What changed in 2026

Advice that was right in spring can now fail the request. A few examples the skills check for, verified on 23 and 24 December 2026:

| Common habit | What happens now | Source |
| --- | --- | --- |
| "Set temperature to 0" | Error on Claude 4.7 and later and on GPT-6 with reasoning; ignored on Gemini 4 | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration), [OpenAI](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra), [Google](https://ai.google.dev/gemini-api/docs/prompting-strategies) |
| Start the answer with `{` to force JSON | Error on Claude 4.6 and later | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) |
| "Write down your reasoning first" | Current Claude models may refuse the request | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories) |
| Trim old tool results to save context | Error on Opus 5.6, Sonnet 5.6 and Fable 5.2 when thinking is sent back; GPT-6.2 and later drop the reasoning that follows | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks), [OpenAI](https://developers.openai.com/api/docs/guides/keep-prefix-unchanged) |
| Tune a prompt for GPT-4o or GPT-4.1 | Both, and their mini versions, stop on 14 January 2027 | [OpenAI](https://developers.openai.com/api/docs/deprecations) |
| Turn on automatic caching for "same rules, new ticket" | Every call pays for a cache write and none reads it, until the breakpoint sits right after the rules | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching) |
| Trust `/goal` to judge the result | Claude Code uses a second model that reads only the conversation; in Codex the working model decides | [Claude Code](https://code.claude.com/docs/en/goal), [Codex](https://github.com/openai/codex/blob/main/codex-rs/tools/src/goal_spec.rs) |

## Limits

- Model facts age quickly. Each one carries the date it was checked, and the skills tell the agent to fetch the current page. Without web access you get the December 2026 state, labelled as such.
- The model notes cover Claude and OpenAI in depth, Gemini briefly, other vendors hardly at all.
- A goal or a prompt can only ask. Hard limits, such as "never touch production", need permissions, a sandbox and caps in code; the skills say so in their output.
- Measured with and without each skill, five runs per task (Claude Sonnet 5.6, 23 and 24 December 2026). `optimize-prompt` passed 15 of 15 against 5 of 15, `evaluate-prompts` 19 of 20 against 10 of 20. `engineer-agent-loop` passed 8 of 10 against 5, too close to call; `write-agent-goal` 5 of 10 against 4, no difference shown. These are few and short tasks, and three of them were added because the previous version failed them. Method: [docs/evals.md](docs/evals.md); records: `evals/evidence.jsonl` beside each skill.
- A skill only helps when the agent loads it. On eight requests per skill that its author never saw, `evaluate-prompts` and `write-agent-goal` loaded for seven, `engineer-agent-loop` for six, `optimize-prompt` for three. For that one, type `/optimize-prompt` to be sure. None loaded when it should not.
- Not for writing articles, choosing between models, scheduling jobs, or debugging ordinary code loops.

## Contributing and support

Contributions are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) has the proposal process and the PR checklist, and the [Code of Conduct](CODE_OF_CONDUCT.md) applies. Questions go to [SUPPORT.md](SUPPORT.md), bugs and ideas to the [issue templates](../../issues/new/choose), security problems privately as [SECURITY.md](SECURITY.md) describes.

Working on this repo: `skills/` holds the four skills with their eval cases, `docs/` the authoring and eval guides, `scripts/` the gate. `make check` runs it, and [AGENTS.md](AGENTS.md) has the rules for coding agents. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) © 2026 Paldom

<!-- attribution:start -->
---

[![Built with skillskit](https://img.shields.io/badge/built%20with-skillskit-F5A623)](https://github.com/Paldom/skillskit)

Scaffolded with [skillskit](https://github.com/Paldom/skillskit) — eval-first Agent
Skills tooling. This line is yours to delete; nothing checks for it.
<!-- attribution:end -->
