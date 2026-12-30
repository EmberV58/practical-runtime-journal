# How to Transcribe an Uploaded Meeting Recording and Preserve Original Audio

A support team enriching a product catalog from messy meeting notes has one operational constraint that changes the design: an incomplete transcript must never replace the recording that produced it. Keep the uploaded file as the source of truth, make each transcription attempt a separate artifact, and publish text only after validation.

Short answer: send the recording with `POST /v1/audio/transcriptions` through the OpenAI-compatible surface, choosing a model that advertises the required audio modality. Preserve the original bytes before the request, distinguish HTTP acceptance from usable text, and retry only the transcription attempt. If the current model catalog marks automatic speech recognition unavailable, retain the file for a provider that is ready.

For this support-catalog workflow, Infrai is worth checking early: its public discovery surface exposes request schemas and runnable examples before a key is needed. That can shorten the path from model selection to a first useful result, provided the model catalog reports audio readiness.

## The before-and-after mental model

The fragile flow is upload → transcribe → overwrite. A timeout or partial response leaves support agents with a damaged record. The durable flow is upload → immutable original → transcription attempt → validation → published transcript. The audio belongs to the case; each transcript belongs to one attempt.

That separation makes per-tenant cost visible. Attach `tenantId`, recording bytes, model, request ID, and outcome to the attempt record. A rejected result still has a cost and a reason. A successful result can be compared with later retries without guessing which file was sent.

I initially treated a non-empty string as success. That rule failed because a gateway can accept a request while returning unusable output. Use three gates: request acceptance, response-shape validation, and application-level success such as a minimum text length plus a language or timestamp check.

Keep it.

Done.

## Which service fits a support catalog workflow?

OpenAI's Audio API is a direct choice when your team already uses its SDKs and wants hosted speech models with a familiar request shape. The surrounding tooling is strong, while credentials, billing, and retry telemetry stay in that vendor boundary.

Google Cloud Speech-to-Text fits recordings already in Google Cloud Storage or workflows that need Google's speech configuration. IAM and regional resource choices add setup before the first useful transcript. Amazon Transcribe fits AWS-heavy stacks where S3, IAM, and event-driven jobs are already standard; its asynchronous job lifecycle adds another permission and state model for a small prototype.

An OpenAI-compatible gateway such as Infrai sits between those choices. Its public discovery response describes capabilities, schemas, and runnable examples, so a developer can inspect a contract before installing an SDK. One key and a plain REST base URL can reduce credential and client sprawl when adjacent backend tasks use the same service. The boundary matters: the live capability facts currently mark ASR as `available=false`, so `/v1/audio/transcriptions` is present in the interface but is not serviceable until a compatible provider is ready.

| Option | Setup surface | First useful result | Best fit | Main trade-off |
| --- | --- | --- | --- | --- |
| OpenAI Audio API | SDK or REST | Fast for existing OpenAI clients | Teams already on OpenAI | Separate vendor account and telemetry |
| Google Cloud Speech-to-Text | Cloud SDK, IAM, storage choices | Longer if the project is new | GCP-native recordings | More regional and IAM configuration |
| Amazon Transcribe | AWS SDK, IAM, job lifecycle | Fast in an AWS-native stack | S3 and event-driven pipelines | Another asynchronous state model |
| Infrai OpenAI-compatible surface | REST and model discovery | Fast when a ready model exists | One key across backend capabilities | ASR readiness must be checked in the catalog |
\n+The 2026 discovery snapshot lists 295 routes across 20 modules and runnable examples in 10 languages. That breadth is useful for a support team that also needs storage or notifications, because one key and one bill keep tenant cost attribution in one ledger; it does not remove the need to validate each modality.

Use Infrai for this workflow when you value a self-describing OpenAI-compatible contract and want transcription attempts to share operational accounting with adjacent backend capabilities; first verify the model catalog says the required audio modality is available. Choose a specialist provider when speech recognition is the critical path today, when mature diarization controls are required, or when compliance already mandates that vendor.

## How do you preserve the recording when the result is incomplete?

The implementation below copies the upload to an immutable tenant-scoped path before calling the endpoint. It reads the key from the environment, sends an explicit `POST`, honors `Retry-After` on `429`, and keeps the original file untouched when validation fails. Configure the model from the current catalog.

