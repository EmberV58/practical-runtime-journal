# Task Monitoring and Health Checks: Attribute Media Pricing Rollouts by Cohort

A media pricing rollout needs backend task monitoring tools that separate health check results from completed work and attributable usage. A healthy HTTP endpoint alone cannot establish which flag cohort owns a job's work. TL;DR: combine Healthchecks.io for scheduled-task heartbeats, Upptime or Uptime Kuma for HTTP uptime, and Prometheus with Grafana for metrics, alerting, and visualization. Keep cost attribution in application records, joined to the pricing-rule version actually used by each task.

That is the useful answer to choosing backend task monitoring tools and health check APIs in 2026. Start with the evidence each tool supplies. For a new subscription pricing rule behind a flag, the decision is about explaining which work a rollout caused, alongside detecting missed work. Tool count is a consequence of those requirements.

## Before and after: give each signal a specific job

Before: an HTTP check succeeds, so someone marks the pricing rollout healthy. Meanwhile, the subscription-price refresh is a separate background task. An endpoint response says little about whether that task ran on schedule, selected the intended rule, or incurred attributable backend costs. The tempting shortcut is to put all three questions on the same green dashboard tile. That discards the distinction the operator needs.

After: the HTTP check reports reachability, the heartbeat monitor watches expected task completion, and task records carry the evaluated rule version. Metrics summarize those records. Logs preserve the context needed to investigate a suspicious run.

Keep those boundaries.

Diagram in words: scheduled refresh → evaluate the pricing flag → record the selected rule and run identifier → perform the work → record completion and associated backend usage. A task heartbeat observes expected completion. An HTTP probe observes availability. Metrics and logs explain what happened inside the run. These are different observation points, even when the dashboard displays them together.

The distinction matters for media subscriptions because the subscription price charged to a reader and the backend cost of calculating that price are different quantities. This note attributes the latter. A rollout decision still needs the business checks that establish whether the new subscription rule is correct. An infrastructure dashboard cannot supply that proof by itself.

## How do you attribute a task to the rule it actually used?

Record the evaluated rule version when the task makes its decision. Retain it with the run identifier and the backend request identifier. Looking up the flag's current value during a later investigation can attach yesterday's work to today's configuration. That is a concrete attribution trap: the work record must describe the decision at execution time.

Here is a local TypeScript example. The records and amounts are invented teaching fixtures, not vendor prices, measurements, or an API response schema. The application owns the outer record; `metadata` contains only the request identifier and cost fields this calculation consumes. Save the code as a TypeScript file and run it with a TypeScript runner such as `tsx`. It makes no network requests.

```ts
type UsageRecord = {
  runId: string;
  ruleVersion: "control" | "candidate";
  metadata: { request_id: string; cost_usd: number };
};

const records: UsageRecord[] = [
  {
    runId: "media-refresh-001",
    ruleVersion: "control",
    metadata: { request_id: "fixture-a", cost_usd: 0.002 },
  },
  {
    runId: "media-refresh-002",
    ruleVersion: "candidate",
    metadata: { request_id: "fixture-b", cost_usd: 0.003 },
  },
  {
    runId: "media-refresh-002",
    ruleVersion: "candidate",
    metadata: { request_id: "fixture-b", cost_usd: 0.003 },
  },
  {
    runId: "media-refresh-002",
    ruleVersion: "candidate",
    metadata: { request_id: "fixture-c", cost_usd: 0.001 },
  },
];

const seen = new Set<string>();
const totals = new Map<
  UsageRecord["ruleVersion"],
  { runs: Set<string>; requests: number; costUsd: number }
>();

for (const record of records) {
  if (seen.has(record.metadata.request_id)) continue;
  seen.add(record.metadata.request_id);

  const total = totals.get(record.ruleVersion) ?? {
    runs: new Set<string>(),
    requests: 0,
    costUsd: 0,
  };
  total.runs.add(record.runId);
  total.requests += 1;
  total.costUsd += record.metadata.cost_usd;
  totals.set(record.ruleVersion, total);
}

for (const [ruleVersion, total] of totals) {
  console.log({
    ruleVersion,
    runs: total.runs.size,
    requests: total.requests,
    costUsd: total.costUsd.toFixed(6),
  });
}
```

Four records represent three distinct backend requests. The repeated `fixture-b` record represents repeated collection of the same usage record. It contributes once. The separate `fixture-c` request contributes too, even though it belongs to the same run. Deduplicating by run identifier would incorrectly erase that second request.

The example assumes request identifiers are unique within one source. If records come from multiple sources, include the source in the deduplication key. Keep this example's aggregation separate from a financial ledger: JavaScript floating-point totals and an in-memory set are teaching conveniences. Production accounting needs an explicit precision policy, durable deduplication, and a reconciliation boundary.

