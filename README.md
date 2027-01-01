# TechMotion AI

**Agent-orchestrated, code-rendered technical explainer videos.** Turn a topic into a fact-checked 60–90 second, mobile-first video using deterministic animation engines — no AI video-generation models required.

## Product goal

Given a topic such as *“How an API request travels through microservices”*, the system should research it, build a teaching narrative, plan scenes, generate validated scene specifications, render code-driven visuals, synthesize narration, assemble a vertical MP4, and run quality checks.

- Output: 1080×1920 (9:16), 30 fps, 60–90 seconds.
- Initial subject: software engineering, cloud, AI, APIs, distributed systems and architecture.
- Visuals: code-generated diagrams, motion graphics and 3D; no text-to-video/image-to-video generation.
- Human approval: required before final export/publishing in the MVP.
- Target runtime: local development first; optional hosted rendering later.

## Architecture at a glance

```text
Topic + audience + duration
          |
          v
  Python workflow runner
          |
          +--> Research & source ledger (LLM + web/docs)
          |
          +--> Teaching script / beat sheet
          |
          +--> Storyboard (validated JSON)
          |
          +--> Scene compiler / renderer registry
          |       +--> Three.js (default: software architecture & 3D diagrams)
          |       +--> Manim (algorithms, math, precise transformations)
          |       +--> Blender (later: detailed assets / cinematic 3D)
          |
          +--> TTS adapter (provider interface; local/free option first)
          |
          +--> FFmpeg assembly (voice, captions, sound bed, encode)
          |
          +--> QA: duration, dimensions, audio, safe areas, frame review
          |
          v
      reviewable MP4 + project artifacts
```

## Key architectural decisions

1. **One workflow, specialised stages.** Start with a single Python orchestrator and explicit stage interfaces. Do not deploy a distributed multi-agent system for the MVP.
2. **Provider-neutral LLM adapter.** Use an OpenAI-compatible chat interface where possible. Groq is a provider option, not an architectural dependency. Model names and capabilities belong in configuration.
3. **Structured artifacts between stages.** Research notes, script, storyboard, render manifest and QA report are persisted as Markdown/JSON. Validate schemas before any render.
4. **Deterministic renderers.** LLMs plan and write constrained scene specifications; trusted templates/components do the actual drawing and animation. Avoid arbitrary generated shell commands.
5. **Scene-level isolation.** Each scene renders independently to a known output path. Retry or replace one failed scene without rebuilding the whole video.
6. **Renderer registry.** Route scene types to Three.js, Manim or (later) Blender through a common `render(scene_spec) -> artifact` contract. Keep renderer-specific code behind adapters.
7. **Human-in-the-loop quality.** Automatically check technical claims and media properties; require human review of factual sources and visual readability before publishing.
8. **Local-first and free-first.** Python, Node.js, Three.js, Manim, Blender and FFmpeg are free/open-source. LLM inference and TTS may incur API costs; the pipeline must expose usage/cost metadata and support local or alternative providers.
9. **Mobile is a composition constraint.** Design for 9:16 from the storyboard onward. Use large type, strong contrast, one main idea per scene and platform-safe margins.
10. **Security.** Treat generated code and prompts as untrusted. Prefer declarative scene specs and a fixed renderer component library. If generated code must execute, isolate it in a disposable container with no secrets and restricted filesystem/network access.

## Why these engines

| Engine | Use in this project | MVP status |
|---|---|---|
| Three.js | Animated architecture maps, nodes, services, data packets, camera moves | Primary |
| Manim Community | Precise algorithm, math, sequence and conceptual animations | Secondary / selected scenes |
| Blender | Detailed 3D assets, materials, lighting and rendering | Later |
| FFmpeg | Audio/video assembly, subtitles, encoding and media inspection | Required |

Do not force every scene through every engine. Choose the smallest engine that makes the concept clear.

## Repository map

```text
.
├── README.md
├── docs/
│   └── EXECUTION_PLAN.md
├── contracts/                 # JSON schemas for all stage artifacts
├── prompts/                   # versioned prompt templates
├── src/
│   ├── workflow/               # orchestration and job state
│   ├── agents/                 # research, teaching, storyboard, review
│   ├── llm/                    # provider adapters
│   ├── renderers/
│   │   ├── base.py
│   │   ├── threejs/
│   │   ├── manim/
│   │   └── blender/            # added when needed
│   ├── media/                  # TTS, captions, FFmpeg assembly
│   └── qa/                     # validators and media checks
├── templates/                  # reusable visual primitives
├── examples/
│   └── api-request-microservices/
├── tests/
└── output/                     # generated artifacts; do not commit large media
```

## MVP definition of done

For the reference topic *“How an API request travels through a microservices architecture”*:

- [ ] Topic produces a sourced research brief and a 100–160 word narration script.
- [ ] Script becomes a 6–9 scene storyboard validated against a JSON Schema.
- [ ] Three.js renders client, gateway, auth, service, cache and database components with animated request/response paths.
- [ ] At least one scene can be produced with Manim to prove renderer routing.
- [ ] TTS narration and timed captions are assembled with FFmpeg.
- [ ] Final video is 1080×1920, 30 fps, 60–90 seconds, with readable safe margins.
- [ ] QA report includes duration, resolution, frame rate, audio presence, missing assets and source links.
- [ ] All intermediates are retained so a scene can be revised without regenerating the whole job.
- [ ] Human can approve/reject the MP4; no automatic publishing in the first MVP.

## Non-goals for the first MVP

- AI video-generation models (Veo, Kling, Runway, etc.).
- Fully autonomous publication or channel management.
- Multiple channels/languages in one run.
- A general-purpose 3D modelling agent.
- Kubernetes, microservices deployment, queues or distributed workers.
- Complex web UI; a CLI and inspectable job folder are sufficient.

## Development philosophy

Build the vertical slice end-to-end before making the system generic. Start with a working Three.js scene, then add the agent planning stages around the real renderer. Add Manim routing after the first export is stable. Add Blender only when a real topic needs its capabilities.
