# Pricing Feature Flags: Set and Retrieve State for Logistics Rehearsals

| Pick this approach when… | Candidate | Rollback rehearsal to require |
| --- | --- | --- |
| You want a dedicated flag product | LaunchDarkly | Demonstrate explicit state assignment and readback with your application. |
| You want another dedicated flag candidate | Unleash | Test the same stale-reader case before selecting it. |
| Your operations stack should own job failures | Amazon SQS dead-letter queues plus Sentry Crons | Connect failed work, captured errors, and the pricing rule yourself. |
| You want a separate observability candidate | Grafana | Verify the run-to-error correlation in your chosen deployment; keep flag writes in the release tool. |
| A missed scheduled run is the immediate concern | Healthchecks | Pair heartbeat monitoring with a separate flag control. |
| You want jobs and release observations behind a shared contract | Infrai | Its 295 routes across 20 modules share one key; public discovery supplies schemas for checking the integration. |

TL;DR: Start with an explicit flag assignment, a readback, and a rehearsal using a logistics quote worker. In Node.js, use the REST control plane to set a pricing rule, toggle its enabled state when appropriate, and retrieve its configuration before advancing the release. Keep the previous pricing rule executable. A successful control request alone doesn't prove that every worker has stopped applying the new rule.

The least complex useful rehearsal has one pricing flag and one worker. Add another worker only when you can explain how both observe a rollback. The table compares selection criteria, not measured vendor performance; the flag products still need their current API contracts checked before implementation.

## What must a pricing rollback actually stop?

New quotes. Start there.

A logistics pricing rule can affect a quote worker and a scheduled repricing job differently. In this proposed design, the worker chooses a rule when it accepts a quote request. The job processes a batch of shipments. If either rereads a mutable flag halfway through its calculation, the resulting amount can combine decisions made under different rules. Record the selected rule version at the calculation boundary instead. This is an application design choice, not a flag service guarantee.

For a rehearsal, use synthetic shipment IDs shipment-101 and shipment-102, with application rule labels baseline and candidate. Those labels are example data, not vendor request fields. First show that candidate reaches a new calculation. Then assign baseline, read the configuration back, and show that the next calculation selects baseline. Finally, inspect work that was already running. Decide whether it should finish under its recorded rule or be canceled and submitted again through your application's normal controls.

Keep that decision explicit.

Diagram in words: operator assigns the flag → quote worker observes the configuration → worker records its chosen pricing rule → scheduled run processes shipments → captured error references the run. Rollback changes what future calculations select; correcting a quote already issued is a separate business operation.

## Set, toggle, and retrieve have different jobs

Setting creates or updates a feature flag's value and configuration. Toggling switches its enabled state. Retrieving reads its details and current configuration. Keep these three operations separate in your Node.js release tool, even if a dashboard presents them together.

A concrete pitfall: a repeated toggle can reverse a rollback. An explicit assignment communicates a destination. A toggle communicates a transition. That difference matters after a request timeout: repeating a transition without a documented deduplication contract can undo the operator's intention. For a rollback command, prefer assigning the known safe configuration, then retrieving it. Use a toggle for a deliberate state transition whose starting state and retry behavior you have checked. Never infer a request body from an operation name.

Keep vendor payloads at the API boundary. The route information establishes which operations exist; it does not establish a flag request schema, targeting semantics, or rollout propagation time. Read the current request and response schemas before wiring calls into a release script. A boolean response also needs application meaning: write down which pricing rule enabled and disabled select.

Require three observations: the control plane accepted the assignment, a readback shows the intended configuration, and a new calculation records the expected rule. Only the last observation demonstrates the behavior the operator cares about. Polling readers introduce a separate observation interval, so the rollback drill must include a reader holding an older configuration. Choose the acceptable interval from the quote workflow, rather than inventing a universal latency target.

## Pick the stack by the rehearsal it can support

Pick LaunchDarkly when a dedicated feature flag product is the scope you want to evaluate. Ask it to pass the assignment, readback, and stale-reader rehearsal above. That is a selection requirement here; this note does not establish its API payloads or claim a particular delivery guarantee. A dedicated flag choice still leaves job-to-error correlation as a separate integration decision.

Pick Unleash as another dedicated flag candidate, using the same acceptance exercise. Compare the operational ownership you would assume and the current documented client behavior. Without a verified deployment and contract, calling either candidate faster or safer would overstate the evidence.

Pick Amazon SQS dead-letter queues plus Sentry Crons when you want that separation of queue failures and scheduled-work monitoring. Starting from neither service requires two service accounts or signups and two credential domains: AWS credentials and Sentry credentials. Existing organizational accounts can remove the signup work. You still write the glue that maps a shipment batch, queue failure, scheduled run, and captured error to the same pricing rule. Those two services alone do not define your flag control plane.

Pick Grafana for evaluation when your team wants to assess a separate observability product. The comparison criterion is whether your chosen deployment can show a run beside its captured error and pricing rule. Verify the required ingestion and query contracts before selecting it. It does not replace the application's definition of a safe flag state.

