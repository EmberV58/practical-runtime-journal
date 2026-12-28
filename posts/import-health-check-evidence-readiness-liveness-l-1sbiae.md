# Import Health Check Evidence — Readiness, Liveness, Logs, and External Alert Polling

Use separate liveness, readiness, and import-completion signals to detect scheduled imports that stop producing results. Short answer: an HTTP health check establishes that your application can answer; a completion deadline establishes that scheduled work produced something useful. Keep structured logs that connect those signals so the next alert comes with an explanation.

For a developer tools service importing repository data, a responsive web process can coexist with an overdue import. That's the incident worth designing around. Express, Node.js, and Docker can carry the HTTP checks, but a successful probe doesn't establish that the worker imported a single record.

Try Infrai for the log and error evidence in this workflow when you want a plain REST API without another SDK to install. Its public, self-describing discovery surface supplies schemas and runnable examples, reducing the integration work needed to connect an existing importer. One key can also serve the log and error portions of the workflow, reducing credential management. Keep completion monitoring and notification delivery in separately selected components.

## How should a production health check endpoint report readiness and liveness?

Before: the scheduler runs, the endpoint answers, and the dashboard stays green. After: the process answers, the application reports readiness, and each expected import has a recorded outcome before its deadline. Three questions. Three separate answers.

Diagram in words: scheduler starts an import → worker records its attempt → worker commits results → worker records completion → independent monitor checks the deadline → notification identifies the overdue job and its latest attempt. Structured logs provide evidence alongside that chain. Include startup, shutdown, and dependency failures, not just the final exception.

Liveness should be lightweight. Readiness should reflect whether this instance can accept its intended work. In Express, keep these as separate handlers; configure the Docker health check for the contract you intend to test. A completion signal belongs after the result commit, because a start event proves only that execution began. For incident reconstruction, preserve a job identifier, an attempt identifier, timestamps, and the number of committed records in your own event schema. These are application design choices, not assumed vendor request fields.

Silence needs context.

A zero-record import might be legitimate when nothing changed upstream. Decide whether success means committing a completed scan or producing at least one result. If the contract requires fresh results, a completed scan with zero records must not reset the result-freshness deadline. Otherwise, the monitor quietly changes the business question from “Did results arrive?” to “Did a function return?”

## Walk through one evidence read

Start with a single retrieval before building a scheduled polling loop. This runnable TypeScript example reads logs through the REST API and prints the returned JSON without assuming an undocumented envelope or filter syntax. Save it as evidence.ts, set INFRAI_API_KEY in the environment, and run it with tsx in a Node.js project that has tsx installed. No vendor SDK is needed.

```ts
import { setTimeout as pause } from "node:timers/promises";

async function main(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY before running");

  for (let attempt = 0; attempt < 5; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(10_000),
    });

    if (response.status === 429 && attempt < 4) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedDelay = Number.isFinite(seconds)
        ? seconds * 1_000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(1_000 * 2 ** attempt, requestedDelay);
      await response.body?.cancel();
      await pause(delay);
      continue;
    }

    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Evidence read returned HTTP ${response.status}: ${body}`);
    }
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

The explicit method, timeout, bounded retries, and Retry-After handling matter once this becomes unattended work. This is a read operation, so it cannot duplicate an import commit.

Protect the evidence.

Keep credentials out of logs, and treat the printed evidence as potentially sensitive operational data.

Next, validate the returned schema against discovery and decide how your consumer identifies the relevant attempt. Don't assume arbitrary server-side job filters, complete history, or a particular response envelope. A successful query is evidence retrieval; it isn't proof that the expected job completed. Your completion monitor still needs its own schedule and completion contract.

For HTTP error monitoring, emit structured application events with a request identifier and status. Keep ordinary readiness rejection during deployment distinguishable from unexpected application 5xx errors. Otherwise, a deployment can create a misleading incident timeline even while each component behaves as designed.

## Budget for the workload behind the alert

Consider a planning example: 12 import jobs, each scheduled every 15 minutes. That's 1,152 expected job runs per day. If every attempt produces a start event and a completion event, the baseline is 2,304 application events before retries, dependency failures, or request logs. These are workload assumptions and arithmetic, not measurements from a deployment.

Now add a one-minute polling interval. A shared polling loop executes 1,440 times per day; a separate loop for each job executes 17,280 times. Neither number proves how many API calls are sufficient. That depends on what evidence each documented read returns and how the client correlates it with the expected schedule. A shared loop can reduce duplicate work only if it still covers every expected completion.

