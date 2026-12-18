# Integration patterns

The code is TypeScript for a Node server, Firebase Function or Supabase Edge
Function. The shape carries over to Python unchanged. `decide()` is the only
provider-specific part; write it against the API chosen in
[providers](providers.md), and check field names in that provider's current docs.

## Schema as a contract

```ts
export type Option = { code: string; meaning: string };

export type DecisionSchema = {
  id: string;            // "ticket-triage"
  version: string;       // bump on any change to question or options
  question: string;      // one question, answered from the context alone
  kind: "yes_no" | "choice" | "score";
  options: Option[];     // mutually exclusive; include a none/unsure option
};

export const ticketTriage: DecisionSchema = {
  id: "ticket-triage",
  version: "3",
  question: "Which team should handle this support message?",
  kind: "choice",
  options: [
    { code: "billing", meaning: "payments, refunds, subscriptions, invoices" },
    { code: "bug", meaning: "the app crashes, freezes or shows wrong data" },
    { code: "account", meaning: "sign-in, password, deleting or moving an account" },
    { code: "other", meaning: "anything else, or not enough information to tell" },
  ],
};
```

Rules that keep accuracy and calibration up:

- One question per schema. Two questions are two calls or a combined option set.
- Options must not overlap; put the boundary into `meaning`.
- Keep `meaning` short and concrete. Do not paste the whole policy into it.
- Give the model the same context a human labeller needs, and nothing else.
- Treat option order as noise: shuffle it in evaluation, keep it fixed in production.

## Server function with thresholds and fallback

```ts
type Decision = {
  code: string;
  probs: Record<string, number>;
  source: "decision-model" | "llm" | "default";
};

const ACCEPT = 0.85;          // tune on the validation split
const DEFER = 0.5;            // between DEFER and ACCEPT: ask the LLM
const SAFE_DEFAULT = "other"; // for a gate: the restrictive outcome
const TIMEOUT_MS = 800;

export async function triage(text: string): Promise<Decision> {
  const schema = ticketTriage;
  let probs: Record<string, number> = {};
  try {
    probs = await decide(schema, text, AbortSignal.timeout(TIMEOUT_MS));
  } catch {
    // Provider down or slow: fall through to the LLM.
  }

  const entries = Object.entries(probs).sort((a, b) => b[1] - a[1]);
  const [code, p] = entries[0] ?? [SAFE_DEFAULT, 0];
  // A confident answer is final, "other" included: that is where the savings come from.
  if (p >= ACCEPT) return log(schema, text, { code, probs, source: "decision-model" });
  if (p >= DEFER || entries.length === 0) return log(schema, text, await safeLlm(schema, text, probs));
  return log(schema, text, { code: SAFE_DEFAULT, probs, source: "default" });
}

async function safeLlm(schema: DecisionSchema, text: string, probs: Record<string, number>): Promise<Decision> {
  try {
    return await llmFallback(schema, text, probs);
  } catch {
    return { code: SAFE_DEFAULT, probs, source: "default" }; // never throw past a gate
  }
}

// log() writes the record described under Logging and returns the decision.
```

If a confident `other` should go to a person rather than stop there, route it to
the review queue explicitly; do not pay for an LLM call on it.

`decide()` returns `{ [code]: probability }` normalised over the schema's options.
A sketch for the Gemini Decisions REST endpoint, with fields as its docs show them
in December 2026 (check the `criteria` and answer fields against the current page, and send
several questions in one request when the same input has several):

```ts
// Handles "choice" and "yes_no". A "score" question sends criteria as an ordered
// array of levels; add it from the provider's docs before using it.
async function decide(schema: DecisionSchema, text: string, signal: AbortSignal): Promise<Record<string, number>> {
  if (schema.kind === "score") throw new Error("score not implemented in this sketch");
  const question =
    schema.kind === "yes_no"
      ? { type: "noul", instructions: schema.question }
      : {
          type: "choice",
          instructions: schema.question,
          criteria: Object.fromEntries(schema.options.map((o) => [o.code, o.meaning])),
        };
  const res = await fetch("https://generativelanguage.googleapis.com/v1beta/decisions", {
    method: "POST",
    signal,
    headers: { "content-type": "application/json", "x-goog-api-key": process.env.GEMINI_API_KEY! },
    body: JSON.stringify({
      model: "gemini-decision-2",
      input: text,
      questions: { [schema.id]: question },
    }),
  });
  if (!res.ok) throw new Error(`decisions ${res.status}`);
  const answer = (await res.json())?.answers?.[schema.id];
  // yes_no schemas use the option codes "yes" and "no".
  const probs =
    schema.kind === "yes_no" && typeof answer?.noul === "number"
      ? { yes: answer.noul, no: 1 - answer.noul }
      : answer?.probabilities;
  // Anything unexpected throws here, inside the caller's try, and goes to the fallback.
  if (!probs || Object.keys(probs).length === 0) throw new Error("no probabilities in answer");
  return probs;
}
```
`llmFallback()` asks the existing LLM for one of the same codes with structured
output, and returns `SAFE_DEFAULT` if the answer is not a valid code (for a yes/no gate, set it to the restrictive code, such as `no`).

For a **gate** (moderation, permissions, spending), the safe default is the
restrictive outcome: block, queue for review, or ask the user. Never let a
timeout or an exception approve the action.

## Cascade for LLM-as-a-judge and bulk labelling

1. Run the decision model on every item.
2. Keep verdicts at or above the accept threshold.
3. Send the rest to the LLM judge, or to a human for high-stakes items.
4. Report the deferred share and the cost per 1,000 items along with accuracy.

The deferred share sets the cost. If the LLM handles more than about half of the
items, the cascade is not saving much; revisit the schema or drop the decision model.

## Logging

Store with every decision: schema `id` and `version`, a hash of the input (not
the raw text if it is personal data), the full probability map, the chosen code,
its `source`, and the latency. This is what lets you retune thresholds from
production traffic and spot drift when the option mix changes.

## Rolling it out

- **Shadow mode:** call both, act on the LLM, log both. Compare agreement and the
  cases where they disagree.
- **Flag:** switch per schema with a remote config flag, so a bad schema can go
  back to the LLM without a release.
- **Mobile apps:** the app calls your backend endpoint; it never holds the
  decision model key, and it never decides the gate outcome on the device.