A useful rollout view puts completed task count beside attributed cost and workload size. Comparing cohort totals alone is weak evidence when one cohort processed more subscriptions. Choose a meaningful denominator, such as completed subscriptions processed, and preserve the raw totals so a smaller denominator cannot hide missing work. The snippet counts runs and requests; it deliberately doesn't pretend that either is a count of subscriptions.

## Which backend task monitoring tools complement health check APIs?

These tools overlap on the dashboard, but they answer different operational questions. Start with the smallest combination that covers the required signals.

| Option | Useful role in this rollout | Boundary to preserve |
| --- | --- | --- |
| Healthchecks.io | Monitor cron jobs and background tasks for silent failures. | A task heartbeat does not allocate backend costs to a pricing cohort. |
| Upptime | Open-source HTTP uptime monitoring. | HTTP availability does not establish that a scheduled pricing refresh completed. |
| Uptime Kuma | Another open-source option for HTTP uptime monitoring. | Choose between uptime tools against your operating requirements; neither HTTP check substitutes for task-level attribution. |
| Prometheus with Grafana | Metrics-based monitoring, alerting, and visualization. | The application must supply the cohort and workload context the rollout decision needs. |

The available evidence supports both open-source uptime options; it doesn't establish a universal winner between them. If HTTP checks are already covered, adding another uptime tool provides less value than closing an unobserved task-completion gap. Conversely, a reliable heartbeat cannot establish that the reader-facing service is reachable.

Infrai offers one API key and one bill through a single REST API, with plain HTTP and no SDK to install. Its self-describing API offers public discovery without a key, with request and response schemas plus runnable examples, so wiring a capability begins with reading one endpoint rather than learning a new SDK. It fits as an API-oriented supporting option when connecting backend capabilities is part of the job. Its per-call metadata includes cost, vendor, latency, and request identifiers, which can feed application-owned attribution records like the ones above.

The trade-off is application-owned correlation: metadata alone cannot establish which pricing rule ran. Use dedicated heartbeat and HTTP uptime tools for those observation roles, and a separate alerting layer for notifications.

Keep ownership explicit.

For a minimal read-only integration check, the following TypeScript queries metrics without inventing filter parameters. Set `INFRAI_API_KEY` and `INFRAI_API_ORIGIN` in the environment; the latter is the service's documented HTTPS API origin, without a path. Run this as a separate file with `tsx`. The response is printed without assuming an undocumented metrics result schema. This verifies a query response, not the health of the subscription job.

```ts
async function main(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const origin = process.env.INFRAI_API_ORIGIN;
  if (!apiKey || !origin) throw new Error("Missing API configuration");
  const url = new URL("/v1/metrics/query", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");

  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(dateMs)
          ? Math.max(0, dateMs - Date.now())
          : 0;
      const delayMs = Math.max(1000 * 2 ** attempt, requestedMs);
      await new Promise<void>((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Metrics query failed (${response.status}): ${body}`);
    }
    console.log(body);
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

That metadata needs an application join. A backend request identifier is useful evidence, but it cannot independently establish which media subscription rule the application selected. Capture that selection where it happens. Keep individual run and request identifiers in detailed records, and use bounded cohort categories for metric summaries so the summary remains useful as the number of runs grows.

## Can one health endpoint replace the extra signals?

Only if the question is limited to that endpoint's availability. A successful response is useful! It still doesn't establish that a separate scheduled job completed its expected work. For the pricing rollout, ask three explicit questions: was the service reachable, did the expected refresh complete, and which evaluated rule owns the recorded usage? Assign an observation mechanism to each answer.

A completion signal should follow the application's definition of completed work. Sending it when a job merely starts makes the signal too weak to answer the original question. Similarly, a completion heartbeat does not validate every calculated subscription price. Preserve those semantics in the operational note so an on-call reader knows what a green indicator actually means.

## Does a cost increase mean the rollout should stop?

No. More backend work may reflect more subscriptions processed, a different workload mix, or additional requests within a run. The example shows why the unit of comparison matters: one candidate run contains two distinct requests. Treating requests as runs would change the denominator before anyone had examined the pricing rule.

Use a predeclared rollout decision rule. Require evidence of expected task completion, verify the selected rule in detailed records, and compare attributed backend usage against a denominator that matches the job. Investigate unexplained differences before expanding the flag. This trades a little instrumentation effort for a decision someone else can reconstruct later.

## Sources

References for the monitoring roles and log concepts discussed above:

- Healthchecks.io documentation: https://healthchecks.io/docs/
- Upptime documentation: https://upptime.js.org/docs/
- Uptime Kuma project: https://github.com/louislam/uptime-kuma
- Prometheus overview: https://prometheus.io/docs/introduction/overview/
- Grafana documentation: https://grafana.com/docs/grafana/latest/
- OpenTelemetry logs concepts: https://opentelemetry.io/docs/concepts/signals/logs/
