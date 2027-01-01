# Implementation Gap Analysis

**Review status:** Cross-checked against public renderer and explainer-project
patterns on 2027-01-01.  
**Conclusion:** The requirements are a good implementation baseline, but the
repository is not yet a production-ready implementation. The gaps below are
critical controls to build before calling the first end-to-end video reliable.

## 1. Reference projects and verified patterns

| Reference | Observed pattern | Implication for TechMotion AI |
|---|---|---|
| [PaulLemaistre/explainer-video](https://github.com/PaulLemaistre/explainer-video) | Generates word-level TTS timings, maps beats to those timestamps, checks the environment, disables Manim caching for delivered renders, and verifies audio/video duration during muxing | A TTS provider contract must expose timing data or the pipeline needs a clearly marked approximate-timing fallback. Render timing must follow measured audio, and delivered renders need explicit cache control and duration checks |
| [Manim Community configuration](https://docs.manim.community/en/stable/guides/configuration.html) | Rendering quality, resolution, frame rate, output directories, and caching are explicit configuration concerns | Renderer adapters need a complete pinned configuration, not just a scene name; cache policy and output paths must be part of the manifest |
| [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots) | Screenshot comparisons vary by browser, platform, and fonts; projects use platform-specific snapshots and controlled styles | Same-runtime byte identity is appropriate, but fonts, browser revision, viewport, color profile, and rendering mode must be pinned and reported |
| [FFmpeg `loudnorm`](https://ffmpeg.org/ffmpeg-filters.html#loudnorm) | Loudness normalization has explicit integrated loudness, loudness range, and true-peak parameters and can use single- or double-pass measurement | Audio QA must record the measurement mode and observed values; normalization is not a substitute for checking clipping, silence, and stream metadata |

These are implementation patterns, not dependencies. Licenses, maintenance,
security, and compatibility must be checked before adopting any code or asset.

## 2. Critical gaps before implementation is considered production-ready

### P0 — Must resolve in the first vertical slice

1. **Narration timing provider contract**

   Define `TTSProvider.generate()` to return audio, measured duration, provider
   metadata, and word or phrase timestamps. Define the fallback when a provider
   cannot return timings: either derive beat timings from measured audio and
   mark them approximate, or reject the provider for the MVP. Add fixtures for
   short pauses, pronunciation changes, and a narration revision.

2. **Environment bootstrap and validation**

   Implement a `check-env` command that verifies Python, Node, browser revision,
   FFmpeg, Cairo/Pango where needed, fonts, writable directories, available
   memory/disk, and renderer mode. It must fail with actionable instructions,
   not install silently. Record the successful environment report in each job.

3. **Frame-quantization and timing model**

   Store time as rational frame positions or integer frame IDs at the renderer
   boundary. Do not sum floating-point scene durations or rely on animation
   runtime rounding. Add tests proving that beat boundaries, scene boundaries,
   captions, and encoded frame counts agree after quantization.

4. **Renderer asset readiness**

   The Three.js runner must wait for fonts, textures, models, and shader
   compilation before frame zero. Missing or substituted assets must be fatal
   unless explicitly allowed by the scene schema. Capture console errors,
   rejected promises, WebGL context failures, and viewport changes.

5. **Job state, idempotency, and cache invalidation**

   Implement a state machine with atomic stage transitions, input/output hashes,
   retry counts, cancellation, and resumability. A cache entry is reusable only
   when its schema, source hash, renderer bundle, dependency lock, fonts, and
   capture settings match. A failed or partial output must never look complete.

6. **Security boundary in the real execution path**

   The documented sandbox must exist in code, not only in the plan. Test the
   actual renderer process/container for path traversal, symlink escape,
   inherited environment variables, network access, process spawning, resource
   exhaustion, and log redaction.

7. **Artifact and media integrity**

   Implement schemas and atomic writes for every required artifact. Validate
   media with `ffprobe`, verify frame count and hashes, and write a manifest only
   after all checks pass. Add cleanup rules for temporary files and disk quotas.

### P1 — Must resolve before repeated production use

8. **Source and asset provenance**

   Extend the source ledger to cover fonts, icons, music, sound effects, 3D
   models, code snippets, and generated assets. Record license, attribution,
   source URL, version, checksum, and whether redistribution is permitted.
   Include a generated credits file in the delivery package.

9. **Provider privacy and retention policy**

   Record which text, source excerpts, prompts, and audio leave the machine.
   Make confidential-content behavior explicit. Add a provider capability
   matrix for structured output, timing data, retention, training use, region,
   rate limits, and cost. A provider that cannot meet the selected privacy mode
   must fail before transmission.

10. **Review package and approval semantics**

    Produce one review bundle containing the final MP4, representative frames,
    captions, source ledger, claim-to-source reverse index, QA report, warnings,
    environment report, and artifact hashes. Define `draft`, `qa_passed`,
    `needs_human_review`, `approved`, `rejected`, and `superseded` states.
    Approval must be scoped to an exact output hash.

11. **Operational limits**

    Define maximum topic size, prompt size, source count, scene count, asset
    size, job duration, disk usage, concurrency, retries, and log size. Add
    cancellation and recovery behavior for SIGTERM, browser crashes, low disk,
    OOM, and provider rate limits.

12. **Compatibility and migration**

    Add schema fixtures for the current version and a policy for reading older
    artifacts. A schema-major mismatch must fail with a migration instruction,
    not be silently coerced. Record prompt and renderer changes in a changelog
    or job manifest.

13. **CI and release reproducibility**

    Add CI jobs for lint/type checks, schema tests, unit tests, contract tests,
    security tests, and a small offline end-to-end fixture. Run the expensive
    browser/render test on the pinned reference environment and publish its
    artifacts. Do not make external LLM calls a required CI dependency.

14. **Observability**

    Add structured events per stage with job ID, scene ID, attempt, duration,
    input hash, output hash, and error class. Keep provider request IDs only as
    metadata. A user must be able to identify which artifact failed without
    reading unstructured logs.

## 3. Implementation order

Build in this order to expose the riskiest seams early:

1. Lock the supported environment and create `check-env`.
2. Define JSON Schemas and fixtures for the job, source ledger, script,
   storyboard, render request/manifest, media manifest, QA report, and review.
3. Build a fake renderer and Python adapter with timeout, exit codes, atomic
   output, and manifest validation.
4. Build one deterministic Three.js scene with fixed-frame capture, fonts,
   asset readiness, and repeatability tests.
5. Add local/free TTS fixture support and the real provider interface; align
   beats from measured timestamps.
6. Add FFmpeg assembly and `ffprobe` checks, then implement the Section 9 QA
   thresholds from the execution plan.
7. Add source snapshots, claim reverse indexing, review-package generation, and
   human approval state.
8. Add sandbox/security tests, offline end-to-end tests, CI, and release gates.
9. Add Manim routing only after the Three.js vertical slice is stable.

## 4. Go/no-go checklist for the first real project run

Do not begin a real external-topic run until all of these are true:

- [ ] `check-env` passes and the environment report is retained.
- [ ] All artifact schemas validate both valid and intentionally invalid
      fixtures.
- [ ] The fake renderer proves timeout, retry, failure, and resume semantics.
- [ ] A Three.js fixture renders twice identically on the pinned machine.
- [ ] Fonts and assets are hashed, loaded before frame zero, and licensed.
- [ ] TTS returns measured duration and the chosen timing strategy is recorded.
- [ ] Frame, caption, narration, and scene timelines agree after quantization.
- [ ] FFmpeg/ffprobe checks pass for resolution, frame rate, duration, audio,
      loudness, true peak, and captions.
- [ ] Security tests prove the renderer cannot read secrets or escape its
      filesystem/network boundary.
- [ ] The review bundle contains evidence for every factual claim and exact
      output hashes.
- [ ] CI runs offline fixtures and publishes failures and artifacts.
- [ ] A human has approved the exact output hash.

Passing this checklist means the first vertical slice is ready for controlled
implementation validation, not that the system is ready for unattended
publishing or large-scale production.

## 5. Recommendation

Proceed with implementation, but treat the P0 list as part of the MVP rather
than future hardening. The current execution plan is architecturally coherent;
the main risk is building a visually successful demo before timing,
environment, cache, artifact, security, and approval behavior are made
repeatable and testable.
