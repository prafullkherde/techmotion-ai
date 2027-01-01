# TechMotion AI — Requirements and Execution Plan

**Status:** Proposed MVP specification
**Normative language:** **MUST** and **MUST NOT** are release requirements.
**SHOULD** and **SHOULD NOT** are defaults that require a recorded rationale to
override. **MAY** describes optional behavior.
**Reference output:** 60–90 seconds, 9:16, 1080×1920, 30 fps.

This document is the engineering source of truth for the Python-first,
agent-assisted, code-rendered video pipeline. It replaces ambiguous goals with
testable contracts and explicit release gates.

## 1. Product intent and conflict resolution

The product creates short technical explainers from a topic brief. It combines
LLM-assisted research and planning with deterministic renderer components,
human approval, and inspectable artifacts.

The following decisions resolve conflicting requirements:

1. **Python-first, not framework-first.** A single Python process owns job
   state and stage ordering. An agent framework is optional and cannot be an
   MVP dependency.
2. **Agent-assisted, not agent-executed.** LLMs may propose research summaries,
   scripts, and declarative scene specs. Trusted application code validates and
   executes them. Generated shell, Python, JavaScript, or network commands are
   never accepted as a scene contract.
3. **Three.js-first, renderer-neutral.** Three.js is the MVP renderer for
   architecture scenes. Manim is supported for selected precise scenes. Blender
   is a later adapter and is not required for MVP acceptance.
4. **Open-source-first.** Python, Node.js, renderers, media tools, TTS, fonts,
   and capture tooling in the baseline MUST be free/open-source or local.
   LLM inference is the only planned paid/proprietary exception. Hosted
   non-LLM TTS is not an MVP dependency.
5. **Local-first, hosted-later.** The supported MVP runs locally with explicit
   dependencies and no hosted control plane. Hosted execution may be added
   only when it preserves the same artifact and security contracts.
6. **Human approval is a hard gate.** Automated checks may reject output but
   may not approve factual correctness or publication on a human's behalf.
7. **Representative architecture, not universal truth.** Example scripts must
   use qualifiers such as “often”, “may”, or “in this example” when behavior
   varies by implementation.

## 2. Functional requirements

| ID | Requirement | MVP acceptance |
|---|---|---|
| FR-01 | Accept a topic, audience, duration, locale, and constraints | Invalid or incomplete input fails before network or rendering |
| FR-02 | Produce a source ledger and research bundle | Every factual claim has a stable claim ID and source IDs |
| FR-03 | Produce a teaching script | Script has a natural delivery and every factual beat maps to claim IDs; measured TTS duration, not word count, controls timing |
| FR-04 | Produce a storyboard | Six to nine scenes, schema-valid, with renderer/template/props and timings |
| FR-05 | Render scenes independently | A failed scene can be retried without rebuilding successful scenes |
| FR-06 | Assemble media | Final MP4 contains video, narration, captions, and a machine-readable manifest |
| FR-07 | Run technical and factual QA | A report records every check, result, evidence path, and tool version |
| FR-08 | Require review | Final status cannot become `approved` without a named human decision and timestamp |
| FR-09 | Resume safely | A job can resume from the last valid artifact using input hashes |
| FR-10 | Preserve evidence | Inputs, source snapshots, prompts, outputs, logs, and reports remain in the job folder |

## 3. Non-functional requirements

- **NFR-01 Determinism:** Same pinned inputs, versions, seed, fonts, renderer
  settings, and **pinned machine/runtime** MUST produce byte-identical frame
  sequences. Byte identity is not required across different GPU, driver, OS, or
  browser environments; cross-machine checks use the technical equivalence rules
  in Section 10. The manifest MUST explain any approved nondeterministic
  component.
- **NFR-02 Inspectability:** Every stage output is human-readable JSON, Markdown,
  media metadata, or a referenced binary with a SHA-256 hash.
- **NFR-03 Safety:** Renderer execution has no ambient secrets, no network by
  default, read-only inputs, and a dedicated writable output directory.
- **NFR-04 Portability:** MVP support is Ubuntu 24.04 LTS, macOS 14+, and
  Windows 11 through WSL2, using Python 3.12 and Node.js 22 LTS.
- **NFR-05 Performance:** A five-second reference scene MUST render within
  120 seconds on the baseline developer machine and benchmark protocol in
  Section 10 or be marked `performance_blocked`; no silent timeout is allowed.
