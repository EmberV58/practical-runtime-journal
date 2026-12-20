# SaaS Error Tracking API: Implementing Backend Rollback Evidence With Optional Source Maps

A SaaS app needs a simple backend error tracking API that keeps incident evidence after rollback, even with source maps optional. A support incident can outlive the release that caused it.

Short answer: choose an error tracking intake that preserves the original release, request correlation, and feature state across rollback. For a SaaS application with a Node.js backend and React frontend, start with structured backend evidence. Treat browser source maps as an additional debugging capability. Verify regional storage and self-hosting requirements against the entire evidence path before choosing an implementation.

Keep evidence intact.

This note uses a fictional support case to make that requirement executable. The identifiers, timestamps, and acceptance rules below are illustrative design choices, not a reported customer incident or measured result. The goal is to reconstruct a failed reply after a deployment has been reversed. That gives a small API a concrete job, and gives the team a much better acceptance test than counting dashboard features.

## Step 1: What should a SaaS app error tracking API retain across backend rollbacks?

Before: a support ticket says that a reply failed, and an error group points at whatever release is currently running. After: the ticket's opaque reference leads to an event that still names the release and feature state that handled the failed operation.

Diagram in words: support case reference → request correlation ID → failure event → original release and feature decision → recovery attempt. The arrows represent joins in an investigation. They do not require one commercial platform.

OpenTelemetry's logs concepts describe a model for representing logs and relating them to other telemetry. Use that as the standards context for correlation. The application fields here are a deliberately small local schema; this is not an OpenTelemetry SDK example. A request correlation ID is also not automatically a distributed trace ID. Keep that distinction explicit when adding instrumentation later.

Start with a contract. Copy the three TypeScript blocks, in order, into one file and run it with your project's TypeScript runner. It uses no third-party imports.

```ts
type Evidence = Readonly<{
  eventId: string;
  caseRef: string;
  correlationId: string;
  occurredAt: string;
  observedAt: string;
  release: string;
  replyPath: "baseline" | "candidate";
  outcome: "failed" | "succeeded";
  failureCode?: string;
  region: "us" | "eu";
}>;

function validEvidence(event: Evidence): boolean {
  const ids = [event.eventId, event.caseRef,
    event.correlationId, event.release];
  return ids.every(value => value.trim().length > 0)
    && Number.isFinite(Date.parse(event.occurredAt))
    && Number.isFinite(Date.parse(event.observedAt))
    && (event.outcome !== "failed"
      || Boolean(event.failureCode?.trim()));
}

const failed: Evidence = Object.freeze({
  eventId: "event-41",
  caseRef: "case-opaque-17",
  correlationId: "request-901",
  occurredAt: "2026-10-06T10:00:00Z",
  observedAt: "2026-10-06T10:00:02Z",
  release: "reply-r42",
  replyPath: "candidate",
  outcome: "failed",
  failureCode: "REPLY_WRITE_REJECTED",
  region: "eu"
});

if (!validEvidence(failed)) {
  throw new Error("Missing incident evidence");
}
```

The judgment is narrow: can a failure identify its original execution context without consulting mutable deployment metadata? A populated current-release field cannot answer that question. Capture the release on the event itself. For feature state, record the decision actually used for this request, rather than looking up today's toggle configuration during an investigation. Fowler's feature-toggle article provides the background for separating a feature decision from deployment.

The tradeoff is evidence depth versus sensitive-data exposure. More context makes reconstruction easier, but copying a support conversation into telemetry creates a second place to manage sensitive content. This example uses an opaque case reference and a controlled failure code. Keep message bodies, access tokens, and customer email addresses out of this contract. An opaque reference still needs access controls and a retention policy; it is not a promise of anonymity.

## Step 2: Implement the replay fixture

Rollback changes future execution. It should not rewrite the release attached to an earlier event. The next block models that rule with two events: the failure under the candidate path, followed by a successful recovery under the baseline path.

```ts
const recovered: Evidence = Object.freeze({
  ...failed,
  eventId: "event-42",
  correlationId: "request-902",
  occurredAt: "2026-10-06T10:03:00Z",
  observedAt: "2026-10-06T10:03:01Z",
  release: "reply-r41",
  replyPath: "baseline",
  outcome: "succeeded",
  failureCode: undefined
});

const evidenceById = new Map<string, Evidence>();
function ingest(event: Evidence): void {
  if (!validEvidence(event)) {
    throw new Error("Invalid evidence");
  }
  if (!evidenceById.has(event.eventId)) {
    evidenceById.set(event.eventId, Object.freeze({ ...event }));
  }
}

ingest(failed);
ingest(failed);
ingest(recovered);

const timeline = [...evidenceById.values()]
  .filter(event => event.caseRef === failed.caseRef)
  .sort((a, b) =>
    Date.parse(a.occurredAt) - Date.parse(b.occurredAt));

if (timeline.length !== 2
    || timeline[0]?.release !== "reply-r42"
    || timeline[1]?.release !== "reply-r41") {
  throw new Error("Rollback reconstruction failed");
}
console.log(timeline);
```

