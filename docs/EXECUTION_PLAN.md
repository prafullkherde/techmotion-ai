# Execution Plan — TechMotion AI

**Status:** Proposed MVP plan  
**Reference video:** *How an API request travels through a microservices architecture*  
**Target:** 60–90 seconds · 9:16 vertical · 1080×1920 · 30 fps  
**Core constraint:** No AI video-generation models. All visuals are produced from code, reusable primitives, or authored/allowed static 3D assets.

---

## 1. Executive recommendation

Build a **single-process, Python-orchestrated, artifact-driven workflow** with provider-neutral LLM calls and deterministic renderers.

**Default rendering path:** Three.js for the reference video. Use Manim for selected precise/abstract scenes. Keep Blender as a later renderer adapter rather than installing and maintaining all three engines on day one.

**Agent approach:** Use an LLM for research synthesis, educational scripting, storyboard planning and visual review. Represent these as explicit stages with typed inputs/outputs. An agent framework is optional; do not make LangGraph a hard dependency until there is genuine branching, resumability or human approval state that benefits from it. A simple Python state machine is enough for the first vertical slice.

**MVP objective:** one CLI command creates an inspectable project folder and a reviewable vertical MP4 from one topic.

---

## 2. Evidence and reusable open-source starting points

The following projects are relevant implementation references. Treat them as patterns and optional components, not dependencies to install all at once. Check current maintenance, license, compatibility and API behavior before adopting code.

