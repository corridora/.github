# Corridora

**Troubleshoot from browser to backend. Keep the investigation together.**

Corridora is building an OpenTelemetry-native observability platform for investigating application performance and reliability. It brings backend traces, logs, and metrics together with browser real user monitoring (RUM) and operational events, so teams can connect an affected request to the services and infrastructure involved.

Shared investigation **Threads** preserve selected evidence, queries, findings, and open questions. Teammates and AI agents can use that context to continue an investigation and record what changed and whether the system recovered.

Use existing OpenTelemetry instrumentation to send telemetry directly over OTLP or through a Collector. Browser-to-backend correlation depends on instrumentation and trace-context propagation.

[Learn about Corridora and get Preview updates](https://corridora.com)

## Browser performance testing

**Cross Browser Test (CBT)** runs controlled page loads and scripted journeys in real browsers. Reports bring together performance measurements, request waterfalls, screenshots, filmstrips, and console output, with saved results for comparison across runs.

CBT is built on **Telescope by Cloudflare**. It complements RUM: CBT measures a controlled test, while RUM observes visits from real users.

[Explore CBT](https://app.corridora.ai/cbt) · [View an illustrative demo](https://app.corridora.ai/cbt/demo)

## Freebin

[**Freebin**](https://freebin.org) captures HTTP requests for debugging webhooks and integrations. Inspect incoming traffic, replay requests, configure forwarding and conditional responses, and collaborate through shared bins.

Use the web app, CLI, REST API, MCP integration, or VS Code extension.

[Try Freebin](https://freebin.org)

## Connect an existing service

The [**integrations**](https://github.com/corridora/integrations) repository contains setup scripts and collection guides for existing Node.js/Express, Python/FastAPI, and WordPress/Apache services. Each integration configures OpenTelemetry collection and exports supported signals through a local Collector to Corridora.

## Instrumented sample applications

These standalone applications use fictional data and repeatable failure scenarios to demonstrate telemetry collection and investigation. Each supports local development and documents its cloud deployment.

- [**Orbit & Fern**](https://github.com/corridora/sample-gallery) — Cloudflare gallery with browser-to-server tracing, queued metadata jobs, and catalog regressions.
- [**Trace Reviews**](https://github.com/corridora/sample-reviews) — AWS review app with asynchronous moderation, retries, and dead-letter queues.
- [**The Recipe Table**](https://github.com/corridora/sample-recipes) — Google Cloud recipe app with search, background work, and database investigations.
- [**Stride**](https://github.com/corridora/sample-fitness) — Azure workout log with queued summaries, failed-message diagnosis, and recovery.
- [**Field Notes**](https://github.com/corridora/sample-portfolio) — Akamai Cloud portfolio app with fictional valuations, database spans, and dependency tracing.
- [**Edge Notes**](https://github.com/corridora/sample-tutorials) — Fastly tutorial app with edge caching and origin performance regressions.
- [**Signal Lab**](https://github.com/corridora/sample-recommendations) — Google Cloud recommendation app with deterministic ranking and model configuration regressions.

[Browse all public repositories](https://github.com/orgs/corridora/repositories?type=public)
