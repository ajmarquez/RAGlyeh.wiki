# Phase 11 Tutorial: Traces and Observability

Goal: make request behavior inspectable so you can debug failures instead of guessing.

## Before you start

- Phase 10 complete
- you already have a basic eval dataset and reports

## Tools, libraries, and services required

Required for the first version:
- structured logging or JSON logging
- a place to store trace records locally

Optional later:
- OpenTelemetry
- a hosted trace backend

## Concepts first

### What is a request ID?

A request ID is a unique identifier for one incoming API request.

It lets you connect logs, retrieval behavior, and answer output for the same call.

### What is a trace?

A trace is a structured record of what happened during one request.

For this project, a useful first trace includes:
- request ID
- question
- retrieved chunk IDs
- retrieval time
- generation time
- model name
- final answer or refusal

### Why observability matters in RAG

Because a bad answer might come from:
- weak retrieval
- bad prompt construction
- missing citations
- model behavior
- latency or timeout issues

Without traces, those failure modes blur together.

## What you are learning

- request-level debugging
- structured inspection of retrieval and generation
- why logs should be designed, not sprayed everywhere

## Step-by-step

1. Add request IDs to the API path.
2. Log retrieval details for `POST /search` and `POST /ask`.
3. Log model details for `POST /ask`.
4. Store traces in a simple local format, for example JSON lines under `data/traces/`.
5. Add a small inspection helper, script, or endpoint to inspect one trace by request ID.
6. Use traces to investigate at least one failed eval case.

## Verification

- each request has a unique ID
- you can retrieve one trace and understand what happened
- you can explain whether a failure came from retrieval or generation

## Common mistakes

- logging too little to debug anything
- logging secrets by accident
- adding a full observability stack before basic local traces work

## Done when

- you can inspect one failed request end to end
- trace data excludes secrets
- request IDs appear in the right places consistently

## Read now

- OpenTelemetry traces: https://opentelemetry.io/docs/concepts/signals/traces/
- Python logging HOWTO: https://docs.python.org/3/howto/logging.html

## Next phase

Move to [Phase 12 Tutorial: Demo and Product Behavior](Phase-12-Demo-and-Product-Behavior).