- **NFR-06 Recoverability:** Stage failures return structured errors and leave
  prior artifacts untouched.
- **NFR-07 Privacy:** Secrets, raw provider credentials, and private source
  content MUST NOT be written to artifacts or logs.
- **NFR-08 Accessibility/readability:** Captions and critical labels meet the
  measurable thresholds in Section 9 at 1080×1920 and in a phone-sized review.

## 4. Pipeline stages and acceptance criteria

Every stage receives a versioned input artifact and writes a versioned output
artifact plus a stage result. A stage is successful only when its acceptance
checks pass; warnings are recorded, not hidden.

### 4.1 Input and planning

**Input:** `TopicBrief`
**Output:** normalized `TopicBrief` and `run-manifest.json`

Acceptance:

- duration is between 60 and 90 seconds;
- format is exactly `9:16`, width 1080, height 1920, and 30 fps;
- topic, audience, learning objective, locale, and must-include constraints are
  non-empty;
- normalized JSON validates against the pinned schema and is hash-recorded.

### 4.2 Research and source ledger

**Input:** `TopicBrief`
**Output:** `ResearchBundle`, source snapshots, and `research.md`

Acceptance:

- every claim has one or more acceptable sources under Section 5;
- source URL, title, publisher, source type, retrieval time, and content hash
  are present;
- unsupported claims are placed in `open_questions` and cannot enter the script;
- source retrieval failure is explicit; stale or partial content is never shaped
  as verified evidence.

### 4.3 Script and teaching review

**Input:** `ResearchBundle`
**Output:** `Script`

Acceptance:

- the narration is natural for the intended audience, with word count recorded
  as informational metadata rather than a hard gate;
- measured TTS duration is the final authority for timing. The stage MUST
  revise beat timings or script wording when the measured duration falls
  outside the 60–90 second target; it MUST NOT pad or compress narration solely
  to satisfy a word-count range;
- one learning objective and one primary narrative thread;
- every factual sentence or beat has claim IDs;
- caveats from the source ledger appear in the script where generalization would
  otherwise be misleading;
- no claim with status `unsupported`, `contradicted`, or `needs-review` is used.

### 4.4 Storyboard and schema validation

**Input:** `Script`
**Output:** `Storyboard`

Acceptance:

- six to nine scenes with positive durations whose sum is 60–90 seconds before
  measured audio fitting;
- each scene names a registered renderer and template;
- props are JSON values accepted by that template schema;
- no arbitrary code, shell command, URL fetch, or file path outside the job
  directory appears in a scene spec;
- captions, narration beats, claims, and scene IDs have complete references.

### 4.5 Rendering

**Input:** one scene spec and pinned renderer runtime
**Output:** scene media and `RenderManifest`

Acceptance is defined by the contract in Section 6, including timeout,
deterministic capture, output hashes, and structured errors.

### 4.6 Audio, captions, and assembly

**Input:** rendered scenes, final script timing, local/free TTS output
**Output:** `narration.wav`, captions, `final.mp4`, and media manifest

Acceptance:

- measured audio duration is the final timeline authority. Scene timing is
  fitted to the measured narration and MUST remain within 250 ms of it after
  the fit; the stage fails and requests a timing revision when the result is
  outside the 60–90 second target;
- final video is exactly 1080×1920, 30 fps, and 60–90 seconds;
- audio and captions are present and have no orphaned beats;
- output is encoded using the pinned FFmpeg version and hashed.

### 4.7 QA and approval

**Input:** all artifacts and final media
**Output:** `qa-report.json`, review package, and approval decision

Acceptance:

- all automated checks in Section 9 pass;
- factual reviewer has accepted or rejected each claim;
- human reviewer has inspected the source ledger, representative frames,
  captions, audio, and final video;
- publication status is `approved` only after all release gates in Section 11.

## 5. Source-quality, traceability, and factual QA

### 5.1 Source quality rules

Sources are ranked:

1. **Tier 1:** standards, specifications, official product or project
   documentation, maintainer-authored design documents, and primary research;
2. **Tier 2:** reputable engineering documentation, books, peer-reviewed
   secondary research, and established technical institutions;
