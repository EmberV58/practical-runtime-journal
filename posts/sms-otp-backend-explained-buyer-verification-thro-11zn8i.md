# SMS OTP Backend Explained — Buyer Verification Through Audit Log Evidence

Short answer: for marketplace buyer verification, place SMS OTP checks, throttling, audit logs, and recovery codes behind one authentication boundary. Track delivery separately. For a developer tools team handling bounces and suppressing invalid recipients, that separation keeps a delivery failure from silently becoming an authentication decision. Choose the integration by how much event mapping and operational ownership it requires.

A NestJS two-factor authentication backend can expose this boundary through a controller and an injected service. The useful example starts inside that service: which state changes are allowed, which evidence reaches the audit log, and which failures should stop another send? SMS OTP can be a possession factor alongside a separate factor. A phone check alone does not establish two-factor authentication or prove a buyer's real-world identity.

## What does a delivery event actually prove?

Before: a single field called `verified` tries to explain everything. A failed send resets it. A successful delivery sets it. Support cannot tell whether the buyer ever entered a code.

After: three separate records describe delivery, challenge verification, and recovery. Diagram in words: buyer request → send admission check → delivery adapter → normalized receipt; buyer response → challenge verifier → authentication decision. Both paths produce audit events, with a correlation identifier connecting them. A receipt never jumps across to mark a challenge accepted.

Keep these paths separate.

For example, consider a developer tools marketplace that sends a purchase verification code by SMS and a receipt by email. A permanent email recipient failure can suppress future email sends to that address; it should not revoke a completed SMS challenge. Conversely, an accepted SMS send does not establish that the buyer controlled the phone. Treating both events as a generic success creates a misleading dashboard and an awkward support investigation. These are illustrative design cases, not measured incidents.

Email and SMS also need different normalization rules. RFC 3463 defines email enhanced status classes: 4 indicates a persistent transient failure, while 5 indicates a permanent failure. The full code matters. For example, 5.1.1 means a bad destination mailbox address. A permanent policy rejection does not, by itself, establish that the recipient address is invalid. SMS delivery receipts require their own documented adapter mapping; applying email status semantics to them would manufacture evidence.

The operational consequence is precise: suppress a recipient only when the available evidence supports that scope. Keep the channel, destination reference, reason, and event time. A timeout belongs in a retry policy. It is not evidence that a buyer supplied an invalid phone number.

## Make the observable contract small

Integration effort grows with every event shape the application must understand. Ask a prospective integration to demonstrate four things using sample events: how it distinguishes an invalid recipient from a temporary failure, how it identifies duplicate receipts, how it correlates a send with a challenge, and what happens when receipts arrive out of order. The adapter should preserve evidence it cannot classify rather than invent a permanent outcome.

Here is a copyable TypeScript policy example for the service behind a NestJS controller. It deliberately operates on normalized evidence. It neither sends messages nor verifies a submitted secret. Its purpose is to make the suppression rule and its audit output testable without a delivery account.

```ts
type Receipt = {
  eventId: string;
  challengeId: string;
  destinationRef: string;
  channel: "email" | "sms";
  observedAt: string;
  outcome: "delivered" | "temporary_failure" | "invalid_recipient";
};

type Suppression = {
  destinationRef: string;
  channel: Receipt["channel"];
  reason: "invalid_recipient";
  evidenceEventId: string;
};

type AuditEvent = {
  action: "delivery_observed";
  challengeId: string;
  eventId: string;
  channel: Receipt["channel"];
  outcome: Receipt["outcome"];
  observedAt: string;
};

function planReceipt(receipt: Receipt): {
  audit: AuditEvent;
  suppression: Suppression | null;
} {
  return {
    audit: {
      action: "delivery_observed",
      challengeId: receipt.challengeId,
      eventId: receipt.eventId,
      channel: receipt.channel,
      outcome: receipt.outcome,
      observedAt: receipt.observedAt,
    },
    suppression: receipt.outcome === "invalid_recipient"
      ? {
          destinationRef: receipt.destinationRef,
          channel: receipt.channel,
          reason: "invalid_recipient",
          evidenceEventId: receipt.eventId,
        }
      : null,
  };
}

const decision = planReceipt({
  eventId: "receipt-demo-17",
  challengeId: "buyer-check-demo-42",
  destinationRef: "destination-demo-8",
  channel: "email",
  observedAt: "2026-11-16T08:00:00Z",
  outcome: "invalid_recipient",
});

if (decision.suppression?.channel !== "email") {
  throw new Error("Expected email recipient suppression");
}
```

