# Engine development backlog V01

All items proposed, not implemented by this document.

1. P0 Worker reliability: inspect task termination reason, distinguish stale heartbeat from sync failure; test bounded recovery and checkpoint reuse, preserve one active worker per queue. No automatic restarts without verifying state.
2. P0 Resource policy: provider registry with verified availability, free-only allowlist, measured quota and reserve, timeout, deduplication and bounded retries. Fail closed for unknown cost or missing permissions; separate dry-run from execution.
3. P1 Spatial intelligence: build shared A/B room, facade and character scale scene; validate projected landmarks and occlusion using Blender/Python against existing evidence. Explicitly label unknown dimensions and assumptions.
4. P1 Media adapter: mock ComfyUI queue, history and retrieval; mock fal/Runway input validation and billing blocks; do not upload production assets or submit requests. Gate check before every submission.
5. P1 Benchmark design: same original references and paired A/B framing test, judge character identity, proportions, layout, gaze, style, continuity, and cost per accepted output. No generation until authorized.
6. P2 Motion and audio: after approved frames and gate release, compare motion stability and sound cues. EP001 no TTS.
7. P2 Assembly: deterministic timeline, audio QC, export validation and reproducible manifest.

Documentation references:
- https://github.com/comfy-org/docs/blob/main/development/comfyui-server/comms_routes.mdx
- https://docs.blender.org/api/current/bpy_extras.object_utils.html
- https://github.com/berriai/litellm/blob/main/litellm/router.py

No CI workflows, runtime updates, secrets or paid API calls are included in this bootstrap.