3. **Tier 3:** independently authored tutorials, explainers, or examples;
4. **Discovery only:** search snippets, unsourced posts, AI-generated summaries,
   forums, and marketing copy without supporting technical detail.

Tier 1 is required for claims about normative behavior, APIs, security,
protocols, versions, limits, and compatibility. Two independent Tier 2 sources
may substitute only when no Tier 1 source exists and the reviewer records why.
Tier 3 can explain concepts but cannot be the sole support for a consequential
claim. Discovery-only material can locate a source but cannot support a claim.

Sources MUST be:

- specific enough to identify the relevant section, page, heading, or timestamp;
- current for version-sensitive claims;
- accessible to the reviewer or accompanied by a permitted snapshot;
- checked for author, publisher, date, and conflicts of interest.

### 5.2 Claim-to-source traceability

Each claim has this minimum shape:

```json
{
  "claim_id": "claim-api-gateway-001",
  "text": "An API gateway can provide a single entry point for backend services.",
  "status": "verified",
  "source_ids": ["src-official-001"],
  "support": [
    {"source_id": "src-official-001", "locator": "heading: API gateway"}
  ],
  "caveat": "The exact responsibilities vary by architecture."
}
```

Rules:

- IDs are immutable within a job and referenced by script beats, storyboard
  scenes, review findings, and the final QA report.
- A source must support the wording actually used, not merely a related topic.
- A claim with multiple meanings is split into separate claims.
- Claim status is one of `verified`, `partially-verified`, `needs-review`,
  `unsupported`, or `rejected`.
- Only `verified` and reviewer-accepted `partially-verified` claims may reach
  final narration; the caveat is mandatory for the latter.
- The report must provide a reverse index from every final factual sentence to
  claim IDs and source locators.

### 5.3 Source snapshots

For each used source, store under `sources/<source_id>/`:

- `metadata.json` with URL, title, publisher, source type, accessed-at UTC,
  content type, HTTP status, and SHA-256;
- `snapshot.html`, `snapshot.txt`, PDF, or other permitted local capture;
- `locator.json` with headings, page numbers, line ranges, or timestamps;
- `license-notes.md` recording whether the snapshot may be retained and shared.

Snapshots are evidence for the job, not a license to republish source content.
If retention is not permitted, store metadata, a short reviewer-written
excerpt, and a content hash instead. A changed source creates a new snapshot
record; it never mutates evidence for an old job.

### 5.4 Reviewer acceptance criteria

The factual reviewer MUST:

- inspect every final claim and its source locator;
- confirm the source supports the exact claim wording;
- confirm version and access date for time-sensitive claims;
- require a caveat where the reference architecture is not universal;
- mark conflicts, missing evidence, and unresolved questions;
- record reviewer identity, decision, timestamp, and rationale.

The reviewer rejects the package if any final claim is unsupported, if a source
locator cannot be reproduced from the snapshot, or if the script implies a
universal rule that the evidence only supports as an example.

## 6. Python-to-Three.js renderer contract

The Python orchestrator invokes a fixed renderer adapter, never generated shell
code directly. The MVP adapter launches a pinned Node.js/Three.js capture
runner with a JSON request and a dedicated job directory.

### 6.1 Request

`render-request.json` MUST contain:

```json
{
  "schema_version": "render-request/v1",
  "job_id": "api-gateway-2027-01-01T000000Z",
  "scene_id": "03-identity",
  "renderer": "threejs",
  "renderer_version": "lockfile:sha256:...",
  "template": "architecture-flow/v1",
  "scene_spec": {},
  "width": 1080,
  "height": 1920,
  "fps": 30,
  "duration_seconds": 9.0,
  "seed": 12345,
  "capture": {
    "mode": "frame-sequence",
    "start_frame": 0,
    "end_frame": 269,
    "browser": "chromium",
    "browser_version": "pinned"
  },
  "input_hashes": {}
}
```

Python MUST validate this request before process launch. The runner MUST accept
only registered templates and schema-valid props. `scene_spec` MUST NOT contain
executable source, shell fragments, environment assignments, or unrestricted
paths.

### 6.2 Process and exit contract

- The adapter passes the request path, output directory, and a sanitized
  environment as explicit arguments.
- stdout and stderr are captured to `stdout.log` and `stderr.log`; logs MUST
  redact values matching secret patterns.
