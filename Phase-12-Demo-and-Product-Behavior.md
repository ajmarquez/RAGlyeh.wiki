# Phase 12 Tutorial: Demo and Product Behavior

Goal: make the system understandable, inspectable, and easy to show to another person.

## Before you start

- Phase 11 complete
- `POST /ask` is stable enough to demo
- citations and refusal behavior already exist

## Tools, libraries, and services required

Choose one UI path:
- Gradio
- Streamlit

Optional:
- provider switching if you want to compare hosted and local setups later

## Concepts first

### Why does the demo matter?

Because this is where users experience the system.

They should be able to tell:
- what the answer is
- what evidence supports it
- when the system is uncertain

### What is product behavior in an AI system?

It is the visible behavior around answers, citations, ambiguity, and failure.

A technically good backend can still feel untrustworthy if the UX hides uncertainty or makes evidence hard to inspect.

## What you are learning

- uncertainty UX
- citation presentation
- making a backend project demoable and reusable

## Step-by-step

1. Choose one UI tool and keep scope small.
2. Build one screen connected to `POST /ask`.
3. Show the answer and citations clearly.
4. Show uncertainty or refusal clearly when support is weak.
5. Keep loading and error states explicit.
6. Polish the README quickstart.
7. Add short architecture notes.
8. Explain how to reuse the project with a different document set.

## Verification

- another person can run the demo locally
- citations are easy to inspect
- uncertainty is visible instead of hidden
- the README explains the shortest path to running the project

## Common mistakes

- optimizing visual polish before making behavior explainable
- hiding refusal behavior because it feels less impressive
- making the UI do too much before the core interaction is clear

## Done when

- the project is easy to demo
- the demo reflects grounded behavior honestly
- the README and notes make the project reusable

## Read now

- Gradio docs: https://www.gradio.app/docs
- Streamlit docs: https://docs.streamlit.io/
- Grounded behavior guide: https://www.anthropic.com/engineering/building-effective-agents

## Next step

You are at the point where tuning and reuse make sense, because the system is now understandable end to end.
