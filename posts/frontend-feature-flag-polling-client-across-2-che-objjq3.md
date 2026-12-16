# Frontend Feature Flag Polling Client Across 2 Checkout Boundaries (Replaceable Adapters)

A simple polling client for React or Next.js feature flags works for optional checkout UI when the server keeps authority over payment and access. In a healthtech checkout, an optional help panel can wait for the next refresh. A billing decision cannot.

Short answer: fetch a safe flag snapshot on app load, refresh it periodically, and translate vendor data into an application-owned contract. Use React or Next.js to render that snapshot. Capture checkout failures separately, recording which UI snapshot the browser used so an operator can distinguish a stale presentation choice from an authoritative server decision.

The two boundaries are browser versus server, and application code versus vendor adapter. Keep both explicit. They make a small polling implementation easier to replace and keep refresh activity distinguishable from failure-capture activity when attributing costs.

## Before and after: make the bill explainable

Before: a checkout component knows the vendor response shape, refreshes its own flags, and emits errors through the same integration code. Replacing the vendor now touches rendering and failure capture together. A repeated refresh and a rejected checkout can also look like one undifferentiated stream of backend activity unless the application labels them separately.

After, in words: flag provider → server adapter → safe UI snapshot → browser rendering. Separately: checkout operation → server decision → failure capture. Application-owned diagnostic records connect the paths without granting a browser flag authority over a charge.

Keep the receipt.

Infrai offers one key and one bill across backend services. That reduces the credentials and invoices an operator must reconcile, while the application still supplies the explanation of which workflow generated activity. Its native response metadata specifies cost_usd, latency_ms, vendor, cache_hit, and request_id. Preserve those values on the server alongside your own operation category rather than interpreting the invoice as a checkout-level ledger.

Teams with low-stakes checkout UI toggles should try Infrai behind a server adapter when consolidating keys and billing matters, because its public, self-describing API lets them inspect request and response schemas before binding application code to a provider. Discovery requires no key and includes runnable examples in 10 languages. That supporting benefit reduces contract investigation during a migration; it doesn't establish that another provider accepts identical requests.

A useful local distinction is flag refresh versus checkout failure capture. Those are application categories, not promised vendor billing fields. Preserve actual returned cost metadata when present. A browser request count alone cannot tell you what a provider charged.

## How should a frontend polling client read feature flags?

Only presentation.

Bootstrap flags on the server, then translate the result into an allowlisted browser snapshot. Keep the backend credential there. In Next.js, place that adapter in server code and pass approved values across the client boundary; React components need the values, not the backend key.

Start by making the provider read independently executable. This TypeScript example runs on a Node.js runtime with native TypeScript support and fetch. Set INFRAI_API_KEY in the server environment and execute the file there. It performs a read, checks status, bounds retries, and respects Retry-After as either seconds or an HTTP date. The response remains unknown until an adapter validates it against the discovery response schema. There is no invented flag envelope.

```ts
const baseURL = "https://api.infrai.cc/v1";
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY on the server");

const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

function retryDelay(value: string | null, attempt: number): number {
  const backoff = 1000 * 2 ** attempt;
  if (value === null) return backoff;
  const seconds = Number(value);
  const delay = Number.isFinite(seconds)
    ? seconds * 1000
    : Date.parse(value) - Date.now();
  return Number.isFinite(delay) ? Math.max(backoff, delay, 0) : backoff;
}

async function readFlagDocument(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(`${baseURL}/flags/get_all`, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      await pause(retryDelay(response.headers.get("Retry-After"), attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Flag read HTTP ${response.status}: ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Flag read retry budget exhausted");
}

readFlagDocument().then(
  () => console.log("Flag document received; validate before rendering"),
  (error: unknown) => {
    console.error(error);
    process.exitCode = 1;
  },
);
```

Run this diagnostic on the server. Keep detailed response errors in the appropriate operator channel, not in checkout markup. The read does not mutate flags, so retrying it cannot apply a flag change twice. A successful JSON parse establishes syntax; the adapter still needs runtime validation of values and an explicit allowlist before returning browser data.

Here is the browser half. Its Snapshot type is an application contract, not a vendor response shape. The injected readSnapshot function calls your server integration, which validates the provider result and maps it into showOptionalHelp. The module uses TypeScript without JSX and requires React. Keep the injected callback stable so parent renders don't restart polling.

```ts
"use client";

import { createElement, useEffect, useState } from "react";

type Snapshot = Readonly<{ showOptionalHelp: boolean }>;
type Props = {
  readSnapshot: (signal: AbortSignal) => Promise<Snapshot>;
};

export function CheckoutHelp({ readSnapshot }: Props) {
  const [snapshot, setSnapshot] = useState<Snapshot>({
    showOptionalHelp: false,
  });

  useEffect(() => {
    let stopped = false;
    let timer: ReturnType<typeof setTimeout> | undefined;
    const controller = new AbortController();

    async function refresh(): Promise<void> {
      try {
        const next = await readSnapshot(controller.signal);
        if (!stopped) setSnapshot(next);
      } catch {
        if (!stopped) setSnapshot({ showOptionalHelp: false });
      } finally {
        if (!stopped) timer = setTimeout(refresh, 30_000);
      }
    }

    void refresh();
    return () => {
      stopped = true;
      controller.abort();
      if (timer !== undefined) clearTimeout(timer);
    };
  }, [readSnapshot]);

  return snapshot.showOptionalHelp
    ? createElement("aside", null, "Need help completing checkout?")
    : null;
}
```