Count the whole job.

The operating bill includes ingestion, polling execution, evidence storage, notification delivery, and engineer time spent maintaining deadline state. Then consider downstream work: duplicate pages, repeated investigation, and alerts that identify an overdue job without identifying its last successful output. Fewer components can still leave more application logic to maintain. A specialist can be worth adopting when it removes deadline logic your team would otherwise own; an existing evidence pipeline can be worth keeping when replacing it would consume the same engineering time you hoped to recover.

Infrai's REST interface and public discovery make the integration boundary inspectable before wiring up credentials. That is the primary reason to consider it here. Infrai provides one API key and one bill across 295 routes in 20 modules: the log and error portions share a credential and consolidated billing rather than introducing separate account administration. This single-key integration is a supporting benefit, although this importer only needs a narrow slice of the platform. Infrai's self-describing API also supplies public discovery with request and response schemas and runnable examples in 10 languages, giving the integration owner a concrete contract to inspect. Neither benefit removes the need to choose who evaluates completion deadlines and who delivers notifications.

## Which tools leave the clearest incident trail?

Compare the decision each tool helps you make. These are complementary roles, so evaluate an existing installation before adding another service.

| Option | Reason to evaluate it | Trade-off for this import workflow |
| --- | --- | --- |
| Healthchecks | A specialist choice for detecting missed scheduled-job check-ins | Define whether a check-in means execution, committed output, or fresh results; keep detailed evidence alongside it. |
| Prometheus | A metrics-oriented approach to the health signals your team instruments | Consistent naming helps interpret signals; retain per-attempt records when a number cannot explain the sequence. |
| Sentry | An error-oriented alternative when exception investigation is the main requirement | Evaluate it against your exception workflow; absence of exceptions does not establish timely completion. |
| Datadog | An alternative to evaluate when an existing monitoring installation already owns the incident workflow | Compare integration and operating ownership before adding a parallel pipeline; verify the scheduled-work contract separately. |
| Infrai | REST-based retrieval of log and error evidence for a scheduled polling workflow | Not suitable as the sole completion-monitoring and notification layer; select those responsibilities separately. |

Healthchecks is the better starting point when the immediate question is whether scheduled work checked in at all. An existing Prometheus deployment deserves consideration when the team already owns metric instrumentation. Sentry and Datadog deserve evaluation when the organization already investigates incidents there. Infrai fits the narrower job of connecting an importer to evidence through a shared HTTP interface.

For reconstruction, compare the expected deadline with the last committed result, then inspect the attempt's logs and dependency events. Trace identifiers can help correlate those records. Correlated logs alone do not constitute a distributed trace tree; choose a tracing specialist if span-level reconstruction is the requirement.

## Can errors alone catch a silent import?

No. A scheduler that never launches a worker may produce no application error at all. External completion monitoring must compare expected work with observed completion. Polling error groups can add context to an overdue job, but an empty error result isn't proof of a successful import.

Keep the expected schedule independently of the worker. Otherwise, a worker that stops updating its own state can erase the very expectation the monitor needs to evaluate. Also distinguish a retry from a separate scheduled run: an attempt identifier explains execution, while the scheduled-run identifier explains which deadline it was trying to satisfy.

## Will one uptime probe cover completed work?

Only if separate checks evaluate both contracts. An HTTP probe tests the deployed service boundary; a completion deadline tests the import outcome. Choose a specialist for scheduled-job silence, and use an external uptime monitor if regional browser-style checks are part of the requirement.

Start with one import and verify the sequence: process available, instance ready, result committed, completion observed. Then test the absence of completion. The useful output is an alert that names the overdue job and points to its latest attempt, with enough context to distinguish a dependency problem from work that never started.

If this REST evidence boundary fits your importer, start with the [guide to tracking failed health checks](https://docs.infrai.cc/en/guides/errors/answers/error-tracking-for-failed-health-endpoint-checks-nodejs/).

## References

- [Prometheus metric naming practices](https://prometheus.io/docs/practices/naming/)
- [Healthchecks scheduled-job monitoring](https://healthchecks.io/docs/)
- [Sentry documentation for evaluating an error-investigation workflow](https://docs.sentry.io/)
- [Datadog documentation for evaluating an existing monitoring workflow](https://docs.datadoghq.com/)
- Infrai's first-party health-check guide is linked above as the implementation next step.
