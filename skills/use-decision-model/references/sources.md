# Sources

Reviewed 18 December 2026. The papers are preprints from the last few months, and
most claims about speed and cost come from vendors. Treat the numbers as
direction, and measure on your own traffic before switching.

| Source | What it supports | Limit |
|---|---|---|
| [Large Decision Models (arXiv 2610.15501)](https://arxiv.org/abs/2610.15501) | How LLMs become decision models (option-logit readout, no new head); about 180× faster than reasoning on a 31B model; a router recovering most of the gap to reasoning | English, up to 8 options, contexts under 2k tokens; labels partly from model agreement; reasoning stays more accurate on hard items |
| [Decision Models vs. LLMs as Rubric Judges (arXiv 2609.29769)](https://arxiv.org/abs/2609.29769) | LLM judges cost 16–357× more and take 5–350× longer; confidence ranks errors; cascades mainly save cost | Compared against flash-tier LLMs only; both kinds of judge fail on the same items |
| [Decision Models in Contact Center Tasks (arXiv 2611.22949)](https://arxiv.org/abs/2611.22949) | Many decision models match frontier LLMs on classification; confident answers are more accurate | Most rarely choose a no-answer option; small models judge poorly and show position bias |
| [Decision Models in Long-Horizon Agents (arXiv 2611.17167)](https://arxiv.org/abs/2611.17167) | Poor as agents, useful as per-step judges and teachers | Two agent benchmarks only |
| [Thoughtworks Technology Radar: Decision models](https://www.thoughtworks.com/radar/platforms/decision-models) | Use cases (judging, routing, policy gates, bulk labelling); advice to define evaluation criteria before replacing an LLM | Rated Assess, not Adopt |
| Vendor docs: [Gemini Decisions](https://aistudio.google.com/docs/decisions-api), [Perplexity Decisions](https://docs.perplexity.ai/docs/decisions/decisions.md), [TypeSafe Jev](https://docs.typesafe.ai/introduction/quickstart.md), [Jev confidence](https://docs.typesafe.ai/confidence.md) | Request shape, prices, limits, threshold advice | Change without notice; recheck before use |

The two gates, the feature table and the rollout steps apply these sources to app
backends. No source sets a universal accept threshold or eval-set size.
