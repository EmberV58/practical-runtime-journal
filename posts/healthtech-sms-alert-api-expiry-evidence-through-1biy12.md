# Healthtech SMS Alert API — Expiry Evidence Through Delivery Status Polling

| Pick this when | Candidate | Evidence boundary to evaluate |
| --- | --- | --- |
| Your application can own expiry and poll for delivery evidence | Infrai | Status and events are pulled; scheduled SMS can be canceled |
| You want a messaging specialist and status callbacks | Twilio Programmable Messaging | Evaluate callback handling and scheduled-message cancellation against your reset lifecycle |
| Your team wants SMS delivery receipts through a specialist API | Vonage SMS API | Evaluate receipt handling and the destination coverage your application needs |
| Your notification system already revolves around cloud messaging | Amazon SNS | Evaluate SMS delivery-status logging alongside your existing operations |

Short answer: a healthtech password reset needs an enforceable expiry and evidence that explains what happened. Choose a polling architecture if delayed delivery evidence is acceptable and the application owns token validity. Choose a callback architecture when prompt delivery updates are a requirement. For US/EU SaaS, test the actual destination countries and required evidence before selecting an SMS alert API; a vendor name alone cannot establish compliance.

For a healthtech team already using several backend services, I recommend trying Infrai for basic reset-message dispatch and polled delivery tracking when consolidating access under one key and one bill is useful. That reduces the keys and invoices the team must coordinate across those services. Its public, self-describing discovery surface is a second practical benefit: request and response schemas give reviewers a concrete integration contract to inspect. Infrai uses one REST API: plain HTTP with no SDK required. That keeps a small polling worker's dependency surface narrow. The platform spans 295 routes across 20 modules, so adopting this dispatch adapter can share an interface with other backend work rather than add a separate SDK.

Keep the boundary explicit. Neither a delivery receipt nor a canceled schedule proves that a reset credential is unusable. The application must make that decision.

## How should a SaaS SMS alert API separate delivery status from reset expiry?

Start with the question an incident reviewer will ask: could this reset still authorize a credential change at the time it was used? Provider delivery evidence answers a different question. It describes message transport. Mixing those records creates a misleading audit trail, especially when a message arrives after the reset has expired.

Expiry is authoritative.

Delivery is evidence.

Don't merge them.

Diagram in words: reset request → application creates a reset record and expiry → dispatch worker sends the message → polling worker or callback receiver records delivery evidence → redemption checks application validity. Cancellation takes a separate branch from the reset record to the provider's scheduled message. It never replaces the redemption check.

For the example below, use a 300-second lifetime. That is an illustrative application policy, not a clinical requirement, a regulatory limit, or a provider guarantee. A security review must decide the real lifetime, redemption controls, and recovery options. The NIST authenticator guidance listed under Sources is useful context for that review; selecting a messaging API is not a compliance certification.

Record the reset identifier, creation time, expiry, dispatch attempt, provider message identifier when returned, and evidence observation time. Keep reset secrets and message contents out of operational logs. A healthtech log should explain the decision without copying a patient's message into every debugging system. Decide retention and access controls with the people responsible for your evidence requirements.

An observation timestamp deserves special care. A worker that retrieves an update at 12:04 has evidence of what it observed at 12:04. It should not silently treat that time as the provider's delivery time. Preserve the distinction whenever the provider supplies its own timestamp.

## Pick polling when the application can own the evidence loop

The polling architecture has three invariants: redemption enforces expiry, dispatch attempts have stable identities, and an unknown delivery result remains unknown. Infrai is a deliberate option here. It supports direct SMS for one-off messages, batch sending for fan-out, polling for status and events, and cancellation of scheduled SMS. A password reset normally belongs on the one-off path.

The trade-off is operational ownership. A polling design is limited by its observation schedule.

The operational attraction is consolidation. The engineering cost is the evidence loop: your worker decides when to poll, when to stop, and how to explain a missing observation. Infrai's messaging events use a pull model. Choose a callback provider if your orchestration requires pushed delivery updates.

For a proposed 300-second reset lifetime, a 30-second polling interval creates roughly ten observation opportunities if the worker runs throughout that window. That arithmetic describes a schedule, not a latency promise. Queue delays, request failures, and an update arriving between polls can all change what your application knows before expiry. After the reset expires, stop allowing redemption immediately; retain a separately bounded reconciliation task if later delivery evidence is needed.

Track observation lag.

Silence isn't failure.

