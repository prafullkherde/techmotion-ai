# TechMotion AI

TechMotion AI is a Python-first, agent-assisted pipeline for producing
fact-checked, code-rendered technical explainer videos. The MVP turns a topic
into a reviewable 60–90 second, 1080×1920 (9:16), 30 fps video without using
AI video-generation models.

## What the MVP does

The pipeline researches a topic, builds a teaching script, plans validated
scenes, renders deterministic visuals, creates narration and captions, assembles
an MP4, and produces an evidence and QA report. A human must approve the
result before publication.

The implementation remains deliberately small:

- one local Python workflow runner;
- logical agent roles, not a distributed multi-agent deployment;
- Three.js as the default renderer, with Manim for selected precise scenes;
- Blender deferred until a real use case requires it;
- declarative scene specifications instead of arbitrary generated commands;
- provider-neutral LLM inference, with paid or proprietary inference as the
  only intentional exception to the free/open-source tooling constraint.

## Source of truth

The detailed requirements, stage acceptance criteria, artifact contracts,
source-quality rules, renderer protocol, security model, reproducibility
requirements, test strategy, and release gates are in
[`docs/EXECUTION_PLAN.md`](docs/EXECUTION_PLAN.md).

The implementation-readiness cross-check and prioritized production gaps are in
[`docs/IMPLEMENTATION_GAP_ANALYSIS.md`](docs/IMPLEMENTATION_GAP_ANALYSIS.md).

## Constraints and resolved decisions

| Requirement | Decision |
|---|---|
| Orchestration | Python, single process for the MVP |
| Agent model | Sequential logical roles with typed artifacts; no required agent framework |
| Visuals | Code-generated or explicitly allowed static assets; no AI video-generation models |
| Tools | Free/open-source/local by default; LLM inference may be hosted or paid |
| TTS | Local/free implementation is the baseline; hosted non-LLM TTS is not an MVP dependency |
| LLM | Provider-neutral adapter; provider and model are job metadata, not architecture |
| Approval | Human review is required before final export is accepted for publishing |
| Execution | Local-first; hosted rendering is a later deployment option |
| Generated code | Declarative scene specs and fixed renderer components; no unrestricted shell execution |

These decisions resolve the main conflicts between speed, agent flexibility,
determinism, security, and the free/open-source constraint. Any deliberate
exception must be recorded in the job manifest and approved during review.

Narration timing is governed by measured TTS duration rather than a rigid word
count. Byte-identical rendering is required only when repeating a job on the
same pinned machine and runtime; different environments must meet the plan's
technical equivalence checks. Performance claims use the documented baseline
machine and benchmark protocol.

## Status

This repository is in the specification and planning phase. The execution plan
defines measurable gates, but the implementation, dependency locks, schemas,
renderers, fixtures, and automated tests still need to be built. Requirements
marked **MVP** are required before the first reference video is accepted;
later renderer and hosting work is explicitly deferred.

## Reference topic

The first end-to-end demonstration is:

> How an API request travels through a microservices architecture

The example is illustrative rather than universal. Scripts must preserve
uncertainty and caveats where architectures differ.
