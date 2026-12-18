# Providers

Checked 18 December 2026. This category is weeks old and changes fast: confirm
model IDs, prices and limits on the linked page before writing code or quoting a
cost. Where this file and a vendor page disagree, the vendor page wins.

## Shared request shape

The three hosted APIs share one shape. A request sends one input (`state` or
`input`) and a map of named questions; the response has one answer per question.

| Type | Answer | Use for |
|---|---|---|
| `noul` | probability of yes, 0 to 1 | yes/no checks, gates, flags |
| `choice` | one option from `criteria`, with per-option probabilities | categories, routing |
| `score` | a level from an ordered rubric in `criteria` | priority, quality, severity |

Input tokens are billed and output is free, so several questions on the same
input cost little more than one. Ask them in one request.

None of the three has an abstain field. Add an `other` option, a separate scope
question, or a confidence threshold.

## Hosted APIs

| | Google Gemini Decisions | Perplexity Decider | TypeSafe Jev |
|---|---|---|---|
| Docs | [Decisions API](https://aistudio.google.com/docs/decisions-api) | [Decisions](https://docs.perplexity.ai/docs/decisions/decisions.md) | [Quickstart](https://docs.typesafe.ai/introduction/quickstart.md) |
| Endpoint | `POST https://generativelanguage.googleapis.com/v1beta/decisions` | `POST https://api.perplexity.ai/v1/decisions` | `POST https://api.typesafe.ai/v1/systemone` |
| SDK | `google-genai` / `@google/genai` ≥ 3.2, `client.decisions.create` | `perplexityai` / `@perplexity-ai/perplexity_ai`, `client.decisions.create` | `typesafe-sdk` / `@typesafe-ai/sdk`, `system_one` / `systemOne` |
| Models | `gemini-decision-2`, `gemini-decision-1` | `pplx-decider-v1.3` (27B), `pplx-decider-flash-v1.3` (4B) | `jev-1.16.0` (24-month support); `jev-latest` still points to 1.14.0 |
| Input price, per 1M tokens | $0.10 ([pricing](https://aistudio.google.com/docs/pricing)) | $0.02; Flash $0.01 | $0.042 (US-only endpoint 1.1×) |
| Inputs | text, image, audio, video, PDF | text, PNG/JPEG/WebP (up to 8 images) | text, PNG/JPEG |
| Context | 262,144 tokens | 256K | 64k (262k opt-in) |
| Options | 2–255; 1–1,000 questions a request | up to 255 choices, 10 score levels | not stated |
| Extras | `confidence` on every answer | `locate` spans, web grounding, Batch API (50k a file) | `box` image locations |
| Limits | Free 200 RPM, Tier 1 4,500 RPM ([rate limits](https://aistudio.google.com/docs/rate-limits)) | 10 requests/s per org | 429/529 with SDK retries; numbers not published |
| Data | Free tier may be used to improve products; paid tier is not | Zero Data Retention needs a written agreement | Not published |

Notes that change code:

- **Gemini:** option keys are sorted alphabetically and exact ties go to the first
  key, so name the fallback `other`, not `none_of_the_above`, which would win ties. Decision 1 outputs `noul` within 0.01–0.99; Decision 2 does
  not, so thresholds tuned on one do not carry over. Google's launch post reports
  150–250 ms end to end. Do not send personal data on the free tier.
- **Perplexity:** `confidence` for a choice is `(p_top − 1/n) / (1 − 1/n)`, not the
  top probability, so it is lower than `p_top`. Identical requests can differ in
  the second decimal place. The Batch API takes `pplx-decider-v1.3` (and the
  latest aliases), not Flash.
- **Jev:** a `noul` answer has no `confidence` field; threshold the probability.
  Pin `jev-1.16.0` rather than `jev-latest`.

Minimal request (Gemini REST, from its docs):

```json
{
  "model": "gemini-decision-2",
  "input": "The blue mug I ordered on Monday arrived cracked on Wednesday.",
  "questions": {
    "is_damaged": { "type": "noul", "instructions": "Did the item arrive damaged?" }
  }
}
```

### Which to pick

- Already on Firebase or Google Cloud, or the input is an image, audio or a PDF:
  **Gemini Decisions**, paid tier.
- Lowest price at volume: **Perplexity Decider**; try Flash for synchronous calls
  and move up if accuracy falls short. Bulk relabelling through a batch file needs
  `pplx-decider-v1.3`.
- A pinned model with a long support window, or a self-hosted twin of the same
  API: **Jev** (`jev-1.16.0`), or OpenJev for non-commercial use.

## Open weights

Self-host only when data must stay on your own infrastructure or volume is high
enough to keep a GPU busy. A hosted API at cents per million tokens is otherwise
cheaper than an idle GPU.

| Model | Licence | Runs on | Notes |
|---|---|---|---|
| [Laya](https://huggingface.co/convaiinnovations/laya) | Apache-2.0 | CPU or small GPU (ModernBERT-large, 421M) | `laya-serve` speaks the Jev API and returns `abstain` and `route` fields |
| [pplx-decider-flash-v1.3](https://huggingface.co/perplexity-ai/pplx-decider-flash-v1.3) | Apache-2.0 | CUDA GPU, about 8.5 GiB weights | Same model as the hosted Flash |
| [pplx-decider-v1.3](https://huggingface.co/perplexity-ai/pplx-decider-v1.3) | Apache-2.0 | CUDA GPU, about 49 GiB weights | |
| [Bespoke-Nimble-9B](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B) | Apache-2.0 | CUDA GPU with BF16 | LoRA on Qwen3.5-9B, 8,192-token limit, not temperature-calibrated |
| [OpenJev](https://huggingface.co/openjev/openjev) | **CC BY-NC 4.0, non-commercial** | one 80 GB H100 with FP8 in vLLM; GGUF Q4 on 24 GB | Jev-compatible API; a commercial app needs a licence from the authors |

## Fallback: option probabilities from a regular LLM

When no decision model is allowed, an LLM that returns logprobs can imitate one.
Give each option a single-token label, allow one output token, read the top
logprobs and renormalise over the labels.

- OpenAI Chat Completions: `logprobs: true`, `top_logprobs` up to 20
  ([reference](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create),
  [cookbook](https://developers.openai.com/cookbook/examples/using_logprobs)).
- Gemini on Vertex AI: `responseLogprobs` and `logprobs` in `generationConfig`
  ([reference](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/reference/rest/v1/GenerationConfig)).
- Claude: no logprobs; the OpenAI-compatible layer ignores the parameter
  ([docs](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk)).

Limits: only the top tokens come back, labels can split into several tokens, the
probabilities are not calibrated, and each question is its own call. This keeps
the LLM's price per input token, so it saves latency more than money.