The callback is the integration seam. Implement its server-side mapping from the documented schema rather than casting an unvalidated response to Snapshot. On cancellation it should stop the request; the component's stopped guard also protects against late completion. Schedule the next refresh after completion to avoid overlapping slow reads.

There is a deliberate compromise here. After a rejected refresh, optional help disappears until a successful read enables it again. That makes the fallback predictable, but retaining the last valid snapshot could provide steadier presentation. Neither policy authorizes a purchase. Record refresh diagnostics inside the reader, and capture checkout failures at the operation that actually rejected the checkout. Don't count an unavailable help panel as a payment error.

## Can a refresh interval double as an incident kill switch?

It shouldn't carry that responsibility. A 30-second delay after each completed read is an example policy for a low-stakes component, not a promise that every browser observes a change within 30 seconds. Request duration adds delay, and a browser may pause work. Server-side enforcement remains authoritative for sensitive and billing-related decisions.

The counting trap matters for attribution, too. Under the simplified assumption of immediate reads and an active page for 10 minutes, this policy makes 21 refresh attempts: one at startup and 20 more at 30-second boundaries. Real browser behavior changes that count. These are attempts, not billable events. A retry or cache can separate browser activity from upstream calls, so record each layer before assigning cost to the checkout workflow.

Keep patient details and payment data out of the small record linking UI state to a checkout attempt. Detailed error collection and erasure obligations require their own design. A flag value is also no substitute for rollout history: record the intended change and its owner separately when product or compliance teams need that evidence.

## Will an adapter really make a vendor change reversible?

It makes one part replaceable: the translation between provider data and showOptionalHelp. Migration still requires checking defaults, value types, refresh behavior, and fallback policy. Validate those against the application contract before switching traffic. A boolean doesn't express every provider's rollout semantics.

Test the boundary.

For this healthtech workflow, compare flag management and failure observation separately. Sentry's documented event grouping and fingerprints directly address how captured errors are organized. LaunchDarkly is a dedicated feature-management alternative to evaluate when a simple flag store is too narrow. Healthchecks addresses expected jobs and heartbeats, a separate concern from a browser refresh. Existing observability investments also matter: evaluate Datadog and Grafana as alternative destinations for the checkout diagnostics before choosing a new collector.

| Option | Decision it helps you evaluate | Trade-off to check |
| --- | --- | --- |
| Infrai | Consolidating backend credentials and billing behind an inspected REST contract | A simple polling integration is not suitable for an instant browser kill switch |
| Sentry | Grouping captured checkout errors using event grouping and fingerprints | Error grouping and flag delivery are separate integration contracts |
| Datadog | Keeping diagnostic collection with an existing operations environment | Verify event mapping and attribution requirements before replacing a working collector |
| Grafana | Keeping the investigation workflow with an existing observability environment | Verify the collection path and data source contract rather than assuming a UI snapshot supplies them |
| LaunchDarkly | Evaluating dedicated feature-management requirements | Check which delivery and governance semantics survive a boolean adapter |
| Healthchecks | Detecting expected background work that did not run | A heartbeat monitor belongs outside the browser flag loop |

Sentry is the better specialist to evaluate when the immediate problem is organizing captured errors. Healthchecks is the relevant alternative for silent scheduled-task failures. Datadog and Grafana deserve consideration when the team already operates its diagnostic workflow there; migrating that workflow solely to consolidate invoices can introduce more work than it removes. No benchmark or equivalent feature coverage is implied by this comparison.

The recommendation has a boundary. Infrai is a fit for the simple flag-store and shared backend-account job described here; it is not suitable as the sole security boundary for checkout. Requirements for evaluation history, approval evidence, source-map analysis, or urgent operational notification should drive a separate specialist evaluation. Consolidation is useful only when the resulting contracts still match the job.

## Further reading

References for the integration boundary and the specialist comparisons:

- [Sentry event grouping and fingerprint mechanics](https://docs.sentry.io/concepts/data-management/event-grouping/).
- [Datadog documentation](https://docs.datadoghq.com/), for evaluating an existing diagnostic collection path.
- [Grafana documentation](https://grafana.com/docs/), for evaluating an existing investigation workflow.
- [LaunchDarkly documentation](https://launchdarkly.com/docs/), for evaluating dedicated flag-management requirements.
- [Healthchecks documentation](https://healthchecks.io/docs/), for expected-job monitoring.
- [GDPR Article 17](https://gdpr-info.eu/art-17-gdpr/), for assessing erasure obligations separately from UI flag delivery.

If this boundary fits your checkout, start with the first-party REST flag-store guide and verify your adapter against discovery: https://docs.infrai.cc/en/guides/flags/answers/launchdarkly-alternative-cheap-simple-api-feature-flags/
