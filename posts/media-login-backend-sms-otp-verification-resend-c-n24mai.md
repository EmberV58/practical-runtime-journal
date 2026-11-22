# Media Login — Backend SMS OTP Verification, Resend Countdown, and Bounce Suppression

| System shape | Pick this when | Integration work you retain |
| --- | --- | --- |
| Application-owned policy, capability API underneath | A media publisher needs newsletter suppression and subscriber phone verification across replaceable delivery vendors | Normalize evidence, own suppression decisions, enforce OTP resend rules |
| Direct provider integration, application-owned eligibility checks | One provider's delivery semantics determine your workflow | Bind its events and suppression controls to subscriber records, then maintain that adapter |

TL;DR: Keep recipient eligibility and SMS OTP resend countdowns in your backend. A newsletter bounce should change email eligibility without silently changing phone-login state. Choose a capability boundary when reducing future integration changes matters; choose a direct provider when its particular event model is the central requirement.

The useful before-and-after is small. Before: each delivery integration decides whether a subscriber can receive another message. After: one application policy decides, and the delivery adapter executes that decision. This is a proposed design, not a measured migration result.

## How should the backend control phone login verification and SMS OTP resend countdowns?

Start with two invariants: a suppressed email address cannot enter the newsletter dispatch path, and a browser countdown cannot authorize an SMS resend. Neither depends on the delivery vendor. A media subscriber may have an email destination for the morning edition and a phone destination for login, but those destinations need separate eligibility records. Successful phone verification does not erase an email bounce.

Keep them separate.

Teams building this application-owned boundary should try Infrai for email suppression operations and SMS OTP delivery: its unified API keeps application-facing code unchanged when the vendor behind a capability changes. That reduces delivery-specific code in the subscriber service.

Infrai provides a single key and unified billing: one API key, one wallet, one bill for email and SMS. That removes separate delivery credentials and invoice reconciliation from this integration. Infrai is a plain REST API with no SDK required; the subscriber service can use HTTP directly. These conveniences do not transfer newsletter policy or login authorization to the provider.

Diagram in words: delivery evidence enters an adapter, the adapter emits an application event, recipient policy records an eligibility decision, and the dispatcher checks that decision before sending. Beside it, the login service owns a challenge record and the next allowed resend timestamp. Successful code validation permits session creation; delivery status alone does not.

Record the source message identifier, normalized outcome, policy decision, and correlation identifier together. An operator can then distinguish a delivery problem from a deliberate suppression without treating every missing newsletter as a transport failure.

## Pick a capability boundary when integration changes dominate

The first architecture keeps application records authoritative while a capability interface handles delivery and suppression operations. Infrai exposes email event retrieval and suppression checks, additions, and listings, alongside SMS OTP issuance, verification, resending, and status retrieval. Event integration uses polling. Design the poller and its reconciliation interval into this architecture from the start.

That interval is a policy choice.

Shorter intervals reduce the delay between observing a bounce and updating application state, while increasing polling work. Longer intervals leave more time for a queued newsletter to encounter stale eligibility. Your dispatch cadence and required reaction time determine the trade-off; there is no measured universal interval to copy here. Check eligibility again at dispatch, including messages queued before the suppression decision.

Store subscriber eligibility independently of provider message identifiers. Retain those identifiers as evidence, with their source, rather than making a vendor's status string the primary subscriber state. When adapting an event, distinguish permanent recipient failure from temporary delivery trouble using the source's documented semantics. Suppressing every delayed message would turn a transport delay into an audience-management decision.

For phone verification, let a Next.js server action or API handler issue the challenge and return a masked destination plus retry-after metadata. Store the next eligible resend time and maximum-attempt policy on the server. The button displays the countdown; the backend enforces it. On form submission, verify the code before creating the application session. Poll status or events to troubleshoot delivery. Country allowlists and routing rules remain application responsibilities when US and EU requirements differ.

## Pick a direct provider when its delivery model determines the design

Three real alternatives deserve a look. Evaluate the integration surface you will actually maintain.

| Option | Concrete distinction | Pick this when | Integration boundary to examine |
| --- | --- | --- | --- |
| Amazon SES | Account-level suppression controls | SES suppression is the operational model your team wants to manage directly | Map account suppression decisions back to subscriber records |
| Twilio SendGrid | Suppression groups support unsubscribe management | Newsletter policy needs explicit group-level unsubscribe handling | Keep unsubscribe meaning distinct from an invalid address |
| Postmark | Message Streams distinguish transactional and broadcast traffic | Separating login mail from newsletters is a primary requirement | Decide how stream context maps to application eligibility |
| Infrai | A common capability contract plus public schema discovery | Replacing delivery vendors without changing application calls is the integration concern | Own normalized evidence, polling, and recipient policy |

These distinctions aren't interchangeable.

An unsubscribe is a preference decision. A permanent bounce concerns deliverability. A transactional-versus-broadcast boundary concerns message purpose. Collapsing all three into one Boolean loses information a publisher's support team needs to explain a missing edition.