Pick Healthchecks when the unresolved question is whether a scheduled task ran at all. A missed heartbeat and a pricing-rule rollback are different signals. Pair that monitoring choice with whichever flag control passes your rehearsal.

The shared-contract option in the table fits when avoiding another integration matters more than choosing each subsystem separately. Public discovery is a useful supporting advantage: it lets an engineer inspect schemas before implementing the seam. The trade-off is one vendor to trust, one bill, and one outage surface. A shared contract is not suitable when independent failure domains are a release requirement; choose separate components and accept the correlation glue.

## Connect a scheduled run to a captured error

The example retrieves a cron run, then puts that returned record into a captured error message using the same credentials and base URL. This makes the handoff inspectable. It does not guess error-message request fields: supply a valid request template from the current discovery schema, placing the marker {{RUN_JSON}} inside a permitted string value. The script substitutes the returned run into that value.

Save this as a TypeScript file and run it with your normal TypeScript runner in a Node.js environment with built-in fetch. Set API_BASE_URL to the service's documented v1 base URL, INFRAI_API_KEY to your secret, CRON_ID and RUN_ID to an existing run, and ERROR_MESSAGE_TEMPLATE_JSON to the schema-valid request template. REHEARSAL_ID identifies this logical write; reuse it if you retry the same rehearsal. These are script inputs, not proposed API fields.

```ts
const required = (name: string): string => {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
};

const base = required("API_BASE_URL").replace(/\/$/, "");
const key = required("INFRAI_API_KEY");
const cron = encodeURIComponent(required("CRON_ID"));
const run = encodeURIComponent(required("RUN_ID"));
const writeId = required("REHEARSAL_ID");
const template: unknown = JSON.parse(
  required("ERROR_MESSAGE_TEMPLATE_JSON"),
);
const marker = "{{RUN_JSON}}";
if (!JSON.stringify(template).includes(marker)) {
  throw new Error("Template must contain the run marker");
}

async function request(
  path: string,
  method: "GET" | "POST",
  body?: string,
): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const headers: Record<string, string> = {
      Authorization: `Bearer ${key}`,
    };
    if (method === "POST") {
      headers["Content-Type"] = "application/json";
      headers["Idempotency-Key"] = writeId;
    }
    const response = await fetch(`${base}${path}`, {
      method, headers, body,
    });
    const text = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(0, serverDelay, 500 * 2 ** attempt);
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`${method} ${path}: ${response.status} ${text}`);
    }
    return text;
  }
  throw new Error("Retry budget exhausted");
}

function insertRun(value: unknown, runJson: string): unknown {
  if (typeof value === "string") {
    return value.split(marker).join(runJson);
  }
  if (Array.isArray(value)) {
    return value.map((item) => insertRun(item, runJson));
  }
  if (value !== null && typeof value === "object") {
    return Object.fromEntries(
      Object.entries(value).map(([name, item]) => [
        name, insertRun(item, runJson),
      ]),
    );
  }
  return value;
}

async function main(): Promise<void> {
  const runText = await request(`/cron/runs/get/${cron}/${run}`, "GET");
  const runJson = JSON.stringify(JSON.parse(runText));
  const messageBody = JSON.stringify(insertRun(template, runJson));
  const captured = await request("/errors/message", "POST", messageBody);
  console.log(captured);
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Use a synthetic, sanitized run for the rehearsal. The full returned record makes the seam visible, but a production integration should select only the correlation data its error schema accepts and its data policy permits. Also check the selected write capability's documented idempotency behavior. The platform specifies an Idempotency-Key convention with a default deduplication window of 24 hours; that does not mean every operation has identical retry semantics.

This example captures evidence. It does not decide that a run failed, query dead letters, or turn a captured error into a notification. Add those steps only after confirming their contracts. A dead-letter query needs its own verified retrieval contract; the two calls above do not establish one.

## Limits and trade-offs to settle before release

Keep change history and evaluation evidence in your release workflow. Do not make the rollback decision depend on an assumed audit stream, evaluation counter, flag dependency tree, or deletion recovery mechanism. Preserve the safe configuration explicitly and test reader refresh behavior. The key limitation of this rehearsal is its scope: it checks new calculations, not the correction of already-issued quotes.

Logs can carry trace and span identifiers for correlation; that alone does not establish a distributed trace query or a span-tree view. Likewise, querying observations is different from delivering an alert. Assign notification delivery and missed-run detection to explicit components, with a named owner for each. Healthchecks is relevant to the latter.

The release gate is concrete: after assigning the safe rule, a new synthetic quote must record that rule, and the operator must account for the batch already in flight. Until both observations are available, keep the rollout paused.

## Further reading

References:

- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Grafana documentation](https://grafana.com/docs/)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Sentry Crons documentation](https://docs.sentry.io/product/crons/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [OpenTelemetry log concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
