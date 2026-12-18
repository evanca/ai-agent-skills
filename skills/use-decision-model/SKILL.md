---
name: use-decision-model
description: Use when adding, reviewing or cutting the cost of an AI feature in a web or mobile app backend whose result is a choice from a fixed set of options (classification, tagging, routing, moderation or policy gates, yes/no checks, scores on a scale, LLM-as-a-judge), or when an LLM call that only returns a label, enum or score is too slow or too expensive.
---

# Use a Decision Model

A **decision model** takes a context plus a schema of allowed answers and returns
a calibrated probability for each answer in one forward pass. It generates no
text. Most are instruction-tuned LLMs fine-tuned to read out option logits, so
they understand language like an LLM but answer like a classifier: tens of
milliseconds instead of seconds, and a fraction of the cost per request.

Pick one only when **both** gates below pass: it must fit the task, and it must
be cheaper once evaluation and integration are counted. If either gate fails,
keep the LLM, or skip AI entirely if a rule or a lookup does the job.

## Gate 1: does it fit?

All of these must hold:

- The answer is one option from a set fixed before the call: yes/no, one category,
  or a level on an ordered scale. The set can be built at run time; hosted APIs
  accept up to 255 options, but accuracy is best on short, distinct lists.
- Code consumes the answer (a branch, a flag, a queue, a sort key). Nobody reads
  it as prose, and the feature does not need a written explanation.
- The input is text, or an image, audio or PDF on a provider that accepts it.
  Hosted APIs take long contexts, but published evaluations cover English, up to
  8 options and contexts under about 2k tokens; outside that, measure first.
- The feature can act on "unsure": there is a no-answer option, a confidence
  threshold, or a fallback path.

Any of these means stay with an LLM:

- It writes, summarises, translates, rewrites or chats.
- It extracts free values (names, amounts, dates, addresses) instead of choosing.
- It plans or acts over many steps, or calls tools. Decision models do poorly as
  agents, though they can judge each step of an agent's work.
- The user is shown a reason, or a reviewer needs one per decision.
- A wrong answer is costly and the task needs multi-step reasoning: the reasoning
  model is still several points more accurate on hard items.

## Gate 2: is it cheaper?

Compare per month at the expected volume:

```
llm_cost  = requests × (input_tokens × in_price + (output + reasoning tokens) × out_price)
dm_cost   = requests × input_tokens × dm_in_price               # output is free
          + deferred_share × llm_cost                          # cascade, if used
one_off   = labelling an eval set + integration + another vendor key and failure mode
switch only if dm_cost < llm_cost
           and (llm_cost − dm_cost) × months_you_expect_to_run > one_off
```

A latency budget the LLM cannot meet (inline gates, per-keystroke checks, bulk
backfills that must finish in minutes) can justify a longer payback period. It
never justifies a higher running cost: if `dm_cost ≥ llm_cost`, keep the LLM.

Hosted decision models bill input tokens only, and several questions about the
same input go in one request. Checking five flags costs close to one check: only
the extra instructions and options add input tokens.

At low volume, the LLM you already call usually wins: savings of a few dollars a
month do not pay for an eval set and a second integration. Decision models pay
off at volume, in bulk relabelling, in latency-bound paths, and as the cheap first
stage of an LLM-as-a-judge pipeline.

## Typical app features

| Feature | Verdict |
|---|---|
| Support ticket or feedback category, priority, sentiment | Decision model |
| Content moderation: allow / review / block | Decision model, with low-confidence items to review |
| Routing: which model, tool, queue, screen or prompt to use | Decision model |
| Policy or permission gate before an action | Decision model, failing closed |
| Grading answers against a rubric, LLM-as-a-judge at scale | Decision model first, defer uncertain items to an LLM |
| Spam, duplicate or relevance check on user content | Decision model |
| Search query intent among known intents | Decision model |
| Is this photo or document allowed, damaged, the right type | Decision model on a provider that takes images or PDFs |
| Pick 1 of 2,000 products or articles | Retrieval or embeddings, then maybe a decision model on the top few |
| Reply, summary, title, description, translation | LLM |
| Pull fields out of a receipt or email | LLM with structured output |
| Explain to the user why something was flagged | LLM (a decision model may still make the flag) |
| Fewer than a few thousand calls a month, already on an LLM | Keep the LLM |

## Implement

Read [providers](references/providers.md) to pick a hosted API, open weights, or
an LLM logprob fallback. Read [integration](references/integration.md) for the
server function, schema design, cascade and fallback code.

1. Call it from the backend only. The API key is a billable server secret.
2. Write the schema as a contract: mutually exclusive options, each with a one-line
   meaning; an explicit `none` or `unsure` option; a version string stored with
   every decision.
3. Act by confidence: above the accept threshold, act; between thresholds, defer
   to an LLM or a person; below, take the safe default. Gates fail closed.
4. On timeout or provider error, fall back to the LLM path or the safe default.
   Never fail open on a moderation or permission gate.
5. Log input hash, schema version, probabilities, chosen option and latency, so
   thresholds can be retuned from real traffic.

## Evaluate before switching

1. Label a few hundred real, representative inputs, including edge cases and
   inputs that should land on `none`. Keep a held-out split.
2. Run the current LLM and the candidate decision model on the same items. Record
   accuracy, abstention rate, latency and cost per 1,000 calls.
3. Check calibration: among answers given at 0.9 confidence, about 90% should be
   right. If not, fit a temperature on the validation split, or set thresholds from
   observed precision instead of raw probabilities.
4. Pick thresholds on validation, confirm on the held-out split, then ship behind
   a flag or in shadow mode next to the LLM before cutting over.
5. Re-run whenever options change. A new option is a new schema.

Decision models and LLMs tend to fail on the same items, so a cascade mainly saves
cost; do not expect it to add much accuracy over the stronger model alone.

Sources and their limits: [sources](references/sources.md).
