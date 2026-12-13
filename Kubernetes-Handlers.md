# Kubernetes Handlers (Proposed)

> **Status: Proposed – not implemented.** This page summarizes a design concept. There is no production code for it
> in the repository. Decision record: [ADR 0059](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0059-kubernetes-handlers.md)
> (Proposed). Full concept:
> [docs/concepts/kubernetes-handlers.md](https://github.com/aublue/Dynamics365Tools/blob/main/docs/concepts/kubernetes-handlers.md).
> Everything below may change before the ADR is accepted.

## Idea

A *handler* is a small piece of business logic that runs in a Kubernetes cluster instead of inside a Dataverse
plug-in, comparable to an Azure Function with an HTTP or queue trigger. Dataverse starts it from the event pipeline.
Two variants are planned:

- **Async variant.** An asynchronous step hands the execution context (target, images, input parameters, user,
  correlation id, depth, ...) to an endpoint and only waits for a `2xx` that says "accepted". The work then runs in
  the cluster.
- **Processing variant (synchronous).** A plug-in calls the handler, waits for its answer and continues with it: it
  sets values on the target or throws a translated error.

Both must respect the platform's two-minute limit for plug-ins as well as possible.

## Platform facts that shape the design

- A message operation must complete within 2 minutes, including plug-ins; Microsoft advises keeping a plug-in under
  2 seconds.
- Sandboxed plug-ins may only call DNS names over HTTP/HTTPS (no IP addresses, no loopback).
- The built-in WebHook endpoint has a fixed 60 s timeout, never parses the response body, and retries only once on
  `502`, `503` and `504`.
- WebHook payloads above 256 KB lose `ParentContext`, `InputParameters` and the images.

## Proposed design (from ADR 0059)

| Topic                | Proposal                                                                                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wire format          | The platform's `RemoteExecutionContext` JSON as request body on every path; project metadata (spec version, handler, idempotency key, deadline, signature, `traceparent`) in `x-d365t-*` headers. Responses: small versioned JSON with entity values and error keys, never texts. |
| Async variant        | Default: the built-in WebHook step to a highly available gateway that verifies, deduplicates, enqueues and answers `202`; an own asynchronous plug-in when signing, trimming, reference payloads or run-time routing are needed. A reconciler replays failed system jobs. |
| Processing variant   | Always an own synchronous plug-in (`HandlerPluginBase`, source package, `net462`) with HMAC-SHA256 signature and timestamp.                                                |
| Time budget          | HTTP timeout = the smaller of the step budget and the remaining time (120 s minus a 10 s margin minus elapsed), minus a reserve; per-step on-timeout behaviour `Fail`, `FallBackToAsync`, `Defer` or `Ignore`. |
| Registration as code | `[HandlerCall]` and `[HandlerWebhook]` attributes; manifest format version 2 with service endpoints; analyzer ids **D365T016 to D365T024 reserved**.                      |
| Cluster side         | ASP.NET Core handler SDK (gateway, worker, sync modes), queue behind `IHandlerQueue` (RabbitMQ, Azure Service Bus adapter), KEDA for async workers, HPA for sync handlers, PostgreSQL idempotency store, one Helm chart installed by OpenTofu, OpenTelemetry. |
| Not chosen           | Dapr and Knative, Azure Functions containers on KEDA, isolation mode none.                                                                                                |

### Target platforms (product decisions)

The product decisions recorded in the ADR settle the target platforms: **AWS (EKS), Azure (AKS) and self-hosted
Kubernetes are all supported.** Queue, state store and secret access are abstractions with one adapter per platform,
and OpenTofu has a module per platform:

| Concern       | Self-hosted         | Azure (AKS)         | AWS (EKS)           |
| ------------- | ------------------- | ------------------- | ------------------- |
| Queue         | RabbitMQ            | Azure Service Bus   | AWS SQS             |
| Secret access | Kubernetes secrets  | Azure Key Vault     | AWS Secrets Manager |
| Infrastructure | OpenTofu module    | OpenTofu module     | OpenTofu module     |

The remaining open questions are decided during implementation and recorded in the ADR before its status changes
to Accepted.

## Open questions (from the concept)

Broker default, async authentication (static header key vs. signed requests), callback identity, budgets (proposed
default 8 s, maximum 100 s), state store, use of the Power Platform managed identity online, and a project-owned
outbox table.

## Phased plan

The concept estimates about 39.5 person-days in eight phases: contract spike in the sandbox, handler SDK core, plug-in
runtime additions, async pipeline, packaging and infrastructure, live tests, online readiness, documentation and a
`dvt new handler` scaffold. None of these phases is implemented yet; commands named in the plan (for example
`dvt new handler`) **do not exist** in the current CLI.
