# Profiling Three.js with Spector, stats and GPU timers

Load when: Spector.js, profiling Three.js, renderer.info, GPU timers, EXT_disjoint_timer_query, frame profiling WebGL, draw call analysis.

## Rule

Profile in layers: `renderer.info` for counts, browser GPU timelines
for submission/stall truth, Spector-style capture for per-draw-call
state. FPS alone cannot distinguish CPU-bound dispatch from GPU-bound
shading, so never tune on frame rate alone.

## The measurements

- **`renderer.info`**: calls, triangles, points/lines, geometries,
  textures, programs. Read after a render with
  `renderer.info.autoReset` understood (it resets per render call;
  multi-pass/composer scenes accumulate across passes unless managed).
  Counts are the budget ledger for the techniques in this pack's
  performance category.
- **Spector.js captures**: per-draw-call GL state, buffers, programs,
  and uniforms. Use it to answer "why is this batch not batching"
  (program mismatches, state churn) and "what does this pass actually
  draw" during post-processing debugging.
- **Browser perf panels**: Chrome Performance/WebGL timelines, Firefox
  Graphics/Perf tools, Safari timelines. GPU process time, shader
  compile hitches (first-render stutter from program compilation is
  normal and must be warmed or precompiled with
  `renderer.compile(scene, camera)` for hero scenes), and capture
  presentation stalls.

## GPU timer queries

`EXT_disjoint_timer_query_webgl2` (where available through Three's
extensions plumbing) times shader execution directly. Three exposes
timer query utilities in examples/internal paths depending on version;
verify the API in your installed version, fall back to frame-time
budgeting where unavailable (mobile Safari historically), and treat
disjoint events (GPU resets) as invalid samples, not slow frames.

## Discipline

- Profile the shipped build at target resolutions on representative
  hardware (integrated GPUs included); dev machines lie upward.
- One variable at a time: instancing change, draw calls before/after;
  shadow change, GPU time before/after. Screenshot the stats panel
  into the PR for performance claims.
- Compile hitches: first-frame program compilation is a UX event;
  precompile critical scenes during loading screens.

## Boundaries

Timer queries add overhead and driver variance; they are diagnostic
instruments, not shipping telemetry. Product performance budgets
live in CI (bundle budgets, e2e frame checks in the ecma-testing pack),
profiling sessions are how breaches are diagnosed.

## Check before merging

- Perf claims cite renderer.info deltas or capture links, not FPS feelings.
- Shader compile warm-up handled for hero/first scenes.
- Timer-query usage guarded by extension availability.
- Profiles captured on target-class hardware and resolutions.