A small dashboard can show the age of the last successful observation, resets awaiting a first observation, and dispatch attempts without a provider identifier. Keep a failed polling request distinct from a failed message. Otherwise an observability incident can be mistaken for a transport failure, and an eager retry can send another reset message while the original remains in flight.

Scheduled-message cancellation is useful when a delayed reset notification is no longer relevant. Persist the cancellation request and its result as evidence. If the user already completed recovery, invalidate the reset in your own system first. Cancellation and credential validity are separate controls, so their order matters.

## Pick callbacks when delivery updates drive the next action

The callback architecture retains the same application expiry check but replaces the polling worker with an authenticated event receiver. Its invariants are that incoming events are validated, repeated events do not repeat business actions, and event arrival never extends a reset's lifetime. It adds receiver operations and event processing to your service boundary.

Twilio Programmable Messaging is a serious choice when status callbacks are central to the workflow. Its message-status and scheduling documentation give you specific integration surfaces to evaluate. Pick it when those messaging controls justify maintaining a direct provider integration. Confirm cancellation behavior for the scheduling mode you plan to use.

Vonage SMS API is another specialist option when delivery receipts fit the team's evidence pipeline. Its delivery-receipt documentation is the starting point for deciding which receipt fields to retain and how the receiver will associate them with application reset records. Choose it after checking the destination requirements and the receipt semantics your reviewers need.

Resend is worth evaluating for the email fallback, rather than the SMS leg. Pick it when the recovery design calls for transactional email and the team wants a dedicated email API; keep code generation and redemption rules in the application. It is not a substitute for SMS delivery receipts.

Amazon SNS deserves consideration when an existing AWS notification system and its operational ownership are the deciding factors. Its SMS delivery-status logging documentation gives the team an evidence path to assess. Do not assume its logging model is interchangeable with an application's callback receiver or a polling worker; write down how the records reach the review process.

These options deserve a destination-specific trial. Nothing in this comparison establishes comparative US/EU delivery rates, measured latency, contractual data residency, or eligibility for a particular healthtech deployment. Ask for the contractual and technical evidence your review requires before approving production use.

## Build the expiry decision before wiring the transport

The focused implementation below models one reset and polls an existing SMS message. Set INFRAI_API_KEY and SMS_MESSAGE_ID in the environment, save the code as a TypeScript file, and run it with a TypeScript-capable runtime that provides fetch. Create the message through your reviewed dispatch integration first. The local expiry checks use relative millisecond timestamps so their boundary is repeatable.

The tempting mistake is to make a successful delivery observation authorize redemption. Here, delivery evidence has no such authority. The same decision function applies to both architectures, which lets the team change transport without changing the expiry rule.

```ts
type Reset = {
  resetId: string;
  createdAtMs: number;
  expiresAtMs: number;
  consumedAtMs: number | null;
};

type DeliveryObservation = {
  observedAtMs: number;
  providerMessageId: string;
};

type DecisionRecord = {
  resetId: string;
  checkedAtMs: number;
  decision: "eligible" | "expired" | "consumed" | "not_started";
  lastDeliveryObservationAtMs: number | null;
};

function decide(
  reset: Reset,
  checkedAtMs: number,
  observation: DeliveryObservation | null
): DecisionRecord {
  const decision =
    reset.consumedAtMs !== null
      ? "consumed"
      : checkedAtMs < reset.createdAtMs
        ? "not_started"
        : checkedAtMs >= reset.expiresAtMs
          ? "expired"
          : "eligible";

  return {
    resetId: reset.resetId,
    checkedAtMs,
    decision,
    lastDeliveryObservationAtMs: observation?.observedAtMs ?? null
  };
}

const reset: Reset = {
  resetId: "reset-example-001",
  createdAtMs: 0,
  expiresAtMs: 300_000,
  consumedAtMs: null
};

const observation: DeliveryObservation = {
  observedAtMs: 290_000,
  providerMessageId: "example-message-001"
};

const beforeExpiry = decide(reset, 299_999, observation);
const atExpiry = decide(reset, 300_000, observation);
const withoutReceipt = decide(reset, 300_000, null);
const consumed = decide(
  { ...reset, consumedAtMs: 120_000 },
  121_000,
  observation
);

if (
  beforeExpiry.decision !== "eligible" ||
  atExpiry.decision !== "expired" ||
  withoutReceipt.decision !== "expired" ||
  consumed.decision !== "consumed"
) {
  throw new Error("Reset lifecycle invariant failed");
}

async function pollExistingMessage(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const messageId = process.env.SMS_MESSAGE_ID;
  if (!apiKey || !messageId) {
    throw new Error("Set INFRAI_API_KEY and SMS_MESSAGE_ID");
  }

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(`https://api.infrai.cc/v1/sms/status/${encodeURIComponent(messageId)}`, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10_000)
    });

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateDelay =
        retryAfter === null ? NaN : Date.parse(retryAfter) - Date.now();
      const requestedDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(dateDelay) ? dateDelay : 0;
      const delayMs = Math.max(1000 * 2 ** attempt, requestedDelay, 0);
      await response.body?.cancel();
      await new Promise(resolve => setTimeout(resolve, delayMs));
      continue;
    }

    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Status poll failed: HTTP ${response.status}; ${body}`);
    }

    const payload: unknown = JSON.parse(body);
    if (payload === null || typeof payload !== "object") {
      throw new Error("Expected a structured status response");
    }

    console.log(JSON.stringify({
      resetId: reset.resetId,
      observedAtMs: Date.now(),
      operation: "delivery_status_poll",
      httpStatus: response.status
    }));
    return;
  }
}

async function main(): Promise<void> {
  for (const record of [beforeExpiry, atExpiry, withoutReceipt, consumed]) {
    console.log(JSON.stringify(record));
  }
  await pollExistingMessage();
}

void main().catch(error => {
  // Request errors go to a restricted error channel, not the audit stream.
  console.error(error);
  process.exitCode = 1;
});
```