Notice the missing authentication state. That is the point! The delivery handler has no authority to accept a challenge. A late delivery success also produces no instruction to remove an existing suppression. Restoring a destination needs a separate, authorized policy with fresh evidence.

The surrounding receipt handler still has work to do. Authenticate incoming events according to the integration's contract, validate their shape at runtime, and scope event IDs to the source. TypeScript types do not validate network input. Persist the receipt deduplication key, suppression change, and durable audit intent atomically; an outbox can carry that intent to a separate log system. Otherwise a crash between saving suppression and recording evidence leaves an unexplained block. The pure function above proposes a change; storage supplies concurrency control.

## How should a two-factor authentication backend audit SMS OTP verification?

Apply send throttling before requesting delivery, and apply verification throttling when checking a submitted OTP. These controls cover different abuse paths. A repeated-send policy doesn't stop repeated guesses against one active challenge. In a multi-instance deployment, enforce the relevant counters and state transitions through shared storage with atomic operations; a process-local counter cannot enforce a system-wide limit.

NIST SP 800-63B-4 requires rate limiting for short authentication secrets, restricts use of the public telephone network for out-of-band authentication, and requires an accepted out-of-band secret to be usable only once. Build the verifier around those constraints. Generate secrets with a cryptographically secure generator, enforce expiration, and make acceptance conditional on an atomic transition from pending to consumed. Decide explicitly whether issuing another code supersedes an earlier challenge. Two simultaneously accepted challenges should never be an accidental consequence of two workers racing.

For recovery codes, use independently generated secrets, store verification representations rather than plaintext codes, and consume a code atomically on successful use. Low-entropy secrets need protection against offline guessing too; a plain fast hash is not a complete storage design. Give recovery its own authentication path and record successful use without recording the code.

Log decisions, not secrets.

An audit record should connect the challenge reference, action, outcome, and reason. Exclude submitted OTPs, recovery codes, message bodies, and raw destinations from routine logs. Opaque destination references still need access controls and a retention policy because they can be joined back to account data. OWASP's logging guidance explains both the value of security event trails and the sensitive data that should be excluded.

For metrics, count send denials, verification failures, recovery uses, and suppressions by channel and bounded reason categories. Keep buyer identifiers out of metric labels. Use a challenge reference in restricted logs for investigation. Alert on an unexpected rise in invalid-recipient decisions or a widening gap between sends and verification completions; select thresholds from observed traffic instead of treating an invented percentage as a universal rule.

## Does this add too much integration work?

It adds an adapter and a persistence contract. The trade-off is less application coupling but more mapping and storage work. This approach has limitations: it cannot classify delivery evidence that the upstream integration never supplies. For a team with one verification flow, a dedicated normalization layer may be overkill. In return, the application learns one small set of delivery outcomes, and support can explain why a destination stopped receiving messages. Compare integrations by the work left behind: receipt authentication, normalization, deduplication, shared throttling, recovery handling, and evidence retention. A convenient send method covers only part of that list.

Start with the narrowest supported mapping. If an adapter cannot distinguish an invalid destination from a policy failure, keep the event unclassified and investigate it. Broad suppression is easy to implement and expensive to explain.

## Can suppression lock out a legitimate buyer?

Yes. That is why channel scope and recovery deserve explicit policies. A suppressed email destination should not automatically suppress an unrelated phone destination. Let the buyer use an already established recovery method, or follow a separately reviewed recovery process. Do not clear suppression merely because someone requests another code.

Before deployment, exercise duplicate receipts, a temporary failure followed by delivery, a late receipt after challenge expiration, and two concurrent submissions of the same secret. Check observable outcomes: one challenge acceptance, no suppression from transient evidence, and an audit trail that survives a worker restart. Roll out receipt mapping changes with reviewed fixtures, since a classification change can affect every destination that receives the newly mapped outcome. The practical goal is a verification flow whose decisions can be explained without exposing the secrets that made them possible.

## References

The authentication constraints come from NIST's digital identity guidance. Email status semantics come from the IETF specifications. Logging recommendations follow OWASP's guidance. The receipt policy and example identifiers above are illustrative application design choices.

## Further reading

- NIST SP 800-63B-4, Authentication and Authenticator Management: https://pages.nist.gov/800-63-4/sp800-63b.html
- RFC 3463, Enhanced Mail System Status Codes: https://www.rfc-editor.org/rfc/rfc3463.html
- RFC 3464, An Extensible Message Format for Delivery Status Notifications: https://www.rfc-editor.org/rfc/rfc3464.html
- OWASP Logging Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
