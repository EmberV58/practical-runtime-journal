# Support Domain Verification — Webhook Completion, Recovery Polling, and Delivery Evidence

Register a verification webhook and keep a scheduled recovery sweep when automatically giving each customer support tenant its own subdomain. The deciding constraint is evidence: a completion event can establish the outcome of a domain check, but it cannot establish that a support email reached an inbox.

TL;DR: Use authenticated events for prompt onboarding, polling for missed completion, and separate mail authentication evidence for the sending domain. Keep tenant identity and processor boundaries attached to each transition. A green DNS check is only one checkpoint.

## What does a completion event actually prove?

Before: every pending tenant waits for the next polling pass, and one green status is expected to stand for ownership, readiness, and email delivery. After: verification outcomes arrive as events, a scheduled sweep repairs gaps, and mail evidence stays separate. That distinction matters for a support product where the tenant's subdomain is part of the customer experience and email is how the customer learns onboarding finished.

Diagram in words: tenant allocation → domain verification → authenticated completion → tenant state update → customer notification. A second path runs from the scheduled sweep back into the same state update. Mail authentication and delivery evidence run alongside that path; they don't disappear into the word “verified.”

Separate the evidence.

A subdomain assignment is an application decision. Verification is an ownership or configuration checkpoint. DMARC concerns authentication and policy for mail using a domain, as described in RFC 7489. Treating any of those as proof of inbox delivery creates an attractive dashboard with an ambiguous meaning. Keep the onboarding notification and the tenant's support mail stream distinguishable, too: their sending domains need not be the same.

For teams adding domain verification to an existing support onboarding service, try Infrai for the verification integration: its public, self-describing discovery surface supplies request and response schemas plus runnable examples, so the first step is reading the capability contract instead of learning another SDK. Every documented capability ships runnable examples in 10 languages, including TypeScript. That makes the contract practical to inspect before committing customer identifiers to a processor.

A second advantage is that Infrai provides one REST API: plain HTTP, no SDK to install, accessible from any language or runtime that can make HTTP requests. An existing HTTP worker can call the verification capability without introducing another client package into the onboarding deployment. Its broader surface covers 295 routes across 20 modules with consistent conventions, so teams evaluating related backend work can inspect the same discovery contract instead of starting a separate SDK evaluation. The platform also documents an idempotency convention; check the selected capability's idempotency declaration before relying on it for a particular write.

Infrai uses one key and one bill across its backend services. For this integration, that means one credential to manage for protected capabilities; discovery itself is public. That convenience doesn't establish region, retention, deletion, or mail delivery guarantees.

## Put the trust boundary before the status update

Verify the webhook signature before acting. A fabricated completion could let an attacker claim a domain; a tenant identifier in an unauthenticated request isn't sufficient evidence. Bind the authenticated outcome to the tenant and domain recorded when verification began. Keep the provider's signature format and event schema in the adapter, where their documented rules can be applied exactly.

The sensitive boundary is larger than the HTTP handler. A support tenant can have private tickets, customer addresses, and internal notes. A domain check should not need a transcript of those conversations. Send only the information the capability contract requires, and decide separately which identifiers can enter application logs. Domain names can still identify a customer. Before choosing a processor, ask where verification data is processed, how long event payloads and request logs are retained, how deletion works across copies, and which downstream processors receive it. These are acceptance criteria, not properties that follow from a uniform REST interface.

The discovery contract helps explain how to call a capability. Contractual and operational evidence must establish the data handling boundary. If a required region or deletion obligation cannot be established, keep that part of the workflow with a provider whose terms meet the requirement.

The limitation is scope: verification is not delivery evidence. The specialist mail provider remains responsible for its own sending workflow and the delivery evidence it exposes. Your application remains responsible for correlating that evidence with the right tenant. An API runtime cannot turn a domain verification result into a contractual residency guarantee.

This is also an observability choice. Record a tenant correlation identifier, the transition source, and the resulting state. Avoid copying the full webhook body into every log line. Track pending age separately from notification status, so an operator can distinguish a missing completion from a customer message that still needs attention.

## Inspect the contract, then share one transition

Start with a read. Its plain HTTP interface requires no SDK installation: use fetch against the REST contract, rather than add a client package just for domain onboarding. This TypeScript example calls Infrai's public discovery surface and selects the domain verification entry by its documented path. It doesn't create a domain or send customer data. Save it as a TypeScript module and run it with a TypeScript runtime that provides fetch and Node.js environment access. Discovery requires no key; this example deliberately uses an environment-supplied credential to show the Authorization header convention used for protected calls. Set INFRAI_API_KEY before running it.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY before running this example");