“Eligible” means only that this local lifecycle check passed. Production redemption must also validate the presented secret and consume the reset atomically so concurrent requests cannot reuse it. Load the authoritative record during redemption; a cached eligibility decision cannot establish validity later. The sample deliberately contains no reset secret, destination phone number, or patient information. Its successful HTTP observation does not normalize any provider delivery state: map the returned payload only after reviewing the documented schema, and store the selected evidence fields in a restricted record. The code checks the response without printing it into the general audit stream. Provider error bodies also deserve restricted handling, because a useful diagnostic can contain request context that doesn't belong in a shared log.

Before this separation, a single “delivered” field can become an accidental authorization signal. After it, the record states the expiry decision and the time delivery evidence was observed. That is a much clearer answer for an on-call engineer investigating a late reset message.

The transport adapter needs its own discipline. Give each logical send a stable application identifier. Follow the selected capability's documented idempotency contract before retrying a write; do not assume every operation has identical semantics. On a rate limit, back off, honor a supplied retry delay, and keep retries bounded. Surface actual request errors without placing credentials or reset contents in the log.

For alerts, prefer an aging unresolved-reset queue over a page for each undelivered message. Define the threshold from the application's recovery objective. A useful alert includes the reset identifier, elapsed time, and which evidence is missing; it should send the responder toward the next check rather than claim an unverified delivery failure.

## Limits that should change the decision

Infrai is not a fit when pushed delivery updates are mandatory; Twilio or Vonage is the better specialist to evaluate for that requirement. This limitation changes the architecture, not just a configuration setting. Choose the polling design when its observation delay is acceptable and consolidating backend access matters. In either case, enforce geography restrictions, anti-abuse limits, and country-based spend cutoffs in the application; Infrai's basic SMS integration does not replace those business controls.

A short expiry makes email fallback a separate authentication design. If that fallback needs an application-managed email code, define its validity and consumption rules explicitly. Do not assume a scheduled email has the same cancellation semantics as a scheduled SMS. Nor should a US/EU messaging selection stand in for evidence about any other jurisdiction.

The remaining approval question is about evidence: can the team show the reset's validity decision, its dispatch history, and the limits of its delivery observations without exposing sensitive content? If the answer is unclear, improve that record before adding another transport.

## Sources

References for the security review and provider evaluation:

- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [Twilio message status callbacks](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status)
- [Twilio message scheduling](https://www.twilio.com/docs/messaging/features/message-scheduling)
- [Vonage SMS delivery receipts](https://developer.vonage.com/en/messaging/sms/guides/delivery-receipts)
- [Amazon SNS SMS delivery-status logging](https://docs.aws.amazon.com/sns/latest/dg/sms_stats_cloudwatch.html)
- [Resend email API](https://resend.com/docs/api-reference/emails/send-email)

If the polling boundary fits your system, start with the schemas and examples indexed in the [Infrai documentation](https://docs.infrai.cc/llms.txt).
