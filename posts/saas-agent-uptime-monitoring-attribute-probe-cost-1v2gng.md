# SaaS Agent Uptime Monitoring: Attribute Probe Costs Before Choosing an API

| Monitoring approach | Pick this when | Cost attribution requirement |
| --- | --- | --- |
| Thin health check | You need a frequent signal that the application can answer a bounded health request. | Keep probe traffic separate from customer agent runs. |
| Synthetic agent run | You need evidence that an agent can complete a controlled task. | Assign every attempt to a synthetic account and record its usage. |
| Combined checks | You need frequent availability checks plus deeper workflow evidence. | Connect each synthetic run to its attempts, latency, and usage records. |

TL;DR: Start with a thin health check and an uptime monitoring API whose free plan covers your required check schedule and alert delivery. For a B2B SaaS agent, add a separately budgeted synthetic task only when endpoint availability leaves an important workflow untested. Choose on attributable evidence: can you explain which checks ran, what they exercised, and which agent costs they caused?

A free monitoring allowance is one boundary. The work triggered inside your application is another. Treat those as separate budgets. A successful health response should mean exactly what the check was designed to prove; it should never quietly stand in for proof that an entire agent loop works.

## How should SaaS teams choose an uptime monitoring API with a free plan?

Write a check contract before comparing plans. Specify the target, interval, timeout, assertion, alert destination, and evidence you need to retrieve through the API. Then verify those requirements against the current plan terms. No particular free allowance is assumed here.

Use a small planning example. Suppose one target is checked every 5 minutes for a 30-day window. That is 8,640 scheduled executions before retries or additional locations. A separate synthetic task every hour adds 720 scheduled runs. These are illustrative inputs, not measured traffic or a claim about any service's limits. If the synthetic task makes two model calls, its base schedule represents 1,440 calls; retries and variable loop length must be accounted for separately.

Count the work.

For each candidate API, ask whether the allowance covers your chosen schedule, how failures and missed executions are represented, and whether you can retrieve timestamps and assertion results after an alert. Verify how the plan counts locations and retries rather than assuming the arithmetic above matches its billing unit. Also check which capabilities remain available when the allowance is exhausted. An account that accepts monitor creation has not yet demonstrated that your operating requirements fit its free plan.

The decision axis here is cost attribution. A candidate should let you distinguish a monitor's scheduled execution from the downstream application work it initiated. If the available evidence cannot support that distinction, reduce the check's scope or choose a different monitoring design before increasing its frequency.

## Pick a thin check for frequent availability signals

Use this option when the immediate question is whether the SaaS application can answer a bounded request. Define the health handler's success conditions explicitly. Keep it free of model calls and customer mutations if those are outside the contract. This gives the monitoring schedule a predictable application workload by design.

The trade-off is coverage.

A thin check can pass while an agent task would fail later in its workflow, because that task was never exercised. Describe the result as endpoint availability. Avoid labeling it agent success.

Before deployment, test the assertion with a deliberately failing response in a controlled environment. Confirm that the monitor records the failed assertion and that the intended recipient receives the alert. Test recovery too. Request latency, alert delivery delay, and agent completion time answer different questions; give them different names in dashboards.

## Pick a synthetic task for workflow evidence

Use this option when the question is whether the agent can finish a defined job. Give the synthetic task an isolated account, a bounded input, explicit success criteria, and a limit on attempts. Keep its output away from customer communications and production mutations. A synthetic run is application work, so assign its usage to the monitoring budget from the start.

Be specific about the assertion.

A request being accepted does not prove that an asynchronous task finished. Define where completion is observed and how long the monitor waits before recording an incomplete run. Use deterministic checks where possible, such as the presence of required structured fields, rather than assuming every variation in generated wording is a failure.

A concrete pitfall is retry attribution. If an attempt fails after consuming model tokens and the next attempt succeeds, counting only the successful attempt understates the run's usage. Record attempts as they happen, including incomplete usage reports.

Don't replace missing usage with zero.

This buys workflow evidence at the cost of a larger test surface and a variable application workload. Schedule it deliberately.