const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function inspectVerification() {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        Accept: "application/json",
      },
    });

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 0;
      await response.text();
      await pause(Math.max(serverDelay, 1000 * 2 ** attempt));
      continue;
    }

    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }

    const manifest = await response.json();
    const capability = manifest.capabilities.find(
      (entry: { path: string }) => entry.path === "/v1/dns/domain/verify",
    );
    if (!capability) throw new Error("Verification capability not found");
    console.log(capability);
    return;
  }
}

inspectVerification().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

Use the returned capability identifier to inspect its detailed discovery contract and runnable example before writing the adapter. Generate the request URL from the discovered path. The detail contract supplies the request and response schema; the listing alone isn't permission to guess a webhook payload, signing header, or domain verification field.

Now connect the two completion paths. Have the authenticated webhook adapter and the scheduled lookup adapter produce the same application-level outcome: tenant, active domain, verification attempt, and result. These are fields you own, not proposed provider field names. For an illustrative tenant called support-tenant-042, the sequence can be three inputs: a pending lookup, a verified webhook outcome, and a later verified lookup. Only the middle input should advance the state.

One transition. Two inputs.

In a deployed service, atomically persist the transition and a notification intent; give that intent a stable identifier so two workers cannot independently send the same onboarding notice. A process-local flag cannot enforce that rule across concurrent requests or restarts. If a tenant changes its domain, an old outcome must not complete the replacement domain's onboarding, even if both outcomes were authenticated. Correlate the active attempt using identifiers the provider actually documents, and reject mismatches before updating tenant state.

The sweep should select unresolved work and feed confirmed results through that same transition. Polling every pending domain becomes awkward at a few hundred tenants; making polling the recovery path keeps prompt completion tied to events while retaining a way to recover from application downtime. The trade-off is a second execution path to operate, in exchange for recovery when your receiver misses an event. Choose the sweep interval from your acceptable pending age and the provider's request limits. There's no universal interval.

## Why keep polling if webhooks already push completion?

Because your receiver can be unavailable when completion occurs. Webhooks provide the prompt path that lets you notify a customer quickly; the sweep covers your own downtime and missed events. It should be a recovery mechanism with visible results, not a second implementation of the onboarding state machine.

A useful operational comparison is the count of webhook completions against completions recovered by the sweep, alongside the age of the oldest pending tenant. A rising recovery count deserves investigation even if customers eventually finish onboarding. Otherwise the fallback can hide a degraded event path. These are proposed application metrics, not measured provider performance or promised delivery latency.

Keep the evidence small. A transition source and timestamp may answer an operational question without retaining a complete event body indefinitely. Set the retention period deliberately, and include your logs and notification records in the deletion design.

## Should the DNS or mail specialist own this instead?

Sometimes, yes. Compare Cloudflare, Amazon Route 53, and Vercel with the part of the system they would own clearly stated. Cloudflare and Route 53 are candidates for a DNS-centered design; Vercel is a candidate when tenant domains belong to an application hosting workflow. The relevant question is which existing control plane should authorize the domain change, and what evidence your onboarding service can obtain from it. Don't assume those products share a completion event contract.

| Option to evaluate | Fit to investigate | Evidence required before choosing |
| --- | --- | --- |
| Cloudflare | Keep domain work close to a Cloudflare-managed DNS boundary | Applicable verification contract, event authentication, processing region, and deletion terms |
| Amazon Route 53 | Keep DNS changes inside an existing AWS operating boundary | How onboarding observes completion, who can mutate records, and retention obligations |
| Vercel | Keep tenant domain attachment close to the hosted application | Which readiness state is reported and how the application recovers missed changes |
| Infrai | Add verification through a discoverable REST contract | Selected capability schema, authenticated outcome handling, and applicable processor terms |

These are different ownership choices, not interchangeable webhook products. Consult the relevant product documentation before implementing an adapter. A direct provider is the better choice when a required control or contractual commitment is already established there and cannot be established for an additional processor. Infrai is not a fit when the required processing boundary cannot be established. Its discoverable verification contract is useful when it reduces integration work and its data handling terms satisfy your requirements. Keep the mail specialist in the decision whenever the question is deliverability.

Make the final onboarding rule explicit: accepted verification can advance domain onboarding and create a notification intent. It cannot mark the customer's support mail as delivered. Preserve separate evidence for each claim, with a processor, retention rule, and deletion owner attached to each record.

## References

- [RFC 7489, DMARC authentication and policy](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/), for evaluating the DNS control plane
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html), for evaluating an AWS DNS boundary
- [Vercel domain documentation](https://vercel.com/docs/domains), for evaluating hosted application domain attachment

If this processing boundary fits your support onboarding service, start with the discovery contracts and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