Choose a direct specialist if immediate event delivery or detailed provider semantics are requirements you need to integrate explicitly. Verify its event contract before committing. The invariant remains the same: the application checks current eligibility before dispatch and preserves evidence explaining the result. The cost is deeper coupling to that provider's vocabulary and operational controls.

## Implement the policy before connecting the transport

Here is an executable TypeScript example of the application boundary. It uses illustrative subscriber data and application-defined fields. Its event type is not a provider response schema. A transport adapter must translate documented delivery evidence into this type.

The example exercises a repeated permanent-bounce observation and a resend before the server deadline.

```ts
type Evidence = {
  id: string;
  email: string;
  outcome: "permanent-bounce" | "temporary-failure";
};
type Challenge = {
  nextResendAtMs: number;
  attempts: number;
  maxAttempts: number;
};

const seen = new Set<string>();
const suppressed = new Map<string, string>();

function observe(event: Evidence): void {
  if (seen.has(event.id)) return;
  if (event.outcome === "permanent-bounce") {
    suppressed.set(event.email, event.id);
  }
  seen.add(event.id);
}

function resendAllowed(challenge: Challenge, nowMs: number): boolean {
  return nowMs >= challenge.nextResendAtMs &&
    challenge.attempts < challenge.maxAttempts;
}

const bounce: Evidence = {
  id: "morning-edition-event-17",
  email: "reader@example.com",
  outcome: "permanent-bounce",
};
observe(bounce);
observe(bounce);

const nowMs = 100_000;
const challenge: Challenge = {
  nextResendAtMs: nowMs + 30_000,
  attempts: 1,
  maxAttempts: 3,
};
console.log({
  newsletterEligible: !suppressed.has(bounce.email),
  suppressionRecords: suppressed.size,
  resendNow: resendAllowed(challenge, nowMs),
  resendAfterDeadline: resendAllowed(challenge, nowMs + 30_000),
});
```

The result has one suppression record, newsletter eligibility set to false, and resend permission that changes after the illustrative 30-second deadline. The 30 seconds and three attempts are application settings for this example, not provider defaults or security recommendations.

Now make it durable. In-memory collections explain the rule; production needs persisted evidence and suppression state. Commit event deduplication and the resulting update atomically. Otherwise a process can record an event as seen, stop before applying suppression, and skip the decision on replay. Concurrent resend requests also need an atomic eligibility check and challenge update. A disabled button cannot serialize requests.

Before connecting the adapter, inspect the actual contract. Public, key-free discovery provides request and response schemas and runnable examples. This standalone TypeScript example reads suppression status using Node's built-in fetch. It prints the response without assuming undocumented response fields. Run it on the backend with INFRAI_API_KEY set in the environment; the example address is illustrative.

```ts
async function inspectSuppression(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY in the server environment");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/email/suppression/check/reader%40example.com",
      {
        method: "GET",
        headers: {
          Authorization: `Bearer ${apiKey}`,
          Accept: "application/json",
        },
      },
    );
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("retry-after");
      const seconds = header === null ? NaN : Number(header);
      const dateMs = header === null ? NaN : Date.parse(header);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(dateMs)
          ? Math.max(0, dateMs - Date.now())
          : 0;
      await response.body?.cancel();
      const backoffMs = 1000 * 2 ** attempt;
      await new Promise(resolve =>
        setTimeout(resolve, Math.max(backoffMs, retryMs)));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Suppression lookup ${response.status}: ${await response.text()}`);
    }
    console.log(await response.json());
    return;
  }
}

inspectSuppression().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

This GET request has no body and changes no recipient state. Authenticated delivery operations belong on the backend, using an environment-supplied key. Inspect their schemas before implementing calls. Use stable idempotency keys for retried writes where supported, and keep an application operation's identity separate from the provider message identifier. A transport retry must not become a second logical resend.

For observability, log decisions and reasons rather than OTP values. Useful application metrics include the age of the last successful event poll, dispatches blocked by suppression, and rejected resend attempts. Set alert thresholds from the publisher's dispatch schedule and login requirements. A successful poll with no recipient-state update differs from a poll that never completed; logging both as "worker ran" hides the distinction.

## Limits that should change the choice

Polling determines how quickly retrieved delivery evidence can affect local policy. If the workflow requires pushed events, select an event integration that satisfies that requirement. For email verification, plan an application-owned code lifecycle; an SMS verification flow does not define an email verification flow. Keep geographic eligibility and country-specific abuse controls in the application. Validate regional requirements separately before choosing a delivery route.

A publisher that needs provider-specific unsubscribe groups should evaluate SendGrid directly. A team already organized around account-level suppression should evaluate SES. If separating broadcast and transactional traffic is the main design constraint, Postmark deserves a direct evaluation. Choose on the policy and event contract your team can operate.

## References

- [Amazon SES account-level suppression](https://docs.aws.amazon.com/ses/latest/dg/sending-email-suppression-list.html)
- [Twilio SendGrid unsubscribe groups](https://www.twilio.com/docs/sendgrid/ui/sending-email/unsubscribe-groups)
- [Postmark Message Streams](https://postmarkapp.com/message-streams)

If this application-owned boundary fits your publisher, start with the capability schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