## Connect each run to latency and attributable usage

The combined design keeps the frequent health check narrow and the synthetic task explicit. Diagram in words: scheduler → monitor execution → synthetic agent run → individual attempts → usage records. Alert delivery is a separate path from the monitor result to the responder. Carry identifiers across those boundaries so that a responder can follow the evidence without guessing from adjacent timestamps.

OpenTelemetry's logs concepts describe log records with timestamps and optional trace and span identifiers. That provides a standards-based foundation for correlating events with execution context. It does not define your application's cost allocation policy. Define that policy yourself: synthetic activity belongs to the monitoring account, and each attempt retains its own outcome and usage evidence.

Here is a TypeScript accounting boundary for that policy. The values in the usage type are application fields, not a provider response schema or standard semantic convention. The caller supplies the monotonic clock, the attempt implementation, and the event sink. An adapter should normalize usage into this shape only when the upstream response actually supplies it.

```ts
type Usage = {
  inputTokens: number;
  outputTokens: number;
};

type AttemptResult = {
  outcome: "success" | "failure";
  usage?: Usage;
};

type AttemptEvent = {
  runId: string;
  attemptId: string;
  account: "synthetic-monitoring";
  durationMs: number;
  outcome: "success" | "failure";
  usage: Usage | null;
};

async function recordAttempt(
  runId: string,
  attemptId: string,
  nowMs: () => number,
  invoke: () => Promise<AttemptResult>,
  emit: (event: AttemptEvent) => Promise<void>,
): Promise<AttemptResult> {
  const started = nowMs();
  let result: AttemptResult = { outcome: "failure" };

  try {
    result = await invoke();
    return result;
  } finally {
    await emit({
      runId,
      attemptId,
      account: "synthetic-monitoring",
      durationMs: nowMs() - started,
      outcome: result.outcome,
      usage: result.usage ?? null,
    });
  }
}
```

Call this boundary once per attempt, including retries, with a stable run identifier and a distinct attempt identifier. If an upstream response reports a failed attempt with usage, return both through the adapter. If invocation throws before usage is available, the event records failure with unknown usage. The exception still propagates when event emission succeeds.

There is a deliberate limit in this small example: emission is awaited. If the sink rejects, that rejection can replace the invocation's error or prevent a successful result from reaching the caller. Choose a production delivery policy explicitly. A durable queue can separate event delivery from the application response, but then queue capacity, delivery failures, and reconciliation become part of the accounting design. Don't claim complete attribution merely because an event object was constructed. For the same reason, keep latency and usage separate. Attempt durations help explain retry overhead, while end-to-end run duration needs its own measurement around the whole loop, including waits and orchestration. Token counts are usage evidence; a monetary allocation additionally needs the applicable rate rules and their effective version. Preserve unknowns until they can be reconciled with an authoritative usage record.

No unit price is needed to establish that discipline.

Before accepting the design, exercise a successful attempt, a failed attempt with reported usage, an exception without usage, and a failed event delivery. Then test a retry under one run identifier. Verify that failed work remains visible and that event redelivery cannot silently double-count an attempt; deduplication belongs in the receiving accounting system. These checks turn a tidy example into a reviewable operating contract.

For team use, put the monitor definition and its expected assertion under review alongside application changes. Record who owns alert response and who reconciles unknown usage. After deployment, compare expected scheduled executions with observed results. A missing result deserves its own investigation rather than being counted as a successful check.

## Limits worth keeping visible

A passing endpoint check proves its assertion. A passing synthetic task proves one controlled task. Neither establishes that every tenant, input, or agent path will succeed. Broader coverage requires additional cases and a corresponding workload budget.

Choose the least complex design that provides the evidence your team needs. For this scenario, the decisive boundary is whether synthetic activity, retries, and unknown usage remain distinguishable from customer work. Keep that boundary intact as the schedule grows; a free allowance alone cannot establish it.

## Further reading

### References

- OpenTelemetry, Logs signal concepts: https://opentelemetry.io/docs/concepts/signals/logs/
