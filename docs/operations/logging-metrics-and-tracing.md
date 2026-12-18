---
title: "Logging, metrics, and tracing"
description: "Capture Gateway logs and integrate trace propagation with existing tooling."
---

# Logging, metrics, and tracing

## Logging

Capture Gateway standard output/error and Receiver logs with instance, release, module, and runtime
labels. Log startup discovery and publication separately from invocation failures.

`GG_DEBUG=1` or `TRUE` logs incoming and outgoing byte traffic. Use it only for controlled diagnosis;
payload bytes can expose sensitive data and increase log volume.

## Tracing

![Trace context propagates from the Caller through the Graft, Hypertube, and Gateway to the Receiver, so a single remote call is stitched into one end-to-end trace across services](../../assets/diagrams/observability-trace-propagation.png)

Graftcode can propagate W3C Trace Context (`traceparent`) across a Graft call so a single remote call
joins the Caller's trace instead of starting a new one. **.NET Callers** are the primary documented
path; other runtimes depend on your Gateway and generated package versions (see [Known limitations](https://docs.graftcode.com/reference/known-limitations#observability)).

Trace export is an application or platform responsibility. Instrument the Caller and Receiver with
their normal OpenTelemetry setup and exporter; Gateway does not provide a built-in collector. For .NET
applications, the [Application Insights connector](https://github.com/grft-dev/graftcode-extensions/tree/main/observability/opentelemetry/dotnet/appinsights/GraftCode.Netcore.Telemetry.AppInsightsConnector)
in the plugins repository configures Application Insights and bridges Graft spans.

### End-to-end trace example (.NET or Node.js)

1. **Configure OpenTelemetry in the Caller** with your exporter (for example OTLP to your backend), and
   start a span around the operation that calls the Graft.
2. **Call the Graft normally.** The generated call runs inside the active span; Graftcode adds
   `traceparent` to the outgoing invocation.
3. **Configure OpenTelemetry in the Receiver** with the same trace-context propagator and an exporter.
   The Receiver continues the same trace rather than starting a new one.
4. **Export to one backend.** In the trace you should see the Caller span, the runtime hop, and the
   Receiver span (plus any nested Graft calls) under one trace ID:

```text
trace 4bf92f3577b34da6...
  └─ Caller span: CalculateMonthlyBill (client)
       └─ Receiver span: BillingService.CalculateMonthlyBill (server)
            └─ Receiver span: repository.load (internal)
```

Record errors on the active span in the Receiver so failures appear on the same trace. Nested Graft
calls from the Receiver continue propagating context on the supported runtimes.

## Metrics

Record at the caller/Receiver boundary:

- call count and failures by stable operation name;
- duration distributions;
- active/failed connections;
- process CPU, memory, restarts, and instance count;
- dependency timeout/retry counts.

Avoid IDs, argument values, and unbounded exception text as metric labels.

Gateway does not expose a built-in Prometheus/OpenMetrics endpoint or a metric catalog. Instrument
your applications and infrastructure to collect metrics.

## Next steps

- [Handle Receiver errors](../how-to-guides/handle-receiver-errors.md)
- [Timeouts and retries](timeouts-and-retries.md)
- [Environment variables](../reference/environment-variable-reference.md)