- Exit code `0` means the output manifest passed runner-level validation.
- Exit code `10` means invalid scene input; no retry without a changed input.
- Exit code `20` means renderer failure; retry is allowed once with the same
  request, then the scene is blocked.
- Exit code `30` means timeout; the scene is blocked unless a reviewer-approved
  timeout override exists.
- Any other exit code is an unexpected failure and blocks the job.
- Default per-scene timeout is 120 seconds; the hard maximum is 300 seconds.
- Python MUST terminate the process group on timeout and record the signal,
  elapsed time, and partial-output status. It MUST NOT treat partial media as
  success.

### 6.3 Output manifest

The runner writes `render-manifest.json` only after all frames are captured:

```json
{
  "schema_version": "render-manifest/v1",
  "job_id": "...",
  "scene_id": "03-identity",
  "status": "succeeded",
  "renderer": {"name": "threejs", "version": "..."},
  "capture": {
    "width": 1080,
    "height": 1920,
    "fps": 30,
    "frame_count": 270,
    "seed": 12345,
    "font_hashes": {},
    "browser_version": "...",
    "color_profile": "sRGB"
  },
  "frames": {
    "directory": "frames/",
    "pattern": "%06d.png",
    "sha256": "..."
  },
  "media": {"path": "scene.mp4", "sha256": "...", "duration_seconds": 9.0},
  "input_hashes": {},
  "started_at": "...",
  "finished_at": "...",
  "warnings": []
}
```

### 6.4 Deterministic capture

The capture runner MUST:

- use `renderAt(frame / fps)` rather than wall-clock animation;
- set a fixed random seed and disable nondeterministic post-processing;
- wait for fonts, textures, and registered assets before frame zero;
- use fixed viewport, device scale factor, color profile, browser, and font files;
- write frames in order and verify the expected count;
- hash inputs, renderer bundle, fonts, frame sequence, and encoded media;
- fail on missing assets, blank frames, console errors marked fatal, or
  unexpected viewport changes.

Two captures of the same request on the same pinned machine and runtime MUST
produce the same frame hashes. The manifest records the machine fingerprint,
browser revision, renderer mode, and dependency-lock hashes that define this
scope. A different machine, GPU, driver, or OS is not expected to produce byte
identical frames; it MUST instead satisfy the cross-machine equivalence checks
in Section 10. If repeatability fails within the pinned scope, the job is
`non-reproducible` and cannot pass the MVP release gate.

## 7. Artifact schemas and versioning

Artifacts are JSON Schema or documented Markdown contracts with a
`schema_version` such as `storyboard/v1`. A breaking field, meaning, or
validation change increments the major version; additive optional fields
increment the minor version; clarifications that do not alter validation may
increment the patch version.

Required artifacts:

| Artifact | Required fields |
|---|---|
| `TopicBrief` | topic, audience, objective, duration, locale, format, constraints |
| `ResearchBundle` | claims, sources, open_questions, schema_version |
| `Script` | narration, word_count, beats, claim_ids, schema_version |
| `Storyboard` | dimensions, fps, scenes, durations, renderer/template refs |
| `RenderManifest` | status, renderer versions, hashes, frame/media metadata |
| `MediaManifest` | stream metadata, codec, duration, audio, caption paths, hashes |
| `QAReport` | check IDs, thresholds, observed values, evidence, status |
| `ReviewDecision` | reviewer, decision, timestamp, findings, approval scope |
| `RunManifest` | job ID, input hashes, dependency versions, model metadata, seed |

Every artifact records its producing stage, UTC timestamp, input hashes, schema
version, and output hash. Unknown required fields fail validation. Consumers
MUST reject unsupported major versions rather than guessing.

## 8. Security requirements

Generated content is untrusted even when it came from an approved model.

### 8.1 Isolation

Renderer execution MUST run in a disposable process or container with:

- a non-root user and a dedicated temporary working directory;
- read-only source, template, dependency, and prompt mounts;
- a separate writable output and log directory;
- no access to the host home directory, SSH files, Git metadata, or sockets;
- CPU, memory, process-count, disk, and wall-clock limits;
- a clean environment allowlist rather than inherited environment variables.

### 8.2 Filesystem and network

- Network is denied by default for rendering and capture.
- If an asset download is unavoidable, it occurs in a separate approved
  acquisition stage with URL allowlisting, checksum verification, and a
  snapshot; the renderer still receives a local read-only asset.
