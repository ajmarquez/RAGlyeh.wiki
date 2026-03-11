# Milestone F Tutorial (Product Behavior + Demo)

Goal: make system behavior understandable and trustworthy for users.

This tutorial covers:
- Phase 11: Demo and product behavior

## You need before starting

- Milestone E complete
- one UI tool choice
- a stable enough backend to demo

## Required libraries, tools, or services

- one UI option:
  - Gradio
  - Streamlit

Optional:
- provider switching if you want to compare hosted and local flows later

## Concepts first

### Why the demo matters

A demo is not extra decoration.

It is where:
- users see citations
- users see uncertainty
- users decide whether the system feels trustworthy

### Why product behavior matters in AI systems

Two systems with the same backend quality can feel very different depending on:
- how uncertainty is shown
- how citations are displayed
- how failures are explained

## What you are learning

- uncertainty UX and failure handling
- citation presentation for verification
- product behavior under ambiguity

## Core principles

- Prefer transparent uncertainty over confident guessing.
- Good UX includes graceful failure states.
- A demo should explain behavior, not just look polished.

## Step-by-step

1. Build minimal demo connected to `POST /ask`.
2. Show citations clearly and consistently.
3. Add weak-retrieval fallback behavior.
4. Handle ambiguous prompts with clarification or explicit uncertainty.
5. Ensure refusal behavior is user-friendly and informative.
6. Polish README quickstart and architecture notes.

## Suggested implementation path

### Step F0: One simple happy path
Get one question-answer-citation interaction working in the UI.

### Step F1: Make support inspectable
Ensure users can understand what the answer is based on.

### Step F2: Make uncertainty visible
Do not hide weak retrieval or refusal behavior.

### Step F3: Improve reuse
Explain how the same project can work for another document set.

## Why this matters

Grounded AI quality is experienced through product behavior, not only backend metrics.

## Common mistakes

- Hiding uncertainty to make answers sound better
- Showing citations that users cannot verify quickly
- Treating UX as separate from model quality
- Adding too many demo features instead of making the core interaction clear

## Verification targets

- A user can ask a question and see support quickly.
- The UI makes it obvious when the system is uncertain.
- The demo is simple enough that you can explain it end-to-end.

## Related docs for this milestone

- [RAG Mechanics by Milestone](RAG-Mechanics-by-Milestone)

## Self-check at project end

- Can users tell when the system is uncertain?
- Can they inspect support for claims quickly?
- Does the demo reflect grounded behavior end-to-end?

## Read now

- Gradio docs: https://www.gradio.app/docs
- Streamlit docs: https://docs.streamlit.io/
- Grounded behavior guide: https://www.anthropic.com/engineering/building-effective-agents