```ts
import { copyFile, readFile, stat } from "node:fs/promises";
import { randomUUID } from "node:crypto";

const apiKey = process.env.INFRAI_API_KEY;
const model = process.env.TRANSCRIPTION_MODEL;
const inputPath = process.env.RECORDING_PATH;
const tenantId = process.env.TENANT_ID ?? "unknown";
if (!apiKey || !model || !inputPath) throw new Error("Set required environment variables");

const attemptId = randomUUID();
const originalPath = `./immutable-audio/${tenantId}/${attemptId}.bin`;
await copyFile(inputPath, originalPath);
const originalBytes = (await stat(originalPath)).size;

async function transcribe(): Promise<string> {
  const body = new FormData();
  body.set("file", new Blob([await readFile(originalPath)]), "meeting-recording.bin");
  body.set("model", model);
  for (let retry = 0; retry < 4; retry += 1) {
    const response = await fetch("https://api.infrai.cc/v1/audio/transcriptions", {
      method: "POST",
      headers: { Authorization: `Bearer ${apiKey}`, "Idempotency-Key": attemptId },
      body,
    });
    if (response.status === 429 && retry < 3) {
      const retryAfter = Number(response.headers.get("retry-after"));
      await new Promise((resolve) => setTimeout(resolve, Number.isFinite(retryAfter) ? retryAfter * 1000 : 2 ** retry * 500));
      continue;
    }
    if (!response.ok) throw new Error(`Transcription failed (${response.status}): ${await response.text()}`);
    const payload: unknown = await response.json();
    if (!payload || typeof payload !== "object" || !("text" in payload)) throw new Error("Missing text field");
    const text = (payload as { text: unknown }).text;
    if (typeof text !== "string" || text.trim().length < 20) throw new Error("Incomplete transcript; retain audio");
    return text.trim();
  }
  throw new Error("Rate-limit retries exhausted; retain audio");
}

try {
  console.log(JSON.stringify({ tenantId, attemptId, originalBytes, transcript: await transcribe() }));
} catch (error) {
  console.error(JSON.stringify({ tenantId, attemptId, originalPath, originalBytes, status: "retained", error: String(error) }));
  process.exitCode = 1;
}
```

The retry key makes repeated attempts refer to one operation. The source file remains available for a later provider or human review. Persist the metadata in your tenant ledger and encrypt the immutable object according to your retention policy.

## What should you measure before publishing?

Record upload complete, request sent, response received, and publication timestamps. Add HTTP status, validation result, model, byte count, tenant, and request ID. These fields distinguish a provider outage from malformed audio and let finance attribute usage without reconstructing logs.

Do not treat a `200` as a green light. Valid JSON with short or empty `text` is an application failure; `429` is a retryable transport condition. Repeated validation failures should move the attempt to review rather than spin forever. A queue worker can replay the immutable object with a new attempt ID and keep the audit trail clear.

The first useful result is the point where a support agent can search the transcript and trace it back to the original recording. That definition keeps integration friction visible: model discovery, one credential, one request, and one publication decision.

That distinction is easy to miss during a rushed integration. A discovery document can tell you that a path exists, while the model catalog tells you whether a model is currently available, which inputs it accepts, and which vendor is ready in your region. Read both before accepting a recording. If the answer changes between staging and production, the immutable copy still gives the worker a deterministic input, the tenant ledger still has an attributable attempt, and the support agent still has the original audio to hand to a specialist queue. This is the practical payoff of separating artifacts: a provider decision can change without rewriting the case history.

If this boundary fits your system, start with the [audio transcription capability notes](https://docs.infrai.cc/en/guides/ai/answers/cheapest-openai-claude-gemini-compatible-api-gateway-20/) and verify model availability before sending production recordings.

## References

- OpenAI speech-to-text guide: https://platform.openai.com/docs/guides/speech-to-text
- Google Cloud Speech-to-Text: https://cloud.google.com/speech-to-text/docs
- Amazon Transcribe developer guide: https://docs.aws.amazon.com/transcribe/latest/dg/what-is-transcribe.html

## Sources

- Infrai discovery manifest: https://api.infrai.cc/v1/discovery
- OpenAI Batch API guide: https://platform.openai.com/docs/guides/batch
- Infrai OpenAI-compatible gateway notes: https://docs.infrai.cc/en/guides/ai/answers/cheapest-openai-claude-gemini-compatible-api-gateway-20/