- Renderer paths are resolved beneath the job directory and reject traversal,
  symlinks escaping the directory, device files, and arbitrary output paths.
- Output files are created with owner-only permissions where supported.

### 8.3 Secrets

- API keys are supplied only to the LLM/TTS adapter process through an approved
  secret mechanism and are never passed to renderers.
- Secrets MUST NOT appear in prompts, scene specs, artifacts, logs, snapshots,
  crash reports, or Git.
- Logs redact common credential formats and fail closed if a secret is detected.
- `.env` files and generated media directories are ignored by Git.

Security exceptions require a written threat assessment, a narrower permission
scope, a reviewer, and a job-manifest record. No security exception is allowed
for bypassing secret isolation.

## 9. Measurable media QA acceptance

The QA tool records threshold, observed value, unit, evidence path, and pass or
fail for every check.

### 9.1 Video and visual checks

- resolution is exactly 1080×1920;
- frame rate is exactly 30 fps with no dropped or duplicate frames in the
  encoded timeline;
- duration is 60.0–90.0 seconds inclusive;
- no more than 0.1% of sampled frames are blank, frozen unexpectedly, or
  missing the expected scene marker;
- critical text remains within a safe rectangle from x=54 to 1026 and
  y=135 to 1785 (5% horizontal and 7% vertical margins);
- body text is at least 42 px and title text at least 56 px at source
  resolution;
- text and important visual edges have WCAG contrast ratio of at least 4.5:1
  against the local background;
- a reviewer samples the first, last, and every tenth second; all sampled
  frames must be legible at a 390×693 phone preview, with no critical label
  rejected for occlusion or clipping.

### 9.2 Audio checks

- integrated loudness is -16 LUFS ±1 LU;
- true peak is no higher than -1.0 dBTP;
- no sample exceeds -0.1 dBFS after decode;
- narration exists for the full spoken timeline and has no more than 250 ms
  of unintended leading or trailing silence;
- audio stream sample rate is 48 kHz and has no unexpected channel changes;
- clipping, missing audio, or an unexplained gap longer than 250 ms fails QA.

### 9.3 Caption and timing checks

- every spoken beat has a caption and every caption maps to a beat ID;
- caption start/end times are within ±80 ms of the measured narration timing;
- captions are ordered, non-overlapping, and have a minimum 80 ms display time;
- no caption crosses a scene boundary by more than 80 ms unless its beat does;
- caption text stays inside the same safe rectangle and meets the contrast and
  minimum-size rules;
- captions contain no unreviewed factual wording absent from the script.

Any failed threshold blocks approval. A human may waive only a non-safety,
non-factual presentation warning, with rationale and reviewer identity.

## 10. Reproducibility and environment

The supported matrix and reproducibility scope are:

| Component | MVP pin |
|---|---|
| OS | Ubuntu 24.04 LTS x86_64 is the MVP reference; macOS 14+ and Windows 11 via WSL2 are supported development environments |
| Python | 3.12.x, locked with `uv.lock` |
| Node.js | 22 LTS, locked with `package-lock.json` |
| Browser | Playwright-managed Chromium, exact revision pinned |
| FFmpeg | 7.x exact package/build recorded |
| Three.js | exact npm version in lockfile |
| Manim | exact Python package version when used |
| Fonts/assets | checked-in or content-addressed with SHA-256 |

### 10.1 Baseline developer machine and benchmark protocol

The objective performance baseline is an x86_64 machine with Ubuntu 24.04 LTS,
8 physical CPU cores, 32 GB RAM, NVMe storage, and no concurrent render jobs.
The benchmark uses the pinned Chromium revision in headless mode with the
project's declared renderer mode and does not rely on an unrecorded GPU. If a
GPU is required by a future renderer, its model, driver, and mode become part
of the pinned machine fingerprint.

The benchmark command MUST:

1. start from a clean job directory with dependencies already installed;
2. render the five-second reference scene three times sequentially;
3. exclude dependency installation and source download time;
4. record wall-clock duration, CPU/RAM peak, renderer mode, and machine
   fingerprint for each run;
5. pass when the slowest run is at most 120 seconds; otherwise mark
   `performance_blocked`.

The first benchmark establishes the recorded baseline rather than claiming
that every developer machine has identical performance.

