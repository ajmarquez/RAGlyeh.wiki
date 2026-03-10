# RAG Mechanics by Milestone

This page explains how the system changes from milestone to milestone.

The goal is not just to finish tasks. The goal is to understand what the system is doing and why each new piece exists.

## What is a RAG system?

RAG stands for Retrieval-Augmented Generation.

A RAG system usually has two big jobs:
- retrieve the most relevant source material for a question
- generate an answer using that retrieved material

Why this matters:
- a plain LLM answer uses model memory
- a RAG answer should use your project data
- that is what makes citations, grounding, and inspection possible

## The simplest mental model

Question in:
- "Who is Cthulhu?"

System flow:
1. find relevant story chunks
2. send those chunks plus the question to the model
3. ask the model to answer only from the provided context
4. return the answer plus chunk IDs

That is the core loop of the project.

## Milestone A mechanics

At this stage, there is no real RAG system yet.

You are only building:
- the web server
- the app entrypoint
- one health endpoint

What you are learning:
- how a FastAPI app starts
- how routes are exposed
- how to verify that your environment works

Why it matters:
- every later bug is harder to diagnose if startup and environment are unstable

## Milestone B mechanics

At this stage, you still do not have retrieval or generation.

You are building:
- a way to accept story data
- a way to store it in memory
- a way to fetch it back

What the system can do:
- receive story text
- assign it an ID
- return it through the API

Why it matters:
- before a system can retrieve documents, it must first ingest them
- before a system can answer from data, it needs a clean API contract for that data

## Milestone C mechanics

This is the first real RAG milestone.

### New moving parts

You add:
- chunking
- retrieval
- generation
- citations
- refusal behavior

### Chunking

A story is too large to search or send to a model as one block.

So you split it into chunks.

Each chunk should have:
- the text itself
- the story it came from
- a stable chunk ID like `story_id:chunk_index`

Why stable IDs matter:
- they are your citations
- they let you inspect which text supported an answer
- they stay useful later when you add evals and traces

### Retrieval

Retrieval answers this question:
- "Which chunks are most relevant to this user question?"

Early on, retrieval can be simple keyword matching.

Example:
- question: "What happened in Innsmouth?"
- system: search the chunks for terms related to `Innsmouth`

Why retrieval matters:
- if retrieval gives the model the wrong chunks, the answer quality will be weak even with a strong model

### Generation

Generation is the model step.

The model receives:
- the user question
- retrieved chunks
- a prompt that tells it how to behave

The model should be told:
- answer only from the provided context
- say you do not know if context is insufficient
- return or support citations

### Refusal behavior

Refusal is part of the product, not an edge case.

Good behavior:
- "I do not have enough context to answer that from the provided stories."

Bad behavior:
- inventing details that are not in the retrieved chunks

## Milestone D mechanics

Now the system stops being a toy in-memory prototype.

You add:
- persistence
- embeddings
- vector search

### Persistence

In-memory storage disappears when the app restarts.

Postgres solves that.

Now stories and chunks survive restarts, and you can query them repeatedly.

### Embeddings

Embeddings are numeric representations of text meaning.

They let you do semantic matching, not just exact keyword matching.

Example:
- question: "sea cult cosmic horror"
- exact keywords might not match directly
- embeddings can still find relevant Cthulhu-like chunks

### Vector search

Vector retrieval compares:
- the embedding of the question
- against the embeddings of stored chunks

Why this matters:
- keyword retrieval is good for exact names and phrases
- vector retrieval is better for fuzzy thematic matches

## Milestone E mechanics

At this stage you are not just building answers. You are building a system you can measure.

You add:
- eval questions
- retrieval metrics
- answer checks
- traces
- request IDs

### Evaluation

Evaluation answers:
- "Did the system improve or get worse?"

Without evals:
- you only have intuition

With evals:
- you can compare versions
- you can spot regressions

### Traces

Traces answer:
- "What happened during this one request?"

A useful trace can include:
- question
- retrieved chunk IDs
- retrieval time
- generation time
- final answer

Why it matters:
- when an answer is wrong, you need to know whether retrieval failed, context selection failed, or generation failed

## Milestone F mechanics

Now the goal is not just backend correctness. It is user understanding.

You add:
- demo UX
- clearer citation presentation
- clearer uncertainty behavior
- project explainability

Why it matters:
- users experience RAG quality through the interface
- good backend behavior is not enough if the UI hides citations or uncertainty

## End-to-end system view

By the later milestones, the request path looks like this:

1. user sends a question
2. API receives it
3. retrieval finds candidate chunks
4. the system selects context
5. model generates an answer using that context
6. API returns answer plus citations
7. request metadata and trace data are recorded
8. evals later measure how well the whole thing works

## Common beginner confusion

### "Is the LLM the RAG system?"
No.

The LLM is only one part of the system.
The retrieval and grounding behavior are just as important.

### "If the model is strong, do I still need retrieval?"
Yes.

A stronger model does not replace source retrieval when your goal is citation-backed answers over your own data.

### "Why not start with vectors immediately?"
Because keyword retrieval is easier to debug.
You want to understand the pipeline before adding embeddings and vector infrastructure.

### "Why are citations so important?"
Because they make the answer inspectable.
Without citations, you cannot tell whether the system answered from the story or invented something.
