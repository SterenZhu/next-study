<div align="center">

# Next Study

**Turn findings from papers into a research question and a first experiment**

[中文](README.zh.md) · [Quick start](#quick-start) · [ShortGPT example](references/shortgpt.md)

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-next--study-1F6FEB)](SKILL.md)
[![MIT License](https://img.shields.io/badge/License-MIT-2DA44E)](LICENSE)

</div>

Next Study helps you develop your own research after reading one or more papers. It starts with a result worth explaining, identifies the question it raises, and specifies the data needed to test each plausible hypothesis. It works across STEM, with an emphasis on AI.

## What it does

| Starting point | What Next Study helps you do |
| --- | --- |
| **One paper** | Find a result worth following up in an ablation, failure case, or unexplained comparison. Say what a follow-up study could establish. |
| **Several papers** | Trace a recurring pattern or compare findings that disagree. Identify which differences in models, data, or evaluation could explain the disagreement. |
| **A tentative explanation** | State what it predicts, specify the samples, controls, and measurements it needs, and choose a small test whose result will change the next step. |
| **New experiment results** | Update the explanation, narrow the question to the conditions that matter, and choose the next comparison. |

## Quick start

1. Install the project as a skill by cloning or copying the whole repository into the directory your agent reads for skills. For Codex, use `~/.codex/skills/next-study`.
2. Share a paper, relevant results, or reading notes. In Codex, explicitly invoke `$next-study`.

~~~text
Use $next-study to turn these two papers into a study I can pursue.
For each hypothesis, tell me what data I need. Pick one small experiment
and explain how each result would change what I do next.
~~~

| What you have | What you can ask |
| --- | --- |
| **An unexpected result** | “The accuracy holds on classification, but generation drops sharply. What should I measure first to understand the difference?” |
| **Papers with differing results** | “Both papers prune decoder layers but report different effects on generation. Which setting should I align first, and what would that comparison tell me?” |
| **Results from a first experiment** | “The models already diverge under the same reference prefix. Which layers or token positions should I examine next?” |

Ask for a Markdown file if you want to save the current question, hypotheses, and experiment plan with your project.

## Worked example

ShortGPT reports that at a pruning ratio of 27.1%, Llama2-7B drops from 45.39 to 43.96 on MMLU and from 19.40 to 0.67 on XSum. A first check uses a few dozen XSum samples to measure token-level differences with a shared reference prefix, then observes where the two models diverge during free generation. [Paper and walkthrough](references/shortgpt.md)

| What the first experiment could show | What to try next |
| --- | --- |
| Predictions stay close under a shared prefix, but free generation degrades. | Give the pruned model equally long prefixes from both models and see whether the original model’s prefix improves the continuation. |
| Predictions differ early even under a shared prefix. | Restore candidate layers and check which ones recover the affected token predictions. |

The first result can motivate a study of whether amplification during generation predicts which layers are safe to remove. The second can motivate a study of what kinds of information the removed layers affect. [Full ShortGPT example](references/shortgpt.md)

## Project files

- [`SKILL.md`](SKILL.md) defines the research workflow.
- [`agents/openai.yaml`](agents/openai.yaml) configures explicit invocation in Codex.
- [`references/shortgpt.md`](references/shortgpt.md) follows the ShortGPT example from the first hypothesis to a potential study.

Maintained by [SterenZhu](https://github.com/SterenZhu) under the [MIT license](LICENSE).