### 10.2 Cross-machine equivalence

Cross-machine reproducibility is evaluated by checking exact output dimensions,
frame count, frame rate, scene markers, asset IDs, caption placement bounds,
audio/video metadata, and QA thresholds. A perceptual frame comparison MAY be
reported as diagnostic evidence but does not replace the exact technical
checks. Byte-identical frame hashes remain required only for repeated captures
within the same pinned machine/runtime scope.

The project MUST provide a machine-readable environment report containing OS,
kernel, Python, Node, browser, FFmpeg, renderer, font, dependency-lock, and
GPU/capture details. Every job records:

- Git commit or source-tree hash;
- schema and prompt versions;
- provider, model name/version, and inference parameters;
- renderer and capture versions;
- dependency lock hashes;
- random seed and locale/timezone;
- all input and output hashes.

Wall-clock timestamps, temporary paths, hostnames, and provider request IDs are
metadata only and MUST NOT affect scene content or artifact hashes. A release
cannot claim reproducibility if required versions are floating or unavailable.

## 11. Testing strategy and release gates

### 11.1 Test classes

1. **Unit tests:** normalization, claim mapping, timing math, safe-area
   calculations, path validation, redaction, and threshold evaluators.
2. **Contract tests:** every artifact validates against its schema; invalid
   versions, unknown renderers, malformed props, and missing references fail.
3. **Integration tests:** Python invokes a fake renderer and the real
   Three.js adapter on a tiny fixture scene, verifies exit codes, timeout,
   logs, manifests, retries, and hashes.
4. **Deterministic-render tests:** render the same fixture twice with the
   pinned runtime and compare frame hashes, frame count, dimensions, and
   manifest inputs.
5. **End-to-end tests:** a fixed topic fixture runs research fixture, script,
   storyboard, render, local TTS fixture, captions, FFmpeg assembly, QA, and
   review-package generation without external network access.
6. **Security tests:** attempt path traversal, symlink escape, environment
   leakage, network access, oversized input, process spawning, and secret
   logging; each attempt must be denied or redacted.

### 11.2 Required test evidence

CI or the local release command MUST publish test names, versions, elapsed
times, and artifact paths. A failed, skipped, or quarantined test is visible in
the report and cannot be described as passed.

### 11.3 Release gates

A release or reference video is accepted only when:

- all unit and contract tests pass;
- integration and end-to-end tests pass on the supported baseline runtime;
- deterministic-render tests pass or a documented exception is rejected;
- security tests pass with no high or critical finding;
- the reference output passes every Section 9 threshold;
- every factual claim is reviewer-accepted with traceable evidence;
- the human approval decision is present;
- job artifacts, manifests, source evidence, versions, and hashes are retained;
- no unreviewed dependency, license, model, renderer, or hosted-service change
  is introduced.

## 12. Delivery milestones

1. **Specification and fixtures:** schemas, sample job, threshold evaluators,
   fake renderer, and locked environment.
2. **Renderer vertical slice:** deterministic Three.js scene, Python adapter,
   timeout/error behavior, and manifest.
3. **Artifact pipeline:** research ledger, script, storyboard, claim links,
   source snapshots, and review package.
4. **Media pipeline:** local/free narration fixture, captions, FFmpeg assembly,
   and measurable QA.
5. **Reference video:** API-request example, human review, and end-to-end gate.
6. **Manim adapter:** only after the Three.js path is stable and its contract
   tests pass.
7. **Blender or hosted execution:** deferred until a concrete requirement and
   security/reproducibility plan justify them.

## 13. Implementation-readiness cross-check

The prioritized cross-check against public renderer and explainer-project
patterns is maintained in
[`IMPLEMENTATION_GAP_ANALYSIS.md`](IMPLEMENTATION_GAP_ANALYSIS.md). The P0
items there are part of the MVP implementation gate, not optional future
hardening.

## 14. Current gaps and verified status

This document defines proposed requirements; it does not claim that they are
implemented. The repository currently needs the implementation, schemas,
dependency lockfiles, renderer adapters, fixtures, test suite, and release
automation. Until those exist, status is **planning/specification**, not
implementation-complete.

The evidence policy in this document applies to future project claims:
implementation claims require passing tests or reproducible commands, media
claims require QA evidence, and factual claims require source snapshots and
reviewer acceptance.