| Repository | Useful pattern | How this project should use it |
|---|---|---|
| [Manim Community](https://github.com/ManimCommunity/manim) | Programmatic explanatory animation; strong scene abstractions | Secondary renderer for algorithms, data flow and mathematical scenes |
| [Three.js](https://github.com/mrdoob/three.js) | Browser/WebGL 3D scene graph, camera, materials, animation | Primary renderer for software architecture and moving data packets |
| [Blender](https://github.com/blender/blender) | Scriptable 3D application and headless rendering | Later renderer for complex assets, surfaces, lighting and camera work |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | Reliable media processing and encoding | Final video assembly, audio mix, captions and media validation |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Stateful workflows, checkpoints, branching, human-in-the-loop | Optional orchestration upgrade if simple Python stages become difficult to manage |
| [Pydantic](https://github.com/pydantic/pydantic) | Typed data models and validation | Validate every artifact crossing a workflow stage |
| [givemotion](https://github.com/givemotion/givemotion) | Agent-friendly code-driven motion graphics rendered to MP4 | Study its scene authoring, render and review workflow; evaluate license and suitability before adoption |
| [animation-skills](https://github.com/Hmzbo/animation-skills) | Agent skills covering Manim, Motion Canvas and Three.js | Reuse workflow ideas / skill prompts; note its README distinguishes open-source and source-available buckets |
| [animlang](https://github.com/komikndr/animlang) | Agent workflow for GSAP, Three.js and Manim; CLI render/inspect cycle | Study its examples, capture and frame inspection pattern |
| [manim-video-agent](https://github.com/aviasthana1/manim-video-agent) | Per-scene planning, code generation, static/visual review, isolated render/retry | Adopt scene-level resumability and bounded repair loop |
| [EduMotion AI](https://github.com/Ankitchopradk/Automated_educational_video_generator) | LangGraph pipeline with Manim, TTS, FFmpeg and QA | Compare stage breakdown, artifact retention and timeline handling |
| [manim-agent](https://github.com/gajananpp/manim-agent) | LangGraph director, isolated Docker execution, real-time output | Reference for safe code execution and an agent-to-renderer interface |

### Selection principle

Do not clone or bundle a large repository just because it is popular. Prefer:
1. official engines (Three.js, Manim, Blender, FFmpeg);
2. small, well-scoped helpers with clear licenses;
3. agent/video repositories as design references until their maintenance, dependencies and security have been reviewed.

Do not use Remotion in the initial baseline without reviewing its current license: some popular animation-skill collections explicitly classify it as source-available rather than OSI open-source.

---

## 3. Target video: storyboard and timing

**Working title:** “What happens after you call an API?”

**Learning objective:** A viewer should understand how a client request passes through a gateway, authentication, a service, cache/database and returns as a response.

Suggested 75-second structure (adjustable to 60–90 seconds):

| Scene | Time | Visual | Voiceover beat | Engine |
|---|---:|---|---|---|
| 1. Hook | 0–6s | Phone/client sends a glowing request packet toward a system | “You tap a button. What happens behind the screen?” | Three.js |
| 2. Entry | 6–15s | Request reaches API Gateway; route highlights | “The request first reaches an API gateway — the front door of the backend.” | Three.js |
| 3. Identity | 15–24s | Token moves to auth service; valid/invalid state | “The gateway checks identity and permissions, often with a token.” | Three.js |
| 4. Routing | 24–34s | Gateway forwards packet to the correct microservice | “It then routes the request to the service responsible for this task.” | Three.js |
| 5. Cache | 34–45s | Service checks Redis; hit/miss branch | “The service may check a cache first, avoiding a slower database read.” | Three.js |
| 6. Database | 45–56s | Miss path reads database; result returns | “If the data is not cached, it reads from the database.” | Three.js |
| 7. Response | 56–68s | Result packet travels back through gateway to client | “The service returns data, and the gateway sends the response to your app.” | Three.js |
| 8. Recap | 68–75s | Full architecture lights up in order | “One tap. Several services. One response.” | Three.js; optional Manim recap |

**Technical accuracy note:** This is a representative architecture, not a universal sequence. Authentication can happen at the gateway or inside services; a cache is optional; some systems use asynchronous messaging; requests may not return through the exact same physical path. Script must say “often”, “may”, or “in this example” where appropriate.

### Mobile composition rules

- Render at 1080×1920, 30 fps; keep critical text inside a conservative central safe area.
- Use one clear focal object/action per scene.
- Use large labels (test at phone-sized preview), short captions and restrained supporting text.
- Avoid tiny architecture diagrams with many nodes. Reveal only the relevant system slice, then zoom out for recap.
- Keep transitions purposeful; do not animate every object simultaneously.
- Narration is the timing backbone. Plan beats and pauses; use captions as separate, editable overlays.

---

## 4. Flexible architecture

### 4.1 Core pipeline

```text
CLI / topic brief
   |
   v
JobManager (Python)
   |
   +--> Research stage --------> research.md + sources.json
   |
   +--> Script stage ----------> script.json
   |
   +--> Storyboard stage ------> storyboard.json
   |                               |
   |                               v
   |                         Schema validation
   |                               |
   +--> Asset planning ------------+
   |                               |
   +--> Renderer registry <--------+
   |       |
   |       +--> Three.js renderer (default)
   |       +--> Manim renderer (selected scenes)
   |       +--> Blender renderer (future)
   |
   +--> Timeline / duration manifest
   |
   +--> TTS adapter ------------> narration.wav
   |
   +--> Caption generator ------> captions.srt / captions.ass
   |
   +--> FFmpeg assembler -------> final.mp4
   |
   +--> QA ---------------------> qa-report.json + preview frames
   |
   v
Human review / approval
```

### 4.2 Agent roles (logical roles, not separate deployed services)

| Role | Responsibility | Output |
|---|---|---|
| Researcher | Retrieve primary/authoritative sources; extract claims and caveats | `research.md`, `sources.json` |
| Educator / scriptwriter | Choose one learning objective; create concise spoken script | `script.json` |
| Storyboard planner | Divide script into timed visual beats; choose renderer and scene template | `storyboard.json` |
| Scene planner / code assistant | Map validated scene specs to known component primitives; fill parameters | scene spec / renderer inputs |
| Reviewer | Compare claims to source ledger; inspect selected frames and captions | `review.json` |

For the MVP, run these roles sequentially with one model/provider adapter. Research and initial visual brainstorming can run concurrently later. Keep a single shared job state and artifacts.

### 4.3 Why not a large multi-agent framework immediately?

A multi-agent runtime introduces state, retries, tracing, message passing and debugging overhead. The MVP needs predictable outputs more than agent autonomy. Start with explicit functions and structured LLM calls; add LangGraph when you need durable checkpoints, pause/resume, branching approvals or parallel scene production.

### 4.4 LLM provider abstraction

Implement an interface such as:

```python
class LLMProvider:
    def generate_structured(self, *, system_prompt, user_prompt, schema, model=None):
        # Return validated structured output or a typed failure.
        ...
```

Configuration examples:

```env
LLM_PROVIDER=groq
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_API_KEY=...
LLM_MODEL=...
```

Do not hard-code a model name or assume every model supports JSON Schema/tool calling identically. If provider-native constrained output is unsupported, request JSON, parse it, validate with Pydantic/JSON Schema, and perform a bounded repair attempt. Record provider, model, latency, input/output token counts where available and estimated cost.

**Provider policy:** Groq is a fast inference option, not a required architecture. Support any compatible provider through configuration. Do not store API keys in project artifacts or commit `.env`.

---

## 5. Contracts and artifact model

All stages exchange versioned artifacts. Suggested contracts:

### `TopicBrief`
- `topic`
- `audience`
- `learning_objective`
- `target_duration_seconds` (60–90)
- `locale`
- `format` (`9:16`)
- `technical_depth`
- `must_include[]`
- `must_avoid[]`

### `ResearchBundle`
- `claims[]`: `id`, `claim`, `explanation`, `source_ids[]`, `confidence`, `caveat`
- `sources[]`: `id`, `title`, `publisher`, `url`, `accessed_at`, `source_type`
- `open_questions[]`

Prefer official documentation, standards, vendor engineering docs and reputable educational references. Search snippets alone are not sufficient support for a specific technical claim.

### `Script`
- `title`, `hook`, `narration`
- `word_count`
- `target_duration_seconds`
- `beats[]`: `id`, `spoken_text`, `claim_ids[]`, `estimated_start`, `estimated_end`
- `pronunciation_notes[]`

At a moderate narration rate of 130–155 words/minute, 60–90 seconds typically supports roughly 130–230 words; target around 150–180 words initially, then time actual TTS and revise.

### `Storyboard`
- `schema_version`
- `video_id`, `format`, `width`, `height`, `fps`
- `scenes[]`: `id`, `duration_seconds`, `narration_beat_ids[]`, `renderer`, `template`, `props`, `camera`, `transitions`, `caption_text`, `asset_refs[]`
- `total_duration_seconds`

The storyboard must not contain arbitrary Python/JavaScript shell snippets. It should contain declarative component names and validated parameters.

### `RenderManifest`
- scene ID, renderer/version, input hash, output path, duration, frame rate, dimensions, render status, logs, timings, retry count.

### `QAReport`
- technical-claim check status
- duration / fps / frame dimensions
- audio exists and peak/clipping check
- caption timing and safe-area checks
- missing assets / blank frames
- representative frame review references
- final human approval status

Keep original inputs and each stage output under a job directory, for example:

```text
output/jobs/api-gateway-2027-01-01/
  brief.json
  research.md
  sources.json
  script.json
  storyboard.json
  scenes/
    01-hook/
    02-gateway/
  audio/
  captions/
  previews/
  final.mp4
  qa-report.json
  run-manifest.json
```

Generated video files should be ignored by Git unless a tiny, intentionally licensed sample is needed.

---

## 6. Renderer strategy

### Three.js — primary engine

Use it for:
- client, API gateway, auth service, microservice, Redis and database blocks;
- animated packets travelling on paths;
- request/response state changes;
- camera pans, dolly/zoom, focus and scene reveals;
- reusable materials, labels, icons and network lines.

Recommended implementation:
- TypeScript + Vite + Three.js.
- A scene entry point accepts one JSON scene spec.
- Render deterministic frames at a supplied timestamp or frame index.
- Use Playwright with a pinned Chromium version to capture frames or use a deterministic browser render loop.
- Use fixed dimensions and deterministic random seeds.
- Avoid browser-dependent timing; expose `renderAt(time)` so a frame can be reproduced.

Three.js provides a WebGL/WebGPU scene graph, but browser capture needs robust font loading, asset readiness and fixed frame timing. Test with a 5-second scene before scaling.

### Manim — secondary engine

Use it when:
- an algorithm or sequence is better expressed as vector/math transformations;
- exact labels, equations, timelines or state diagrams matter;
- a concept benefits from 2D/3D mathematical scene abstractions.

Do not make Manim render every Three.js scene. The orchestration layer chooses an engine by scene type.

### Blender — phase 2/3

Add when actual complex geometry, physically based materials, rigging, volumetric lighting or detailed camera choreography is necessary. Blender supports Python-driven scene generation and background rendering, but it adds a heavier install and render footprint. It is not required to prove the core MVP.

### Common renderer contract

Every renderer should expose:

```python
class Renderer:
    def validate(self, scene_spec) -> ValidationResult: ...
    def render(self, scene_spec, output_dir) -> RenderArtifact: ...
    def inspect(self, artifact) -> MediaMetadata: ...
```

The orchestration layer should not know renderer internals.

---

## 7. Audio, captions and assembly

### Narration

Use a TTS adapter, never hard-code one provider:
- First option: evaluate a free/local TTS option that runs on the development machine and sounds acceptable.
- Alternative: hosted TTS API, if voice quality is materially better.
- Persist raw narration audio and voice settings.
- Keep voice generation separate from visuals so a script revision does not force visual regeneration.

Do not assume free cloud API tiers are permanent or commercially licensed; verify current usage and voice terms at adoption time.

### Timeline alignment

1. Scriptwriter emits beat-level narration.
2. Storyboard assigns visual duration to beats.
3. Generate TTS.
4. Measure actual audio duration (and optionally word/phrase timestamps).
5. Fit scene timings to the measured narration; add pauses where needed.
6. Generate captions from the final narration timing.
7. Assemble scene clips, voice, captions and optional low-volume music/SFX.

For the first MVP, simple beat-level captions with measured durations are adequate. Word-level karaoke captions are a later enhancement.

### FFmpeg

Use FFmpeg/ffprobe to:
- normalize clip frame rate, dimensions, pixel format and time base;
- concatenate clips safely;
- mux narration and optional music/SFX;
- burn captions or produce a sidecar subtitle file;
- encode H.264 MP4 with AAC audio for broad mobile compatibility;
- inspect the final output metadata and audio stream.

Keep source scene clips so a change to one scene does not require a complete re-render.

---

## 8. Validation and QA gates

### Before rendering
- Research has at least one reliable source for each material technical claim.
- Script claims map to `claim_ids`.
- Script duration is plausible; avoid overstuffing.
- Storyboard JSON passes schema validation.
- Every scene references a known renderer and template.
- No arbitrary code or shell commands inside scene data.

### After each scene
- Clip exists and has non-zero duration.
- Expected resolution/fps match.
- No empty or missing frame.
- Text stays in safe area.
- Scene is readable at a reduced phone preview.
- Render logs are retained.

### Final video
- 1080×1920, 30 fps, 60–90 seconds.
- H.264 video + AAC audio in MP4.
- Voice is audible; no clipping or long unintended silence.
- Captions align and fit screen.
- Opening hook appears immediately.
- Source/claim review is complete.
- Human approves before upload.

Automated computer vision may flag likely issues, but visual readability and factual accuracy still need a human review in the MVP.

---

## 9. Execution plan: short engineering milestones

These milestones are dependency-driven; they are not a six-week course. Work in vertical slices and stop adding scope until each acceptance test passes.

### Milestone 0 — Environment and decisions
**Tasks**
- Select Python version and Node LTS compatible with pinned library versions.
- Install Python, Node, FFmpeg/ffprobe and Playwright Chromium.
- Create `.env.example`, `.gitignore`, `pyproject.toml`, `package.json`.
- Pin dependencies and record tool versions.

**Exit criteria**
- `python --version`, `node --version`, `ffmpeg -version` pass.
- A blank Three.js/Vite page is captured as a 1080×1920 test frame.

### Milestone 1 — Prove rendering without agents
**Tasks**
- Build one vertical Three.js scene: client → gateway → service → database.
- Animate one request packet and response packet.
- Expose deterministic `renderAt(time)` or frame-based capture.
- Capture and encode a 5–8 second MP4 through FFmpeg.

**Exit criteria**
- Same input produces repeatable frames and a valid MP4.
- Scene labels are legible on a phone.

### Milestone 2 — Scene library and timeline
**Tasks**
- Build reusable components: `ServiceNode`, `ClientNode`, `DatabaseNode`, `CacheNode`, `ConnectionPath`, `Packet`, `Label`, `CameraMove`.
- Add scene registry and a manifest.
- Create the full 6–9 scene reference storyboard by hand first.
- Render scenes independently and concatenate.

**Exit criteria**
- Complete silent video is 60–90 seconds.
- A single scene can be replaced and reassembled.

### Milestone 3 — LLM-assisted planning
**Tasks**
- Add provider-neutral LLM adapter.
- Researcher creates claim/source ledger.
- Scriptwriter generates concise, claim-linked narration.
- Planner creates storyboard JSON under schema constraints.
- Add bounded parse/validation/repair retry.
- Persist prompt/model metadata and outputs.

**Exit criteria**
- A topic generates valid research, script and storyboard artifacts.
- Unsupported claims are rejected or explicitly marked for human review.
- Renderer still consumes only validated declarative scene specs.

### Milestone 4 — Voice, captions, export
**Tasks**
- Integrate local/free TTS adapter first; optional hosted adapter behind same interface.
- Measure generated audio and reconcile beat timings.
- Generate captions.
- Assemble audio/video with FFmpeg.
- Run ffprobe checks and export QA report.

**Exit criteria**
- End-to-end 60–90 second narrated vertical MP4.
- Captions and voice align well enough for review.

### Milestone 5 — Visual review and repair
**Tasks**
- Extract 1–3 representative frames per scene.
- Run automated layout/media checks.
- Optionally ask a vision-capable LLM to critique frames against scene intent.
- Allow bounded scene regeneration, not unbounded retries.
- Add manual approval step.

**Exit criteria**
- Review report identifies factual, visual or technical failures.
- Failed scenes can be fixed without rebuilding unaffected scenes.

### Milestone 6 — Add Manim; decide on Blender
**Tasks**
- Implement Manim renderer adapter and one demonstration scene.
- Compare output quality and render time.
- Add Blender only if the next chosen video requires complex 3D geometry.

**Exit criteria**
- Renderer routing works across at least Three.js and Manim.
- Project remains understandable and testable.

### Milestone 7 — Production hardening (only after repeated success)
- Job resume and idempotency using stage input hashes.
- Parallelize independent scene rendering where hardware permits.
- Add a simple job UI only if CLI becomes limiting.
- YouTube upload integration with explicit approval.
- Track per-video model/API usage, render time, failure rate and cost.
- Add multilingual voice/caption variants using the same visuals.

---

## 10. Initial CLI and developer experience

The target developer experience should be:

```bash
# Create a new video job from a topic brief
techmotion create "How an API request travels through microservices" \
  --duration 75 \
  --format 9:16 \
  --audience "junior software engineers"

# Run pipeline stages (or one stage during debugging)
techmotion run <job-id>
techmotion run <job-id> --from storyboard
techmotion render <job-id> --scene 04-routing
techmotion assemble <job-id>
techmotion qa <job-id>
```

For the first working slice, a Python script/Makefile is acceptable; do not spend time building a polished CLI before rendering works.

---

## 11. Suggested initial repository layout

```text
techmotion-ai/
├── README.md
├── docs/
│   ├── EXECUTION_PLAN.md
│   ├── ARCHITECTURE.md
│   └── ADR/
├── contracts/
│   ├── topic-brief.schema.json
│   ├── research-bundle.schema.json
│   ├── script.schema.json
│   └── storyboard.schema.json
├── prompts/
│   ├── researcher.md
│   ├── educator.md
│   ├── storyboard-planner.md
│   └── reviewer.md
├── src/techmotion/
│   ├── cli.py
│   ├── config.py
│   ├── workflow/
│   ├── agents/
│   ├── providers/
│   ├── renderers/
│   │   ├── base.py
│   │   ├── registry.py
│   │   ├── threejs/
│   │   ├── manim/
│   │   └── blender/
│   ├── media/
│   └── qa/
├── web-renderer/
│   ├── package.json
│   ├── src/
│   └── templates/
├── examples/
│   └── api-request-microservices/
├── tests/
├── output/                 # ignored by Git
├── .env.example
├── .gitignore
└── pyproject.toml
```

Keep the actual renderer project separately runnable. Python can invoke it with a controlled JSON input and inspect a JSON output manifest. This clean boundary makes it possible to replace Playwright capture or a renderer later without changing agent logic.

---

## 12. Risks and mitigations

| Risk | Mitigation |
|---|---|
| LLM invents technically plausible but wrong details | Source ledger, claim IDs, verification gate, human review |
| Generated animation code fails | Declarative specs, reusable templates, bounded retries |
| Agent creates cluttered mobile scenes | Mobile-specific storyboard rules and phone preview checks |
| Audio length differs from estimated narration | Generate audio before final timeline lock; measure duration |
| Render failures force full restart | Scene-level artifacts and idempotent stage hashes |
| LLM provider changes model/JSON behavior | Provider adapter, schemas, model configuration and contract tests |
| Current machine is slow | Start with 2D/simple Three.js scenes; benchmark before buying GPU |
| Dependency licenses restrict commercial use | License audit before adopting external code/assets |
| Untrusted generated code is executed | Avoid arbitrary code generation; isolate unavoidable execution |

---

## 13. Metrics for the first 3 videos

Track:
- end-to-end generation success rate;
- seconds of final video per minute of rendering;
- number of manual fixes per video;
- LLM token usage and estimated cost;
- scene regeneration count;
- factual issue count;
- readability and audio QA failures.

Do not optimise for “fully autonomous” until three different technical topics can be produced reliably.

---

## 14. First concrete task list

1. Create project skeleton and pinned environment.
2. Implement one deterministic Three.js vertical scene.
3. Render and inspect an MP4 using FFmpeg.
4. Build the 8-scene microservices example.
5. Add schema-validated storyboard generation.
6. Add research/script agents.
7. Add TTS, captions and final QA.
8. Add Manim adapter.
9. Evaluate whether Blender is needed for a real second use case.

**The first proof is not an agent demo. It is a clean, mobile-readable 5-second rendered scene.** Once that works, the rest of the pipeline has a real output contract to target.