This is an executable contract demonstration. The map lives in memory and loses its contents when the process exits. A deployed intake needs durable storage, authenticated ingestion, runtime validation of untrusted input, and an explicit delivery policy. TypeScript types do not validate incoming JSON.

The fixture has 2 attempts and 1 repeated delivery. Recovery occurs 180 seconds after failure in this invented timeline; that interval is test data, not a recovery target.

The duplicate insertion exercises one specific retry rule: re-delivery of the same event ID does not create another timeline entry. It doesn't prove reliable delivery. For a real sink, define when an acknowledgment means the event is durable, how failed sends are retried, and how conflicting payloads with the same ID are reported. Silent replacement would make incident evidence harder to trust.

Notice the two timestamps. This example orders by occurrence time and preserves observation time so a delayed arrival remains visible. It does not solve clock skew. If events from different hosts disagree, retain the raw timestamps and use request relationships to interpret the sequence instead of declaring that timestamp order proves causality.

A duplicate isn't a new failure.

That small distinction matters during a rollback: a late failure event can arrive after recovery. An arrival-based chart alone can make the recovery look unsuccessful. Preserve enough context to inspect what actually ran.

## Step 3: Test the preserved execution context

Now test the boundary that the support team depends on. Append this block to the same file. A successful run prints the timeline and exits without an assertion error.

```ts
function check(condition: boolean, message: string): void {
  if (!condition) throw new Error(message);
}

const original = timeline.find(event =>
  event.eventId === failed.eventId);
const recovery = timeline.find(event =>
  event.eventId === recovered.eventId);

check(original?.replyPath === "candidate",
  "Original feature decision was lost");
check(recovery?.replyPath === "baseline",
  "Recovery feature decision was lost");
check(original?.region === "eu"
  && recovery?.region === "eu",
  "Unexpected region in the fixture");
check(!validEvidence({ ...failed, release: "" }),
  "Missing releases must fail validation");
check(!validEvidence({ ...failed, failureCode: "" }),
  "Failures must carry a controlled code");
```

## Recovery drill: Restart the collector after rollback

Use the same fixture against a candidate implementation in staging, then restart its collector and storage client before querying the result. Re-deliver the first event. Roll the application back. The acceptance condition is that both attempts remain retrievable with their original metadata and that the repeated event appears once. Also check how the implementation reports failed ingestion; an apparently quiet error stream is ambiguous if delivery itself is failing.

| Drill action | Evidence required afterward |
| --- | --- |
| Restore the baseline release | The failed event still names the candidate release and feature decision. |
| Re-deliver the original event | One stored event for that ID, with conflicts reported rather than overwritten. |
| Restart the collector | A durable query still retrieves both attempts. |

The regional assertion checks fixture metadata only. It cannot prove where an implementation stores data. For either a managed API or a self-hosted intake, inspect ingestion, queues, primary storage, backups, and support access against the required US or EU boundary. Ask for evidence of those properties. A region string on a payload proves none of them.

Metrics and alerts need their own judgment. Track delivery failures separately from application failures. Use bounded dimensions such as release and outcome for aggregate signals; keep case references in the searchable evidence. Decide which changes deserve a page and which belong in a support investigation. An isolated failed reply and a sustained failure across many requests need different responses, and this two-event fixture establishes no defensible paging threshold.

For team workflow, assign ownership of the event schema and rehearse the lookup from a support case. Include old-client compatibility in deployment checks: a rollback may restore a producer that sends an earlier schema. Changes that make those events unreadable weaken the same recovery path the test is intended to protect.

## Will this still work without source maps or a large operations team?

Yes, for the reconstruction demonstrated here. A source map can help interpret transformed browser code, but the fixture joins a support case to backend attempts using explicit identifiers. It does not depend on a browser stack trace. When a browser-only failure becomes the investigation target, verify how release-specific artifacts are associated and retained. A backend timeline cannot explain every frontend exception. Keep that limitation in the acceptance criteria.

Self-hosting is a separate operational decision. It gives the team responsibility for the evidence path: storage recovery, retention, access control, ingestion capacity, and the health of the collector itself. A small interface does not remove that work. Evaluate it with a restart-and-recovery drill and a named owner before treating it as a simpler choice. Compare the total operational burden against a managed service's documented boundaries; a changing unit price is a poor foundation for a rollback safety decision.

The practical finish line is specific: after restoring the baseline release, support can still retrieve the failed attempt, identify the feature decision that handled it, and distinguish it from recovery. Make that demonstration part of selection and deployment review. Preserve the evidence before polishing the dashboard.

## References

The sources below provide the logs and feature-decision background. The event schema, fixture, and acceptance checks are proposed engineering practices illustrated in this note.

## Sources

- OpenTelemetry, Logs signal concepts: https://opentelemetry.io/docs/concepts/signals/logs/
- Martin Fowler, Feature Toggles: https://martinfowler.com/articles/feature-toggles.html
